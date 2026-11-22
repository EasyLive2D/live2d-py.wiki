解析 moc 文件工具（修改自[FreeLive](https://github.com/NiaBie/FreeLive)）：https://github.com/Live2DFun/Live2D/releases/download/v0.1.0/moc-to-json.zip

moc 中的数据以 json 格式呈现如下：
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

其中，Part （部件）可以理解为角色的头、手臂、身体等部位的数据。Part 包括两种数据，Deformer 是变形器，用于支持模型的动作变化；Component 为绘制数据，包含部件的网格顶点坐标、纹理坐标等内容。

## Component

Component 结构如下：

```json
{
    "UvMap": [],
    "IndexArray": [],
    "PivotPoints": []
}
```
UvMap 是纹理坐标，它是一个浮点数数组： [float1, float2, float3, float4, ...]。其中，(float1, float2) 组成第一个顶点的纹理坐标，依此类推。

IndexArray 是顶点的绘制顺序索引数组（用于构成图元三角形，参考 OpenGL 绘制）；PivotPoints 是顶点，也就是定义了当前 Part 在画布上形状的一系列二维坐标点。

值得注意的是，如果当前 Part 中包含了 `BDBoxGrid`（名称来自 Cubism 2.1 SDK），也就是扭曲变形器，那么 PivotPoints 中将不再是顶点在画布上的实际坐标，而是在该变形器所定义的网格上的 u、v 相对坐标，需要进行转换才能得到画布上的实际坐标。具体算法可以查看 [Live2D/V2/src/Core/WarpDeformer.cpp](https://github.com/EasyLive2D/live2d-py/blob/main/Live2D/V2/src/Core/WarpDeformer.cpp)。

## Deformer

Deformer 分为两种，旋转变形器（Rotation Deformer）和扭曲变形器（Warp Deformer）。

BDAffine 所定义的变换比较简单，主要的数据一目了然：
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

Warp Deformer 稍微复杂一点：

```json
{
    "Row": 5,
    "Column": 5,
    "PivotPoints": [float1, float2, float3, float4, ...]
}
```

Row 和 Col 代表网格水平和垂直方向上的格数，因此网格总共有 $$(Row + 1) \times (Col + 1)$$ 个顶点。该变形器的实现是：从 Part 的 Component 中获取顶点数据（实际上是在网格上的坐标），将这些顶点数据使用基于局部坐标点双线性插值从而得到实际画布上的坐标。在此还需考虑顶点在网格内和不在网格内的情况。

## Param 与图形绘制顶点坐标

"PivotPoints" 中的 "Pivot" 在 live2d 中应该是 "关键帧/关键控制点" 的意思。比如，Part "Eyelid" 会被参数（Param） "EyeL Open" 控制（也就是 Component 的 Pivots 属性中记录的 Param）。

假设在建模的时候，模型的 "Eyelid" 在 EyeLOpen 这个 参数 上有三个关键帧，如下图：

![1f9410bf3d0c5695978d4ef0ca0770b3](https://github.com/user-attachments/assets/ce8b7b99-37aa-4d27-9c13-51a85920bb05)

那么，moc 中就会保存 Eyelid 的三份顶点数据，分别是在每一个关键帧下的形状。

比如，一个三角形，PivotPoints = `[[第一帧的A点坐标，第一帧的B点坐标，第一帧的C点坐标]，[第二帧的A点坐标，第二帧的B点坐标，第二帧的C点坐标]，[第三帧的A点坐标，第三帧的B点坐标，第三帧的C点坐标]]`。
类比flash动画，Param 就是 live2d 中的时间轴，有很多时间轴/Param，这些时间轴上的时间彼此独立的变化，中间的过渡状态利用关键帧、Param的值和插值算法得到。

上面只是单个 Param 控制某个 Part 的例子，只有一个坐标轴，如果是两个则会是一个平面，比如下面，总共有2个参数控制同一个 part，每个参数上有 3个关键帧，那么 PivotPoints 中就会保存 2x3=6份顶点数据。

![b2687ff44885278dde3c4c14c884c291](https://github.com/user-attachments/assets/00490afb-686a-446b-af6c-1bfeb05c20d0)

PivotPoints 中的数据并不一定是最终坐标。Live2D 中有 部件（Part）、变形器（Deformer），如下图：

![f095e55f176444e86c075f713565c481](https://github.com/user-attachments/assets/d05388b2-79ce-4af7-bf03-5d379eea510a)

D_A.00 是 某个部件（Part）的 Component（DrawData），如果它被应用了变形器（即上图中的层级关系），那么它的坐标还要通过 父级的 变形器（Deformer） 所定义的坐标变换才能输出最终的坐标。（从坐标点上也可以看出，如果存在扭曲 Warp Deformer，DrawData的坐标点（PivotPoints）基本上小于10，甚至是介于0~1之间，远远小于画布尺寸）

一个 DrawData 是否有父变形器（needTransform），在json中判断：component 的 target id 是否为空，为空则是没有；如果不为空，且不等于 "DST_BASE_ID"，则存在父变形器。

Live2D 2.0 只有两种变形器，旋转变形器（Rotation Deformer，数据中包含 originX，reflectX, roationDeg等字段），扭曲变形器（Warp Deformer，包含 row，col 和 PivotPoints 字段）。

输出最终绘制坐标流程如下：
1. 拿到 DrawData/Component 的 PivotPoints 数据，根据当前的 Param 值计算出关键帧之间的过渡态顶点数据。
2. 判断是否 "存在父变形器/needTransform"，也就是上面关于 target id 的判断。
3. 如果存在父变形器，且父变形器是 Warp Deformer，则进行 warp 操作；如果父变形器是 Rotation Deformer，则进行旋转变换。如果 父变形器 也存在 它的父变形器，那么则继续进行变形操作，直到不再有父变形器。
4. 不存在，则可以直接作为最终绘制坐标。

上面的 D_A.00 就需要依次经过 Roughunselected TexturesRotation、...Curved Surface 两个变形器的坐标变换。

初步实现可以不考虑 param 的值，直接使用 PivotPoints 的第一组数据。

上面两种变形器的变形算法是比较复杂的，也是整个 live2d 框架中最核心的部分。算法部分主要在 [WarpDeformer.cpp](https://github.com/EasyLive2D/live2d-py/blob/main/Live2D/V2/src/Core/WarpDeformer.cpp) 和 [RotationDeformer.cpp](https://github.com/EasyLive2D/live2d-py/blob/main/Live2D/V2/src/Core/RotationDeformer.cpp) 的 SetupInterpolate、SetupTransform 和 TransformPoints 中。

