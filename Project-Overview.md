## live2d-py Library Structure

After installation (via pip or manual placement), `package/live2d` is the importable `live2d` module:

```
package\live2d
|-- __init__.py            # package entry: LogLevels / MotionPriority / StandardParamsV2 / StandardParamsV3 / init
|-- _live2d.pyd            # unified C extension (v2cpp + v3, dynamic library wrapping C++ functions)
|-- _live2d.pyi            # interface stubs & docs (type hints)
|-- FrameworkShaders      # shaders used for rendering (loaded by live2d.init())
|-- utils                  # Python utilities
|   |-- log.py             # logging utility
|   |-- lipsync.py         # lip sync utility
|   |-- canvas.py          # canvas utility
|   |-- image.py           # image utility
|   `-- opengl_functions.py
`-- v2                     # pure-Python Cubism 2.x implementation (deprecated, use live2d.Model)
```

Notes:
* `_live2d.pyd` (Windows) / `_live2d.so` (Linux/macOS): a dynamic library wrapping the C++ classes for Python, loaded by `__init__.py` on `import live2d`. The Cubism 2.1 / 3.0+ version is auto-detected when loading a model.
* `_live2d.pyi`: Python interface stub file, only used for IDE code completion.

### Repository Source Structure
```
live2d-py
|-- CMakeLists.txt # CMake configuration file
|-- Live2D         # Live2D SDK: Common / Glad / V2 / V3 (incl. prebuilt Core binaries and Framework sources)
|-- Wrapper        # CPython limited-API wrapper (Init.cpp / PyModel.cpp -> _live2d)
|-- cmake          # cmake project configuration scripts
|-- package        # the generated live2d-py package
|-- examples       # examples (glfw / pygame / pyqt / pyside / tkinter / facial capture, etc.)
|-- tests          # tests
|-- docs           # project documentation
`-- wiki           # this Wiki (submodule)
```

Module descriptions:

* `Live2D/V2`: the C++ port of Cubism 2.1 (v2cpp, transcribed from the pure-Python version), static library `Live2D::V2`
* `Live2D/V3`: Cubism 3.0+ (Cubism Native SDK), containing `Live2D::V3Core` (prebuilt Core), `Live2D::V3Framework`, `Live2D::V3`
* `Live2D/Common`: shared logging and the unified model interface `Live2D::IModel` (`Version()`/`IsV2()`/`IsV3()`, both wrappers hold an `IModel*`)
* `Live2D/Glad`: OpenGL loader
