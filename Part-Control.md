## Opacity Control

"Part" refers to a model `Part`

Relevant interfaces:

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

Example:

```python
from live2d.utils import log

# Print the total number of controllable parts
log.LOGI(f"Part Count: {model.GetPartCount()}")
# Get the list of part name strings
partIds = model.GetPartIds()
log.LOGI(f"Part Ids: {partIds}")
# Set the part "PartHairBack" to 50% opacity
model.SetPartOpacity(partIds.index("PartHairBack"), 0.5)
```

## Color Control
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

Example:
```python
partIds = model.GetPartIds()
# Screen color and multiply color channel values range from 0.0 to 1.0
model.SetPartScreenColor(partIds.index("PartHairBack"), 0.0, 0.0, 1.0, 1.0)
print("Part Screen Color:", model.GetPartScreenColor(partIds.index("PartHairBack")))
model.SetPartMultiplyColor(partIds.index("PartHairBack"), 0.0, 0.0, 1.0, 0.9)
print("Part Multiply Color:", model.GetPartMultiplyColor(partIds.index("PartHairBack")))
```
