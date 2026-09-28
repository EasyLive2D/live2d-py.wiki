Live2D model parameters control the position, shape, and opacity of Parts, e.g. eyes open<=>closed, arms akimbo<=>arms crossed. The relevant functions:
```python
# See the official documentation for the default operable parameters:
# https://docs.live2d.com/en/cubism-editor-manual/standard-parameter-list/

# Example below: set the mouth opening, a float value, 0.0~1.0, weight 1.0
# "ParamMouthOpenY" is a parameter id embedded in the live2d model
# Weight: the ratio between the passed value and the current value.
# Call timing: after Update, before Draw

# Final value = current value * (1 - weight) + passed value * weight
model.SetParamById("ParamMouthOpenY", 1.0, 1.0)
# Final value = current value + passed value
model.AddParamById("ParamMouthOpenY", 1.0)
```

Default parameter ids are available from `StandardParamsV2` / `StandardParamsV3` in `live2d` (v2 model parameter ids are UPPERCASE_WITH_UNDERSCORES while v3 model ids are camelCase — they are not interchangeable)
```python
from live2d import StandardParamsV2, StandardParamsV3

# Choose the parameter set according to the model version
StandardParams = StandardParamsV3 if model.IsV3() else StandardParamsV2

model.SetParamById(StandardParams.ParamMouthOpenY, 1.0, 1.0)
```

Some models define custom parameters in addition to the official defaults, e.g. watermarks. Here is an example of removing a watermark:
```python

# The watermark parameter id can be found in the model publisher's docs or in the model's XXX.cdi3.json

# Suppose the found parameter id is Param261, with 0 meaning watermark shown and 1 meaning hidden
model.SetParamById("Param261", 1, 1)
```

Print all parameters of the model:
```python
# Get all available parameters
paramIds = model.GetParamIds()
for i in range(model.GetParamCount()):
    pid = paramIds[i]
    print(pid, model.GetParamValueById(pid), model.GetParamMaxById(pid),
          model.GetParamMinById(pid), model.GetParamDefaultById(pid))
```

Get the current value of a parameter:
```python
val = model.GetParamValueById("ParamMouthOpenY")
# or by index
val = model.GetParamValueByIndex(0)
```

## Saving / Restoring Parameters

Values set with `SetParamById` / `AddParamById` are reset by `Update` every frame. To keep a parameter across frames (e.g. facial-capture-driven expression parameters), use `SetSaveParamById` (restored automatically before each `Update`):

```python
# SetSaveParamById has the same semantics as SetParamById
model.SetSaveParamById(StandardParams.ParamEyeLOpen, 0.8, 1.0)

# Save / restore the whole parameter state
model.SaveParameters()    # snapshot current parameter values
model.LoadParameters()    # restore from the snapshot (used by fine-grained updates, see "Fine-Grained Model Control")

# Reset all parameters to their defaults
model.ResetAllParameters()
```
