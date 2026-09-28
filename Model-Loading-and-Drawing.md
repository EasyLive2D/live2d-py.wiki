Since `1.0.0`, Cubism 2.1 and Cubism 3.0 (including 4.0) models are loaded by the unified `live2d.Model` with an identical interface.

## 1. Import the Library

```python
import live2d
```

## 2. Initialize
Before loading and using Live2D models, initialize the live2d module:
```python
live2d.init()
```

## 3. Enable OpenGL
After setting up the OpenGL context in your window library, initialize the OpenGL function pointers. The method differs per window library; using Pygame as an example:
```python
import pygame
from pygame.locals import *

display = (800, 600)
pygame.display.set_mode(display, DOUBLEBUF | OPENGL)

live2d.glInit()
```

## 4. Load the Model
After all the steps above, you can create a `Model` and load a local model. `LoadModelJson` auto-detects the model version from the JSON content:

Cubism 3.0+ model directory (example):
```
Resources\Haru
|-- Haru.2048
|-- Haru.cdi3.json
|-- Haru.moc3
|-- Haru.model3.json
|-- Haru.model3.json.bak
|-- Haru.physics3.json
|-- Haru.pose3.json
|-- Haru.userdata3.json
|-- expressions
|-- motions
`-- sounds
```

Cubism 2.1 model directory (example):
```
Resources\haru
|-- haru.moc
|-- haru.model.json
`-- motions
```

```python
model = live2d.Model()
# Cubism 3.0+ model
model.LoadModelJson("./Resources/Haru/Haru.model3.json")
# or a Cubism 2.1 model
model.LoadModelJson("./Resources/haru/haru.model.json")

print(model.Version())  # 3 or 2
```

`LoadModelJson` creates the internal Renderer by default (requires an OpenGL context). To load the model before creating a context, pass `create_renderer=False` and call `CreateRenderer` yourself later:

```python
model.LoadModelJson("./Resources/Haru/Haru.model3.json", create_renderer=False)
# ... after creating the OpenGL context ...
model.CreateRenderer(maskBufferCount=2)  # maskBufferCount defaults to 1
```

### Loading from an in-memory JSON string

If the JSON content is already in memory (e.g. read from a zip/network/database), use `LoadFromJsonString` — no need to write a temporary file first:

```python
with open("./Resources/Haru/Haru.model3.json", encoding="utf-8") as f:
    text = f.read()

model = live2d.Model()
# root_path is the asset root directory (optional, defaults to the current working
# directory); a missing trailing separator is added automatically
model.LoadFromJsonString(text, "./Resources/Haru", create_renderer=False)
model.CreateRenderer(maskBufferCount=2)  # call after creating the OpenGL context

print(model.Version())  # 3 or 2 — auto-detected from the moc magic bytes, same as LoadModelJson
```

Path rules: the asset paths inside the JSON (`Moc`, `Textures`, `Motions`, `Expressions`, `Physics`, `Pose`, ...) are **guaranteed by the caller to be directly readable** — absolute paths are used as-is; relative paths are resolved against `root_path`. A `ValueError` is raised when the JSON cannot be parsed, or the moc file is missing / has a wrong magic.

## 5. Set the Size
Call the `Model`'s `Resize` method whenever the window size changes. **On initial load, call it once even if the size hasn't changed; otherwise the model may display with a wrong scale and hit testing will be misaligned.**
```python
model.Resize(800, 600)
```

## 6. Draw the Model
Each frame, clear the canvas with `live2d.clearBuffer` (you may substitute other OpenGL calls). Reset the model's various parameters with `Model.Update`, then call `Model.Draw` to draw. Depending on the window library, you may also need to call a buffer-flip function.

**To control model parameters**, call `SetParamById`/`AddParamById` between `Update` and `Draw`.
```python
live2d.clearBuffer()

# Initialize breathing, motion, pose, expression, part opacities, etc. (if the corresponding features are enabled)
model.Update()

# Turn the face 15 degrees to the right
# Direct assignment
model.SetParamById("ParamAngleX", 15, 1.0)
# Add on top of the current value
# model.AddParamById("ParamAngleX", 15)

# Draw
model.Draw()
```

## 7. Release Memory
When the live2d module is no longer needed, call `live2d.dispose` to release memory.
```python
del model
live2d.dispose()
```

## 8. Options
```python
# Logging
live2d.enableLog(True)                    # enabled by default
live2d.setLogLevel(live2d.LogLevels.LV_DEBUG)
# Auto breathing (enabled by default)
model.SetAutoBreath(False)
# Auto blinking (enabled by default)
model.SetAutoBlink(False)
```

## Complete Example

A minimal runnable example (Pygame):

```python
import pygame
import live2d

def main():
    pygame.init()
    live2d.init()

    display = (300, 400)
    pygame.display.set_mode(display, pygame.DOUBLEBUF | pygame.OPENGL)
    live2d.glInit()

    model = live2d.Model()
    model.LoadModelJson("path/to/model3.json")
    model.Resize(*display)

    running = True
    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            elif event.type == pygame.MOUSEBUTTONUP:
                model.SetRandomExpression()
                model.StartRandomMotion()

        live2d.clearBuffer()
        model.Update()
        model.Draw()
        pygame.display.flip()

    live2d.dispose()
    pygame.quit()

if __name__ == "__main__":
    main()
```

More complete examples (GLFW/PyQt/PySide/Tkinter/multiple models/backgrounds, etc.) can be found in the [examples](https://github.com/EasyLive2D/live2d-py/tree/main/examples/) folder — `main_pygame_simple.py` is the minimal example above.
