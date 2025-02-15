模型的内存占用主要来自纹理（图片）

步骤：

1. 按原长宽比缩小模型的纹理图片分辨率，以 #42 中的模型为例，原纹理分辨率为 8192x8192，使用 windows 11 自带图片工具降低纹理分辨率至 1024x1024：

![Image](https://github.com/user-attachments/assets/2bfea3b6-0dcc-4bfb-bf70-95620cbfc321)

2. 使用官方的 Cubism Viewer 对缩放后的纹理进行 `防漏色处理`：

![Image](https://github.com/user-attachments/assets/df941492-7068-4b8d-a03f-e610e0ab3aa5)

实际运行时，内存占用由原来的 1G 降低至 100M

![Image](https://github.com/user-attachments/assets/abfd1227-0551-4525-8c5c-0a6c73394e5e)