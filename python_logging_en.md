# Python Logging: How It Works

Every call to `logger.info(...)` passes through two independent flows:

- **Logger flow** — decides whether to create a record and where to pass it.
- **Handler flow** — decides whether to output the record and in what format.

![Python Logging Flow](./logging_flow.png)

---

## 1. Logger Hierarchy

Loggers form a tree by name, using dots as separators. The root of the tree is
the `root` logger. A logger without an explicit level inherits the level from
the nearest ancestor that has one — this is called `getEffectiveLevel()`.

```python
import logging

root  = logging.getLogger()                # root logger
app   = logging.getLogger("app")           # child of root
db    = logging.getLogger("app.db")        # child of app
query = logging.getLogger("app.db.query")  # child of app.db
```

```
root
└── app
    └── app.db
        └── app.db.query
```

```python
root.setLevel(logging.WARNING)
app.setLevel(logging.DEBUG)

# app.db has no level set → inherits from app → DEBUG
print(db.getEffectiveLevel())    # 10 (DEBUG)
print(root.getEffectiveLevel())  # 30 (WARNING)
```

---

## 2. Logger flow — step 1: logger-level check

The very first thing Python checks is whether the **logger** is enabled for the
requested level. If not, the record is never created — zero overhead.

The level used here is the **logger's own effective level**: its own level if
set, otherwise the nearest ancestor's level in the logger hierarchy.

```python
import logging

logger = logging.getLogger("app")
logger.setLevel(logging.WARNING)  # logger-level threshold

logger.debug("dropped")    # STOP — logger-level: DEBUG(10)   < WARNING(30)
logger.info("dropped")     # STOP — logger-level: INFO(20)    < WARNING(30)
logger.warning("passes")   # OK   — logger-level: WARNING(30) >= WARNING(30)
logger.error("passes")     # OK   — logger-level: ERROR(40)   >= WARNING(30)
```

Level constants in ascending order:

```
DEBUG(10) < INFO(20) < WARNING(30) < ERROR(40) < CRITICAL(50)
```

---

## 3. Logger flow — step 2: LogRecord creation

If the logger-level check passes, Python creates a `LogRecord` object with all
the metadata about the event.

```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger("app")

logger.info("user %s logged in", "alice")

# Python creates roughly this object:
# LogRecord(
#     name       = "app",
#     levelno    = 20,
#     levelname  = "INFO",
#     msg        = "user %s logged in",
#     args       = ("alice",),
#     getMessage() → "user alice logged in",
#     pathname   = "...",
#     lineno     = 7,
#     created    = 1234567890.0,
#     process    = 12345,
# )
```

---

## 4. Logger flow — step 3: logger-level filters

After the `LogRecord` is created, Python checks any **filters attached directly
to the logger**. A filter returns `True` (keep) or `False` (discard). These are
distinct from handler-level filters, which are checked later at the handler.

```python
import logging

class LevelRangeFilter(logging.Filter):
    """Logger-level filter: only passes records within a level range."""
    def __init__(self, min_level: int, max_level: int):
        self.min_level = min_level
        self.max_level = max_level

    def filter(self, record: logging.LogRecord) -> bool:
        return self.min_level <= record.levelno <= self.max_level


handler = logging.StreamHandler()
handler.setLevel(logging.DEBUG)

logger = logging.getLogger("app")
logger.setLevel(logging.DEBUG)
logger.addHandler(handler)

# filter attached to the logger, not to the handler
logger.addFilter(LevelRangeFilter(logging.INFO, logging.WARNING))

logger.debug("dropped by logger-level filter")    # STOP: DEBUG < INFO
logger.info("passes logger-level filter")          # OK
logger.warning("passes logger-level filter")       # OK
logger.error("dropped by logger-level filter")     # STOP: ERROR > WARNING
```

Multiple logger-level filters can be stacked — a record is dropped if **any**
filter returns `False`.

---

## 5. Handler flow — step 4: handler-level check and handler-level filters

Once the logger-level checks pass, the record is sent to each handler attached
to the current logger. **Each handler has its own independent level threshold**
— the handler-level check — entirely separate from the logger-level check done
earlier. After the handler-level check, the handler runs its own
handler-level filters, then calls `emit()`.

```python
import logging
import sys

logger = logging.getLogger("app")
logger.setLevel(logging.DEBUG)      # logger-level: let everything through

# handler 1: handler-level threshold INFO → stdout
stdout_handler = logging.StreamHandler(sys.stdout)
stdout_handler.setLevel(logging.INFO)                  # handler-level check
stdout_handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))

# handler 2: handler-level threshold ERROR → stderr
stderr_handler = logging.StreamHandler(sys.stderr)
stderr_handler.setLevel(logging.ERROR)                 # handler-level check
stderr_handler.setFormatter(logging.Formatter("ERROR: %(message)s"))

logger.addHandler(stdout_handler)
logger.addHandler(stderr_handler)

logger.debug("nothing")
# logger-level OK (DEBUG >= DEBUG)
# stdout handler-level check: DEBUG < INFO  → handler drops it
# stderr handler-level check: DEBUG < ERROR → handler drops it

logger.info("stdout only")
# logger-level OK
# stdout handler-level check: INFO >= INFO  → emit → "INFO stdout only"
# stderr handler-level check: INFO < ERROR  → handler drops it

logger.error("both handlers")
# stdout handler-level check: ERROR >= INFO  → emit → "ERROR both handlers"
# stderr handler-level check: ERROR >= ERROR → emit → "ERROR: both handlers"
```

