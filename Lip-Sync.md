Principle: compute the loudness of each frame segment of a pure-vocal `.wav` file, map the loudness (rms) into the 0~1 range, and use it as the argument of `model.SetParamById("ParamMouthOpenY", 0, rms)`.

Tool for reading wav loudness: [live2d.utils.lipsync.WavHandler](https://github.com/EasyLive2D/live2d-py/tree/main/package/live2d/utils/lipsync.py)

Example code: [main_pygame.py](https://github.com/EasyLive2D/live2d-py/tree/main/examples/main_pygame.py)

Usage:

Create a `wavHandler` object and set the lip sync amplitude `lipSyncN`
```python
from live2d.utils.lipsync import WavHandler
from live2d import StandardParamsV2, StandardParamsV3

StandardParams = StandardParamsV3 if model.IsV3() else StandardParamsV2

wavHandler = WavHandler()
lipSyncN = 3
```

Play audio and do lip sync while a motion is playing
```python
def start_callback(group, no):
    # Play audio
    pygame.mixer.music.load("audio1.wav")
    pygame.mixer.music.play()
    # Handle lip sync
    wavHandler.Start("audio1.wav")

model.StartMotion("Speak", 0, live2d.MotionPriority.FORCE, start_callback)
```

Sync the wav loudness to `ParamMouthOpenY`
```python
...

live2d.clearBuffer()
model.Update()

# Call after Update, before Draw
if wavHandler.Update():  # Get the loudness (Rms) of the next wav frame segment; returns False if there is no next segment (audio finished)
    model.SetParamById(StandardParams.ParamMouthOpenY, wavHandler.GetRms() * lipSyncN)

model.Draw()

```
