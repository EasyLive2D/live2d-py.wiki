Logging API:

```python
def enableLog(enable: bool):
    ...


def isLogEnabled() -> bool:
    ...


def setLogLevel(level: int):
    ...


def getLogLevel() -> int:
    ...
```

Log levels `live2d.LogLevels`:

```python
class LogLevels:
    LV_DEBUG: int = 0
    LV_INFO: int = 1
    LV_WARN: int = 2
    LV_ERROR: int = 3
```

Example:

```python
import live2d

# Enable logging (enabled by default)
live2d.enableLog(True)
# Set the log level to DEBUG (output all logs)
live2d.setLogLevel(live2d.LogLevels.LV_DEBUG)

print(live2d.isLogEnabled())  # True
print(live2d.getLogLevel())   # 0
```

[live2d.utils.log](https://github.com/EasyLive2D/live2d-py/tree/main/package/live2d/utils/log.py) also provides Python-side logging utilities:

```python
from live2d.utils import log

log.LOGD("debug message")
log.LOGI("info message")
log.LOGW("warn message")
log.LOGE("error message")
```
