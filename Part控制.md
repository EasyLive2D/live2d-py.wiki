## 透明度控制

部件指 `Part`

相关接口：  

```python
class Model:
    ...

    def GetPartCount() -> int:
        pass

    def GetPartId(index: int) -> str:
        pass

    def GetPartIds() -> list[str]:
        pass

    def SetPartOpacity(index: int, opacity: float) -> None:
        pass
```

用例：  

```python
from live2d.utils import log

# 输出可控制部件总数
log.LOGI(f"Part Count: {model.GetPartCount()}")
# 获取 part 名称的字符串数组
partIds = model.GetPartIds()
log.LOGI(f"Part Ids: {partIds}")
# 设置部件 PartHairBack 的透明度为 50%
model.SetPartOpacity(partIds.index("PartHairBack"), 0.5)
```

## 颜色控制
```python
class Model:
    def SetPartScreenColor(self, partIndex: int, r: float, g: float, b: float, a: float):
        ...
    
    def GetPartScreenColor(self, partIndex: int) -> list[float]:
        ...

    def SetPartMultiplyColor(self, partIndex: int, r: float, g: float, b: float, a: float):
        ...
    
    def GetPartMultiplyColor(self, partIndex: int) -> list[float]:
        ...
```

用法：
```python
partIds = model.GetPartIds()
# 屏幕色与乘色通道取值均为 0.0~1.0
model.SetPartScreenColor(partIds.index("PartHairBack"), 0.0, 0.0, 1.0, 1.0)
print("Part Screen Color:", model.GetPartScreenColor(partIds.index("PartHairBack")))
model.SetPartMultiplyColor(partIds.index("PartHairBack"), 0.0, 0.0, 1.0, 0.9)
print("Part Multiply Color:", model.GetPartMultiplyColor(partIds.index("PartHairBack")))
```
