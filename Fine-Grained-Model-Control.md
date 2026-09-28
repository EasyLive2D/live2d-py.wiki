`live2d.Model`'s `Update()` updates motion, blinking, expression, drag, breathing, physics, and pose in sequence. For finer-grained control over the update process (e.g. custom update order, skipping certain subsystems), `Update()` can be split into multiple sub-methods called individually.

Example code: [main_glfw_fine_grained.py](https://github.com/EasyLive2D/live2d-py/blob/main/examples/main_glfw_fine_grained.py)

## Loading the Model

Initialize live2d before creating a `Model` instance.

```python
from live2d import init, Model
init()
```

### Create a `Model` instance and load the model.

```python
model = Model()
model.LoadModelJson("path/to/model3.json")
```

`LoadModelJson` first reads, from `model3.json`, the referenced expressions `exp3.json`, pose `pose3.json`, animations `motion3.json`, and model mesh data `moc3`.  
All file paths in `model3.json` are relative — the "current directory" is the directory containing `model3.json`.

After calling `LoadModelJson`, the following functions can be used to query basic model information:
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

## Rendering / Displaying the Model
After `LoadModelJson`, drawing the model requires creating the internal `Renderer`: `Model.CreateRenderer(maskBufferCount=2)`.

* `CreateRenderer` must be called after the OpenGL context is enabled
* `Draw` must be called after `CreateRenderer`

```python
makeContextCurrent() # create the OpenGL context

model.CreateRenderer(2)

...

# render loop
while running:
    live2d.clearBuffer()
    model.Draw()
    ...
```

## Fine-Grained Updates

`Update()` is equivalent to the following call sequence (`deltaSecs` is the interval from the previous frame to the current one, in seconds):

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

You can adjust this freely — for example, update breathing only every other frame:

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

## Expression Control

`Model.SetExpression(expId: str, fadeoutMs=-1)`: overrides all expressions added via `Add`

`Model.SetRandomExpression() -> str | None`: same as above

`Model.AddExpression(expId: str)`: stacks expressions — non-conflicting expressions like hats, star eyes, and gestures can be active at the same time; some expressions conflict (e.g. golden pupils vs. red pupils), in which case only one can be shown

`Model.RemoveExpression(expId: str)`: removes expressions added via `Add`

`Model.ResetExpressions()`: clears all expressions

`Model.ResetExpression()`: clears the expression set via `Set`; expressions activated by `Add` that were not `Remove`d will show again

**Internals**:

`Model.SetExpression(expId: str)`: updates expressions with a dedicated `ExpressionManager`

`Model.AddExpression(expId: str)`, `Model.RemoveExpression(expId: str)`: managed via `Map<ExpId, ExpressionManager> expMgrs` — each expression has its own expMgr; `AddExpression` activates the corresponding `ExpressionManager`.

`UpdateExpression` logic:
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

## Loading Extra Motions / Expressions

```python
# Load an extra motion file not defined in model3.json; returns the motion's index within the group
no = model.LoadExtraMotion("extra", "path/to/extra.motion3.json")

# Load an extra expression
model.LoadExtraExpression("extra_0", "path/to/F03.exp3.json")
```

## Timing Notes

Calling `Update()` without arguments is wall-clock adaptive (v2 models use the wall clock 1:1; v3 models time themselves internally). Passing `deltaSecs >= 0` drives all subsystems from that delta (deterministic tests / speed changes / pause).
