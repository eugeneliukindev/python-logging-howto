# Python Logging: как это работает

Каждый вызов `logger.info(...)` проходит через два независимых потока:

- **Logger flow** — решает, создать ли запись и куда её передать.
- **Handler flow** — решает, выводить ли запись и в каком формате.

![Python Logging Flow](./logging_flow.png)

---

## 1. Иерархия логгеров

Логгеры образуют дерево по имени через точку. Корень — `root` логгер.
Логгер без явного уровня берёт уровень у ближайшего родителя с явным уровнем —
это называется `getEffectiveLevel()`.

```python
import logging

root  = logging.getLogger()                # root логгер
app   = logging.getLogger("app")           # дочерний root
db    = logging.getLogger("app.db")        # дочерний app
query = logging.getLogger("app.db.query")  # дочерний app.db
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

# app.db не имеет своего уровня → берёт у app → DEBUG
print(db.getEffectiveLevel())    # 10 (DEBUG)
print(root.getEffectiveLevel())  # 30 (WARNING)
```

---

## 2. Logger flow — шаг 1: проверка уровня логгера

Первое, что делает Python — проверяет, включён ли **логгер** для данного
уровня. Если нет — запись не создаётся вообще, никаких затрат.

Уровень здесь — это **effective level самого логгера**: собственный, если задан,
иначе — ближайшего родителя в иерархии логгеров.

```python
import logging

logger = logging.getLogger("app")
logger.setLevel(logging.WARNING)  # порог уровня логгера

logger.debug("отброшен")    # STOP — уровень логгера: DEBUG(10)   < WARNING(30)
logger.info("отброшен")     # STOP — уровень логгера: INFO(20)    < WARNING(30)
logger.warning("проходит")  # OK   — уровень логгера: WARNING(30) >= WARNING(30)
logger.error("проходит")    # OK   — уровень логгера: ERROR(40)   >= WARNING(30)
```

Уровни по возрастанию:

```
DEBUG(10) < INFO(20) < WARNING(30) < ERROR(40) < CRITICAL(50)
```

---

## 3. Logger flow — шаг 2: создание LogRecord

Если проверка уровня логгера пройдена — Python создаёт объект `LogRecord`
со всей мета-информацией о событии.

```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger("app")

logger.info("пользователь %s вошёл", "alice")

# Python создаёт примерно такой объект:
# LogRecord(
#     name       = "app",
#     levelno    = 20,
#     levelname  = "INFO",
#     msg        = "пользователь %s вошёл",
#     args       = ("alice",),
#     getMessage() → "пользователь alice вошёл",
#     pathname   = "...",
#     lineno     = 7,
#     created    = 1234567890.0,
#     process    = 12345,
# )
```

---

## 4. Logger flow — шаг 3: фильтры уровня логгера

После создания `LogRecord` проверяются **фильтры, привязанные к логгеру**.
Фильтр возвращает `True` (пропустить) или `False` (отбросить). Это отдельный
шаг от фильтров уровня хендлера, которые проверяются позже.

```python
import logging

class LevelRangeFilter(logging.Filter):
    """Фильтр уровня логгера: пропускает только записи в диапазоне уровней."""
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

# фильтр на логгере, не на хендлере
logger.addFilter(LevelRangeFilter(logging.INFO, logging.WARNING))

logger.debug("отброшен фильтром логгера")    # STOP: DEBUG < INFO
logger.info("проходит фильтр логгера")        # OK
logger.warning("проходит фильтр логгера")     # OK
logger.error("отброшен фильтром логгера")     # STOP: ERROR > WARNING
```

Можно навесить несколько фильтров уровня логгера — запись отбрасывается,
если хотя бы один вернул `False`.

---

## 5. Handler flow — шаг 4: проверка уровня хендлера и фильтры уровня хендлера

После прохождения всех проверок уровня логгера запись передаётся каждому
хендлеру текущего логгера. **У каждого хендлера свой независимый порог уровня**
— проверка уровня хендлера — отдельная от проверки уровня логгера. Затем
хендлер проверяет свои фильтры уровня хендлера и вызывает `emit()`.

```python
import logging
import sys

logger = logging.getLogger("app")
logger.setLevel(logging.DEBUG)      # уровень логгера: пропустить всё

# хендлер 1: порог уровня хендлера INFO → stdout
stdout_handler = logging.StreamHandler(sys.stdout)
stdout_handler.setLevel(logging.INFO)                  # проверка уровня хендлера
stdout_handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))

# хендлер 2: порог уровня хендлера ERROR → stderr
stderr_handler = logging.StreamHandler(sys.stderr)
stderr_handler.setLevel(logging.ERROR)                 # проверка уровня хендлера
stderr_handler.setFormatter(logging.Formatter("ERROR: %(message)s"))

logger.addHandler(stdout_handler)
logger.addHandler(stderr_handler)

logger.debug("ничего")
# уровень логгера OK (DEBUG >= DEBUG)
# уровень хендлера stdout: DEBUG < INFO  → хендлер отклоняет
# уровень хендлера stderr: DEBUG < ERROR → хендлер отклоняет

logger.info("только stdout")
# уровень логгера OK
# уровень хендлера stdout: INFO >= INFO  → emit → "INFO только stdout"
# уровень хендлера stderr: INFO < ERROR  → хендлер отклоняет

logger.error("оба хендлера")
# уровень хендлера stdout: ERROR >= INFO  → emit → "ERROR оба хендлера"
# уровень хендлера stderr: ERROR >= ERROR → emit → "ERROR: оба хендлера"
```

Фильтр уровня хендлера работает так же, как фильтр уровня логгера, но
привязывается к хендлеру, а не к логгеру:

