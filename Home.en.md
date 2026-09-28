This Wiki is open for editing — feel free to contribute documentation, usage tips, and share your experience~

中文版：[Home](https://github.com/EasyLive2D/live2d-py/wiki/Home)

live2d-py is a Live2D library implemented as a Python C Extension.

live2d-py is built with CMake. Its main modules include: `Glad`, an OpenGL API management library; `Core` and `Native Framework` officially released by Cubism Live2D; a `Main` module modified from the official `Sample`; and a `Wrapper` module that wraps the former three for Python.

The main purpose of this project is to provide Live2D rendering capabilities for Python.

Additionally, you can strip the Python wrapper from this project and develop C/C++ Live2D applications using only its C modules (`Core`, `Framework`, `Main`), or write C binding libraries for other programming languages (such as [alive2d](https://github.com/EasyLive2D/alive2d)) to provide Live2D rendering capabilities.

## Getting Started

Since `1.0.0`, **Cubism 2.1 and Cubism 3.0 (including 4.0) models are loaded by the same class, `live2d.Model`**. The model version is detected automatically from the model JSON:

```python
import live2d

live2d.init()

model = live2d.Model()
model.LoadModelJson("path/to/model3.json")  # Cubism 3.0+ model (.model3.json)
# or
model.LoadModelJson("path/to/model.json")   # Cubism 2.1 model (.model.json)

print(model.Version())   # 3 or 2
print(model.IsV3())      # True / False
```

- Cubism 2.1 models are implemented as a C++ port (v2cpp), far more performant than the pure-Python version
- The pure-Python `live2d.v2` is deprecated (prints a notice on import); use `live2d.Model` instead
- See [package/live2d/_live2d.pyi](https://github.com/EasyLive2D/live2d-py/tree/main/package/live2d/_live2d.pyi) for the complete interface stubs

Usage examples combining with various graphics libraries can be found in the [examples](https://github.com/EasyLive2D/live2d-py/tree/main/examples/) folder.

## Python Versions & Platforms

:white_check_mark:: available, supported, verified

:question:: not tested yet

:construction:, :x:: build issues or platform compatibility issues pending

|Platform|Python Version| `live2d.Model` |Build Status|PyPI|
|--------|--------------|----------------|------|----------|
|macOS  arm64| `>=3.11`|:white_check_mark:|:white_check_mark:|:white_check_mark:|
|Windows x64| `>=3.11`|:white_check_mark:|:white_check_mark:|:white_check_mark:|
|Ubuntu/Arch Linux, x64| `>=3.11`|:white_check_mark:|:white_check_mark:|:white_check_mark:|

Notes:

* Python `>=3.11` is required
* Models exported from Cubism 2.X: files are usually named `XXX.moc`, `XXX.model.json`, `XXX.mtn`
* Models exported from Cubism 3.0 and above: files are usually named `XXX.moc3`, `XXX.model3.json`, `XXX.motion3.json`
* The Cubism Core and Framework are included in this repository (under `Live2D/`) — no separate SDK download needed

## Pages

* [Installation](https://github.com/EasyLive2D/live2d-py/wiki/Installation)
* [Build](https://github.com/EasyLive2D/live2d-py/wiki/Build)
* [Model Loading and Drawing](https://github.com/EasyLive2D/live2d-py/wiki/Model-Loading-and-Drawing)
* [Parameter Control](https://github.com/EasyLive2D/live2d-py/wiki/Parameter-Control)
* [Motion Playback](https://github.com/EasyLive2D/live2d-py/wiki/Motion-Playback)
* [Expression Control](https://github.com/EasyLive2D/live2d-py/wiki/Expression-Control)
* [Lip Sync](https://github.com/EasyLive2D/live2d-py/wiki/Lip-Sync)
* [Part Control](https://github.com/EasyLive2D/live2d-py/wiki/Part-Control)
* [Model Recoloring](https://github.com/EasyLive2D/live2d-py/wiki/Model-Recoloring)
* [Facial Capture](https://github.com/EasyLive2D/live2d-py/wiki/Facial-Capture)
* [Log Output](https://github.com/EasyLive2D/live2d-py/wiki/Log-Output)
* [FAQ](https://github.com/EasyLive2D/live2d-py/wiki/FAQ)
* [Reducing Model Memory Usage](https://github.com/EasyLive2D/live2d-py/wiki/Reducing-Model-Memory-Usage)
* [Project Overview](https://github.com/EasyLive2D/live2d-py/wiki/Project-Overview)

## 页面导航（中文）

* [安装](https://github.com/EasyLive2D/live2d-py/wiki/安装)
* [编译](https://github.com/EasyLive2D/live2d-py/wiki/编译)
* [模型加载与绘制](https://github.com/EasyLive2D/live2d-py/wiki/模型加载与绘制)
* [参数控制](https://github.com/EasyLive2D/live2d-py/wiki/参数控制)
* [动作播放](https://github.com/EasyLive2D/live2d-py/wiki/动作播放)
* [表情控制](https://github.com/EasyLive2D/live2d-py/wiki/表情控制)
* [口型同步](https://github.com/EasyLive2D/live2d-py/wiki/口型同步)
* [Part 控制](https://github.com/EasyLive2D/live2d-py/wiki/Part控制)
* [模型改色](https://github.com/EasyLive2D/live2d-py/wiki/模型改色)
* [简易面部动捕](https://github.com/EasyLive2D/live2d-py/wiki/简易面部动捕)
* [日志输出](https://github.com/EasyLive2D/live2d-py/wiki/日志输出)
* [常见问题](https://github.com/EasyLive2D/live2d-py/wiki/常见问题)
* [降低 Live2D 模型内存占用](https://github.com/EasyLive2D/live2d-py/wiki/降低Live2D模型内存占用)
* [项目一览](https://github.com/EasyLive2D/live2d-py/wiki/项目一览)
