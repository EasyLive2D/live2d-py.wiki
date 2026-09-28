A model's memory usage mainly comes from its textures (images).

Steps:

1. Downscale the model's texture image resolution while keeping the original aspect ratio. Taking the model in issue #42 as an example, its original texture resolution is 8192x8192 — use the built-in Windows 11 image tool to reduce it to 1024x1024:

![Image](https://github.com/user-attachments/assets/2bfea3b6-0dcc-4bfb-bf70-95620cbfc321)

2. Use the official Cubism Viewer to apply `anti-color-bleed processing` (防漏色处理) to the downscaled texture:

![Image](https://github.com/user-attachments/assets/df941492-7068-4b8d-a03f-e610e0ab3aa5)

At runtime, memory usage drops from 1G to 100M:

![Image](https://github.com/user-attachments/assets/abfd1227-0551-4525-8c5c-0a6c73394e5e)
