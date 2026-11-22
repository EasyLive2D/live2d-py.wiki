A tool for parsing moc files (modified from [FreeLive](https://github.com/NiaBie/FreeLive)): https://github.com/Live2DFun/Live2D/releases/download/v0.1.0/moc-to-json.zip

The data in a moc, presented as JSON:
```json
{
    "canvasWidth": 1024,
    "canvasHeight": 1024,
    "Parts": [
        {
            "Components": [],
            "Deformers": []
        }
    ],
    "Params": []
}
```

Here, a Part can be understood as the data of a character's head, arms, body, or other body parts. A Part contains two kinds of data: Deformers, which support the model's motion changes, and Components, which are draw data containing the part's mesh vertex coordinates, texture coordinates, etc.

## Component

The Component structure:
```json
{
    "UvMap": [],
    "IndexArray": [],
    "PivotPoints": []
}
```
UvMap holds texture coordinates as a float array: `[float1, float2, float3, float4, ...]`, where (float1, float2) form the texture coordinates of the first vertex, and so on.

IndexArray is the vertex draw-order index array (used to build triangle primitives; see OpenGL drawing); PivotPoints are the vertices — a series of 2D coordinate points defining the current Part's shape on the canvas.

Notably, if the current Part contains a `BDBoxGrid` (the name comes from the Cubism 2.1 SDK), i.e. a warp deformer, then the PivotPoints no longer hold the actual on-canvas vertex coordinates, but relative u/v coordinates on the grid defined by that deformer, which must be transformed to obtain the actual canvas coordinates. See [Live2D/V2/src/Core/WarpDeformer.cpp](https://github.com/EasyLive2D/live2d-py/blob/main/Live2D/V2/src/Core/WarpDeformer.cpp) for the specific algorithm.

## Deformer

There are two kinds of deformers: Rotation Deformer and Warp Deformer.

The transform defined by BDAffine is relatively simple; the main data is self-explanatory:
```json
{
    "Affines": [
        {
            "Type": 69,
            "OriginX": 0.493657053,
            "OriginY": 0.3299576,
            "ScaleX": 1.0,
            "ScaleY": 1.0,
            "Rotation": -7.63333149e-14,
            "ReflectX": false,
            "ReflectY": false
        }
    ]
}
```

The Warp Deformer is a bit more complex:

```json
{
    "Row": 5,
    "Column": 5,
    "PivotPoints": [float1, float2, float3, float4, ...]
}
```

Row and Col are the number of grid cells horizontally and vertically, so the grid has a total of $$(Row + 1) \times (Col + 1)$$ vertices. This deformer's implementation is: take the vertex data from the Part's Component (actually coordinates on the grid), and bilinearly interpolate those vertices based on local coordinate points to obtain the actual canvas coordinates. Cases where vertices fall inside or outside the grid must both be handled here.

## Param and Drawing Vertex Coordinates

The "Pivot" in "PivotPoints" likely means "keyframe/key control point" in live2d. For example, the Part "Eyelid" is controlled by the Param "EyeL Open" (i.e. the Params recorded in the Component's Pivots property).

Suppose that during modeling, the model's "Eyelid" has three keyframes on the EyeLOpen param, as in:

![1f9410bf3d0c5695978d4ef0ca0770b3](https://github.com/user-attachments/assets/ce8b7b99-37aa-4d27-9c13-51a85920bb05)

Then the moc stores three copies of the Eyelid's vertex data — the shapes at each keyframe.

For example, for a triangle, PivotPoints = `[[point A, point B, point C of frame 1], [A, B, C of frame 2], [A, B, C of frame 3]]`. By analogy with Flash animation, Param is the timeline in live2d — there are many timelines/Params whose time axes change independently; in-between states are computed from keyframes, param values, and interpolation algorithms.

The above is only the case of a single Param controlling a Part, i.e. one coordinate axis. With two Params controlling the same part, each with 3 keyframes, the result is a plane and PivotPoints stores 2x3=6 copies of vertex data.

![b2687ff44885278dde3c4c14c884c291](https://github.com/user-attachments/assets/00490afb-686a-446b-af6c-1bfeb05c20d0)

The data in PivotPoints is not necessarily the final coordinates. Live2D has Parts and Deformers, as shown:

![f095e55f176444e86c075f713565c481](https://github.com/user-attachments/assets/d05388b2-79ce-4af7-bf03-5d379eea510a)

D_A.00 is a Part's Component (DrawData). If a deformer is applied to it (i.e. the hierarchy in the figure above), its coordinates must also pass through the coordinate transform defined by its parent Deformer before the final coordinates are output. (It can also be seen from the coordinate values that when a Warp Deformer exists, the DrawData's coordinate points (PivotPoints) are mostly below 10, or even between 0 and 1 — far smaller than the canvas size.)

Whether a DrawData has a parent deformer (needTransform) can be determined from the JSON: if the component's target id is empty, there is none; if it is non-empty and not equal to "DST_BASE_ID", a parent deformer exists.

Live2D 2.0 has only two kinds of deformers: Rotation Deformer (whose data contains fields like originX, reflectX, rotationDeg) and Warp Deformer (containing row, col, and PivotPoints fields).

The flow for outputting final drawing coordinates:
1. Take the DrawData/Component's PivotPoints data and, based on the current Param values, compute the in-between vertex data between keyframes.
2. Check whether a "parent deformer exists / needTransform" — i.e. the target id check above.
3. If a parent deformer exists and it is a Warp Deformer, perform the warp operation; if it is a Rotation Deformer, perform the rotation transform. If the parent deformer itself has a parent deformer, continue transforming until no parent deformer remains.
4. If none exists, the coordinates can be used directly as final drawing coordinates.

D_A.00 above must pass through the coordinate transforms of Roughunselected TexturesRotation, ...Curved Surface — two deformers in sequence.

For an initial implementation, the param values can be ignored and the first set of PivotPoints data used directly.

The two deformer algorithms above are quite complex and form the core of the entire live2d framework. The algorithm parts mainly live in [WarpDeformer.cpp](https://github.com/EasyLive2D/live2d-py/blob/main/Live2D/V2/src/Core/WarpDeformer.cpp) and [RotationDeformer.cpp](https://github.com/EasyLive2D/live2d-py/blob/main/Live2D/V2/src/Core/RotationDeformer.cpp) (`SetupInterpolate`, `SetupTransform`, and `TransformPoints`).
