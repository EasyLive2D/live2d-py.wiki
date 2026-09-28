`live2d.Model` 的 `Update()` 会依次更新动作、眨眼、表情、拖拽、呼吸、物理、姿态。若需要对更新过程做更细粒度的控制（如自定义更新顺序、跳过某些子系统），可以将 `Update()` 拆分为多个子方法单独调用。

示例代码：[main_glfw_fine_grained.py](https://github.com/EasyLive2D/live2d-py/blob/main/examples/main_glfw_fine_grained.py)

## 加载模型

创建 `Model` 实例前应当先初始化 live2d。

```python
from live2d import init, Model
init()
```

### 创建 `Model` 实例并加载模型。

```python
model = Model()
model.LoadModelJson("path/to/model3.json")
```

`LoadModelJson` 首先会根据 `model3.json` 读取其中引用的表情 `exp3.json`，姿势 `pose3.json`，动画 `motion3.json`，以及模型网格数据 `moc3`。  
`model3.json` 中所有文件路径均以相对路径给出，`当前目录`为 `model3.json` 文件所在目录。

调用 `LoadModelJson` 后，可以调用以下函数获取模型的基本信息：
```python
def GetParamIds(self) -> list[str]: ...

def GetParamValueByIndex(self, index: int) -> float: ...
def GetParamMaxByIndex(self, index: int) -> float: ...
def GetParamMinByIndex(self, index: int) -> float: ...
def GetParamDefaultByIndex(self, index: int) -> float: ...

def GetMvp(self) -> tuple: ...

def GetMotions(self) -> dict[str, list[dict[str, str]]]: ...

def GetPartIds(self) -> list[str]: ...

def GetDrawableIds(self) -> list[str]: ...

def GetExpressions(self) -> list[str]: ...

def GetCanvasSize(self) -> tuple[float, float]: ...

def GetCanvasSizePixel(self) -> tuple[float, float]: ...

def GetPixelsPerUnit(self) -> int: ...

```

## 渲染/显示模型
在 `LoadModelJson` 后，绘制模型需要为模型创建内部 `Renderer`：`Model.CreateRenderer(maskBufferCount=2)`。

* `CreateRenderer` 必须在 OpenGL 上下文启用后调用
* `Draw` 必须在 `CreateRenderer` 后调用

```python
makeContextCurrent() # 创建 OpenGL 上下文

model.CreateRenderer(2)

...

# 渲染循环
while running:
    live2d.clearBuffer()
    model.Draw()
    ...
```

## 细粒度更新

`Update()` 等效于以下调用序列（deltaSecs 为上一帧到当前帧的间隔，单位秒）：

```python
# === Model.Update() equivalent ===
motionUpdated = False
model.LoadParameters()

if not model.IsMotionFinished():
    motionUpdated = model.UpdateMotion(deltaSecs)

model.SaveParameters()

if not motionUpdated:
    model.UpdateBlink(deltaSecs)

model.UpdateExpression(deltaSecs)
model.UpdateDrag(deltaSecs)
model.UpdateBreath(deltaSecs)
model.UpdatePhysics(deltaSecs)
model.UpdatePose(deltaSecs)
# === end Update ===
```

可以在此基础上自由调整，例如每两帧才更新一次呼吸：

```python
model.UpdateMotion(deltaSecs)
model.UpdateBlink(deltaSecs)
model.UpdateExpression(deltaSecs)
model.UpdateDrag(deltaSecs)
if frame_count % 2 == 0:
    model.UpdateBreath(deltaSecs)
model.UpdatePhysics(deltaSecs)
model.UpdatePose(deltaSecs)
```

## 表情控制

`Model.SetExpression(expId: str, fadeoutMs=-1)`：覆盖所有通过`Add`添加的表情

`Model.SetRandomExpression() -> str | None`：同上

`Model.AddExpression(expId: str)`：叠加表情，戴帽子、星星眼、手势 这类不冲突的表情可以同时设置；有些表情会冲突（比如金瞳和赤瞳），只能显示其中一个表情

`Model.RemoveExpression(expId: str)` ：清除通过`Add`添加的表情

`Model.ResetExpressions()`：清除所有表情

`Model.ResetExpression()`: 清除通过`Set`设置的表情，此时如果 `Add` 激活的表情没有被 `Remove`，那么这些表情会重新显示 

**内部原理**：

`Model.SetExpression(expId: str)`：使用单独的 `ExpressionManager` 更新表情

`Model.AddExpression(expId: str)`、`Model.RemoveExpression(expId: str)` ：通过 `Map<ExpId, ExpressionManager> expMgrs` 管理，每个表情对应一个单独的 expMgr，`AddExpression` 时开启对应的 `ExpressionManager`。

`UpdateExpression` 逻辑：
```cpp
 if (_expressionManager->IsFinished())
 {
        for (auto &pair : _expManagers)
        {
            pair.second->UpdateMotion(_model, deltaSecs);
        }
 }
 else 
 {
        _expressionManager->UpdateMotion(_model, deltaSecs);
 }
```

## 额外动作 / 表情加载

```python
# 加载 model3.json 中未定义的额外动作文件，返回该动作在组内的编号
no = model.LoadExtraMotion("extra", "path/to/extra.motion3.json")

# 加载额外表情
model.LoadExtraExpression("extra_0", "path/to/F03.exp3.json")
```

## 计时说明

`Update()` 不传参数时为墙钟自适配（v2 模型 1:1 使用墙钟；v3 模型内部自计时）。传入 `deltaSecs >= 0` 时全部子系统由该 delta 驱动（确定性测试/变速/暂停）。
