# CoreS3 表情绘画参考

这里提供 recovery-20261118.3 原表情的可下载参考文件，不是烧录更新。

- [下载逐帧参考包：42 张 PNG（68,063 字节）](cores3-face-drawing-reference-20261124.zip?raw=true)
- [打开 calm 第 1 帧](A_calm_frame_01.png)
- [下载原始七套 GIF（90,087 字节）](cores3-current-faces-20261124.zip?raw=true)

下载 PNG 包后解压，打开 index.html 可浏览所有帧。用另一个 ChatGPT 窗口绘画时，把所需 PNG 作为图片附件上传；不要假定它能访问另一窗口的 /workspace 路径。推荐先上传 A_calm/frame_01.png 确定角色，再使用对应表情的 frame_01.png 至 frame_06.png 逐帧绘制。

## 保持现有格式

全部表情为 6 帧，每帧 170 ms，无限循环。F_smug 为 288×288，其余为 192×192。严格保留当前格式时以这些实际尺寸为准。PNG 保留原画布与透明度；机器人将透明部分显示为黑色。

原 GIF 包中的“统一 192×192”是可选的新稿尺寸建议，严格保持现有格式时不要对 smug 应用该建议。

42 张 PNG 均由原 GIF 解码，逐像素核对相等；七个 GIF 逐字节确认存在于 .3 固件的 firmware.bin 中。原数据来源：提交 ca8f186837716fca72e151af6d6193496a99a91e 的 firmware/src/gif_assets.h。

## SHA-256

```text
05d08addbbe75bdcd21de39b3f7776f07766784a70f533c15db02516668a1cf4  cores3-face-drawing-reference-20261124.zip
c092a2b9fd673520ff59f0732a2009e0d43e2e1a4d927d703014b67985520871  cores3-current-faces-20261124.zip
```