```python
class RequestIdFilter(logging.Filter):
    """Фильтр уровня хендлера."""
    def filter(self, record: logging.LogRecord) -> bool:
        return bool(getattr(record, "request_id", None))

stdout_handler.addFilter(RequestIdFilter())  # на хендлере, не на логгере
```

Внутри `emit()` хендлер форматирует запись через свой `Formatter`:

```python
formatter = logging.Formatter(
    fmt="%(asctime)s  %(levelname)-8s  %(name)s  %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
stdout_handler.setFormatter(formatter)
# вывод: 2026-05-08 17:00:00  INFO      app  только stdout
```

---

## 6. Logger flow — шаг 5: propagate — подъём к родителю

После обхода хендлеров текущего логгера Python проверяет **флаг `propagate`
самого логгера**. Если `True` — та же запись передаётся **хендлерам
родительского логгера** и так далее вверх по дереву.

Важно: **уровень родительского логгера НЕ перепроверяется** — посещаются
только хендлеры родителя (с их собственными проверками уровня хендлера и
фильтрами уровня хендлера).

```python
import logging

logging.basicConfig(level=logging.DEBUG, format="[%(name)s] %(message)s")

parent = logging.getLogger("app")
child  = logging.getLogger("app.db")

# у child нет хендлеров → идёт к app → root
child.info("запрос выполнен")
# вывод: [app.db] запрос выполнен  ← сработал хендлер root
```

```python
# propagate=False останавливает подъём
child.propagate = False
child.info("запрос выполнен")  # нет вывода — нет хендлеров, нет подъёма
```

**Типичная ловушка — двойной вывод:**

```python
import logging

logging.basicConfig(level=logging.DEBUG)      # хендлер на root

logger = logging.getLogger("app")
logger.setLevel(logging.DEBUG)
logger.addHandler(logging.StreamHandler())    # ещё один хендлер на логгере

logger.info("двойной вывод")
# хендлер логгера   → вывод 1
# propagate=True    → root → хендлер root → вывод 2

# Решение:
logger.propagate = False
logger.info("один вывод")
```

---

## 7. lastResort — последний рубеж

Если запись прошла весь путь до `root` и нигде в иерархии не нашлось ни
одного хендлера — Python использует `logging.lastResort`. Это встроенный
`StreamHandler` на `stderr` с порогом `WARNING` и без форматтера.

```python
import logging

# ничего не настраиваем
logger = logging.getLogger("orphan")

logger.debug("тихо")       # STOP: порог lastResort WARNING > DEBUG
logger.warning("спасён")   # stderr: "спасён"  ← через lastResort

# Отключить:
logging.lastResort = None
logger.warning("пропадёт в никуда")
```

---

## 8. Полная картина

```python
import logging
import sys

# --- настройка ---

root_handler = logging.StreamHandler(sys.stdout)
root_handler.setFormatter(logging.Formatter("[ROOT] %(name)s: %(message)s"))
logging.getLogger().setLevel(logging.DEBUG)
logging.getLogger().addHandler(root_handler)

app = logging.getLogger("app")
app.setLevel(logging.INFO)     # порог уровня логгера на app

db = logging.getLogger("app.db")
# уровень логгера не задан → getEffectiveLevel() идёт вверх → app → INFO
# хендлеры не заданы → propagate=True → идёт к app, затем root

# --- вызовы ---

db.debug("SELECT *")
# проверка уровня логгера: db.getEffectiveLevel() = INFO, DEBUG < INFO → STOP

db.info("INSERT INTO users ...")
# 1. проверка уровня логгера: INFO >= INFO → OK
# 2. создан LogRecord
# 3. фильтры уровня логгера на db: нет → OK
# 4. хендлеры на db: нет
#    propagate=True → parent app: хендлеров нет
#    propagate=True → parent root:
#      проверка уровня хендлера: DEBUG <= INFO → OK
#      фильтры уровня хендлера: нет → OK
#      emit → "[ROOT] app.db: INSERT INTO users ..."

app.setLevel(logging.WARNING)
db.info("SELECT id")
# проверка уровня логгера: getEffectiveLevel() → app → WARNING
# INFO < WARNING → STOP
```

---

## Итого: порядок проверок

```
logger.info("msg")
    │
    ├─ 1. ПРОВЕРКА УРОВНЯ ЛОГГЕРА
    │      logger.getEffectiveLevel() <= INFO?
    │      ──No──► STOP (LogRecord не создаётся)
    │
    ├─ 2. Создать LogRecord
    │
    ├─ 3. ФИЛЬТРЫ УРОВНЯ ЛОГГЕРА
    │      хотя бы один фильтр логгера вернул False?
    │      ──Yes──► STOP
    │
    ├─ 4. Для каждого хендлера текущего логгера:
    │       ├─ ПРОВЕРКА УРОВНЯ ХЕНДЛЕРА
    │       │    handler.level <= record.levelno?
    │       │    ──No──► пропустить этот хендлер
    │       ├─ ФИЛЬТРЫ УРОВНЯ ХЕНДЛЕРА
    │       │    хотя бы один фильтр хендлера вернул False?
    │       │    ──Yes──► пропустить этот хендлер
    │       └─ emit (форматирование + вывод)
    │
    ├─ 5. ПРОВЕРКА PROPAGATE ЛОГГЕРА
    │      (уровень родительского логгера НЕ перепроверяется)
    │      logger.propagate == True?
    │      ──No──► STOP
    │      ──Yes──► текущий логгер = родитель, повторить с шага 4
    │
    └─ 6. Нет хендлеров нигде в иерархии?
            ──Yes──► lastResort (stderr, WARNING+, без форматтера)
```
