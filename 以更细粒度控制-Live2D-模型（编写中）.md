`live2d.v3.Model` 将 `live2d.v3.LAppModel` 的诸多方法拆分为多个子方法，并提供了更多功能。

## 加载模型

创建 `Model` 实例前应当先初始化 live2d。

```python
from live2d.v3 import init, Model
init()
```

创建 `Model` 实例并加载模型。

```python
model = Model()
model.LoadModelJson("path/to/model3.json")
```

`LoadModelJson` 首先会根据 `model3.json` 读取其中引用的表情 `exp3.json`，姿势 `pose3.json`，动画 `motion3.json`，以及模型网格数据 `moc3`。  
`model3.json` 中所有文件路径均以相对路径给出，`当前目录`为 `model3.json` 文件所在目录。

调用 `LoadModelJson` 后，可以调用以下函数获取模型的基本信息：
```python
def GetModelHomeDir(self) -> str: ...
```