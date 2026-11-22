### Model loading gets stuck at `create buffer: XXX.motion3.json`

Use [examples/motion_fix.py](https://github.com/EasyLive2D/live2d-py/blob/main/examples/motion_fix.py) to repair all motion3.json files of the model, then overwrite the model's original motions folder with the newly generated one.

### Setting model parameters has no effect

1. Make sure `SetParamById` is called between `Update` and `Draw`: `Update` resets the parameters and `Draw` updates the vertex coordinates used for drawing based on the parameter values (if you want a parameter to persist across frames, use `SetSaveParamById` instead)
2. Make sure the model actually has the parameter built in — inspect the model's available parameters with Cubism Viewer, or print all parameter ids via `model.GetParamIds()`

### `live2d.v2` has been removed

The pure-Python `live2d.v2` implementation has been removed; use the unified `live2d.Model` (v2cpp C++ implementation, API identical to v3):

```python
import live2d
model = live2d.Model()
model.LoadModelJson("path/to/model.json")
```
