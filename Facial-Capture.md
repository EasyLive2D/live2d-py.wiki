## Simple Facial Capture Example

Uses `opencv` + `mediapipe` for facial landmark detection, computes the current facial state from the landmark positions, and maps it onto live2d model parameters. The core is `Model.SetSaveParamById` (values set by `SetSaveParamById` are not reset by `Update` and participate in physics calculations).

Source code: [main_facial_bind.py](https://github.com/EasyLive2D/live2d-py/blob/main/examples/main_facial_bind.py)

```python
from live2d import StandardParamsV2, StandardParamsV3

# Choose the parameter set based on the model version (IsV3()):
# v3 models use StandardParamsV3 (camelCase), v2 models use StandardParamsV2 (UPPERCASE_WITH_UNDERSCORES)
StandardParams = StandardParamsV3 if model.IsV3() else StandardParamsV2

# Map the facial capture results onto model parameters every frame
model.SetSaveParamById(StandardParams.ParamEyeLOpen,  params.EyeLOpen,  1)
model.SetSaveParamById(StandardParams.ParamEyeROpen,  params.EyeROpen,  1)
model.SetSaveParamById(StandardParams.ParamMouthOpenY,  params.MouthOpenY,  1)
model.SetSaveParamById(StandardParams.ParamAngleX,  params.AngleX,  1)
model.SetSaveParamById(StandardParams.ParamAngleY,  params.AngleY,  1)
model.SetSaveParamById(StandardParams.ParamAngleZ,  params.AngleZ,  1)
model.SetSaveParamById(StandardParams.ParamEyeBallX,  params.EyeBallX,  1)

live2d.clearBuffer()
model.Update()
model.Draw()
```

![video_test](https://github.com/user-attachments/assets/ec63c1e6-1b23-4dcf-a539-377c14a24019)

![facial_capture](https://github.com/user-attachments/assets/25b7b94c-b3fe-4aec-8688-1ba792955ace)
