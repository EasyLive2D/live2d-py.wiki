The functions for playing motions are: `Model.StartRandomMotion`, `Model.StartMotion`

Motion priority `live2d.MotionPriority`:

| Priority | Value | Description |
|----------|-------|-------------|
| `NONE` | 0 | Interrupts nothing |
| `IDLE` | 1 | Interrupts idle motions |
| `NORMAL` | 2 | Interrupts idle/normal motions |
| `FORCE` | 3 | Forcefully interrupts all motions |

## Trigger on Click
On mouse click, call `Model`'s `IsAreaHit` method to check whether a `HitArea` defined in `model3.json` was clicked; if so, play the corresponding motion or set an expression. The arguments are the mouse position in window coordinates, i.e. origin at the top-left corner of the drawing window, right and down being the positive directions.
```python
# If the click position is inside a motion-triggering area and the corresponding motion is triggered,
# this function is called before the motion starts playing
x, y = pygame.mouse.get_pos()
if model.IsAreaHit("Body", x, y):  # hit area detection
    model.StartRandomMotion(group="TapBody")
elif model.IsAreaHit("Head", x, y):  # hit area detection
    model.SetRandomExpression()
elif "Part01" in model.HitPart(x, y):  # part detection
    model.StartRandomMotion(group="other motion group name")
```

## Play Directly
```python
# Called before the motion starts playing
def onStartCallback(group: str, no: int):
    print(f"touched and motion [{group}_{no}] is started")

# Called after the motion finishes playing
def onFinishCallback(group: str, no: int):
    print("motion finished")

# Play the first motion of the "Idle" group
model.StartMotion("Idle", 0, live2d.MotionPriority.FORCE, onStartCallback, onFinishCallback)
```

## Motion Group & Motion Queries

```python
# All motion groups and their counts: {"Idle": 1, "TapBody": 4, ...}
groups = model.GetMotionGroups()

# Number of motions in a group
count = model.GetMotionCount("Idle")

# Sound file path of a motion (empty string if none)
sound = model.GetMotionSound("Idle", 0)

# Full motion info: {"Idle": [{"file": ".../idle_01.motion3.json", "sound": ""}, ...]}
motions = model.GetMotions()

# Whether a motion is currently playing
if model.IsMotionFinished():
    ...

# Stop all motions
model.StopAllMotions()
```

## Loading Extra Motions
Load additional motion files not defined in `model3.json` (returns the motion's index within the group):
```python
no = model.LoadExtraMotion("extra",
                           "path/to/extra.motion3.json")
model.StartMotion("extra", no, live2d.MotionPriority.FORCE)
```
