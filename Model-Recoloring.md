**Recoloring must comply with the Live2D model author's license**

Some models support changing pupil/hair colors in VTS.

Implemented with `SetPartMultiplyColor`:
```python
partIds = model.GetPartIds()

# HitPart can be used to detect the part id at the mouse position
for i in ['ArtMesh207_Skinning', 'ArtMesh208_Skinning', 'ArtMesh209_Skinning', 'ArtMesh213_Skinning', 'ArtMesh212_Skinning', 'ArtMesh214_Skinning', 'ArtMesh211_Skinning','ArtMesh210_Skinning', 'ArtMesh215_Skinning', 'ArtMesh216_Skinning', 'ArtMesh217_Skinning',
          'ArtMesh218_Skinning' 
          ]:
    model.SetPartMultiplyColor(partIds.index(i), 212/255, 94/255, 116/255, 1.0)
```
Twin-tail recolor effect:

![Image](https://github.com/user-attachments/assets/de819e38-ebc3-4c9c-bc3e-5379589aaa41)

![Image](https://github.com/user-attachments/assets/88c5d1d0-1352-4fd6-ad61-fcbd445bd382)