A **handler-level filter** works the same way as a logger-level filter, but it
is attached to the handler, not the logger:

```python
class RequestIdFilter(logging.Filter):
    """Handler-level filter: drops records with no request_id."""
    def filter(self, record: logging.LogRecord) -> bool:
        return bool(getattr(record, "request_id", None))

stdout_handler.addFilter(RequestIdFilter())  # on the handler, not the logger
```

Inside `emit()` the handler formats the record using its `Formatter`:

```python
formatter = logging.Formatter(
    fmt="%(asctime)s  %(levelname)-8s  %(name)s  %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
stdout_handler.setFormatter(formatter)
# output: 2026-05-08 17:00:00  INFO      app  stdout only
```

---

## 6. Logger flow — step 5: propagate (walking up to parent loggers)

After all handlers of the current logger are called, Python checks the
**logger's own `propagate` flag**. If `True`, the same `LogRecord` is passed to
the **parent logger's handlers** and so on up the tree.

Critical point: **the parent logger's level is NOT re-checked**. Only the
parent's handlers are visited — each with its own handler-level check and
handler-level filters.

```python
import logging

logging.basicConfig(level=logging.DEBUG, format="[%(name)s] %(message)s")

parent = logging.getLogger("app")
child  = logging.getLogger("app.db")

# child has no handlers → propagates to app → root
child.info("query executed")
# output: [app.db] query executed  ← root's handler fired
```

```python
# propagate=False stops the walk up the logger hierarchy
child.propagate = False
child.info("query executed")  # no output — no handlers, no propagation
```

**Common pitfall — double output:**

```python
import logging

logging.basicConfig(level=logging.DEBUG)      # adds a handler to root

logger = logging.getLogger("app")
logger.setLevel(logging.DEBUG)
logger.addHandler(logging.StreamHandler())    # adds another handler to logger

logger.info("double output")
# logger's own handler  → output 1
# propagate=True        → root → root's handler → output 2

# Fix:
logger.propagate = False
logger.info("single output")
```

---

## 7. lastResort — the fallback handler

If the record travels all the way up to `root` and no handler was found
anywhere in the hierarchy, Python falls back to `logging.lastResort` — a
built-in `StreamHandler` writing to `stderr` with a `WARNING` threshold and no
formatter.

```python
import logging

# configure nothing at all
logger = logging.getLogger("orphan")

logger.debug("silent")     # STOP: lastResort threshold WARNING > DEBUG
logger.warning("rescued")  # stderr: "rescued"  ← via lastResort

# Disable it:
logging.lastResort = None
logger.warning("lost forever")
```

---

## 8. Full flow

```python
import logging
import sys

# --- setup ---

root_handler = logging.StreamHandler(sys.stdout)
root_handler.setFormatter(logging.Formatter("[ROOT] %(name)s: %(message)s"))
logging.getLogger().setLevel(logging.DEBUG)
logging.getLogger().addHandler(root_handler)

app = logging.getLogger("app")
app.setLevel(logging.INFO)     # logger-level threshold on app

db = logging.getLogger("app.db")
# no logger-level set → getEffectiveLevel() walks up → app → INFO
# no handlers        → propagate=True → walks up to app, then root

# --- calls ---

db.debug("SELECT *")
# logger-level check: db.getEffectiveLevel() = INFO, DEBUG < INFO → STOP

db.info("INSERT INTO users ...")
# 1. logger-level check: INFO >= INFO → OK
# 2. LogRecord created
# 3. logger-level filters on db: none → OK
# 4. handlers on db: none
#    propagate=True → parent app: no handlers
#    propagate=True → parent root:
#      handler-level check: DEBUG <= INFO → OK
#      handler-level filters: none → OK
#      emit → "[ROOT] app.db: INSERT INTO users ..."

app.setLevel(logging.WARNING)
db.info("SELECT id")
# logger-level check: getEffectiveLevel() walks up → app → WARNING
# INFO < WARNING → STOP
```

---

## Summary: full order of checks

```
logger.info("msg")
    │
    ├─ 1. LOGGER-LEVEL CHECK
    │      logger.getEffectiveLevel() <= INFO?
    │      ──No──► STOP (LogRecord never created)
    │
    ├─ 2. Create LogRecord
    │
    ├─ 3. LOGGER-LEVEL FILTERS
    │      any filter attached to the logger returns False?
    │      ──Yes──► STOP
    │
    ├─ 4. For each handler on the current logger:
    │       ├─ HANDLER-LEVEL CHECK
    │       │    handler.level <= record.levelno?
    │       │    ──No──► skip this handler
    │       ├─ HANDLER-LEVEL FILTERS
    │       │    any filter attached to the handler returns False?
    │       │    ──Yes──► skip this handler
    │       └─ emit (format + write)
    │
    ├─ 5. LOGGER PROPAGATE CHECK
    │      (parent logger's level is NOT re-checked)
    │      logger.propagate == True?
    │      ──No──► STOP
    │      ──Yes──► current logger = parent logger, repeat from step 4
    │
    └─ 6. No handler found anywhere in the hierarchy?
            ──Yes──► lastResort (stderr, WARNING+, no formatter)
```
