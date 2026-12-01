# 猫耳五条悟表情：素材转换、兼容性与交付

## 请求与基线

用户上传七种心情、每种六帧的定稿 PNG，要求沿用原有表情名称、帧序和播放节奏，
交付可直接烧录的固件。原始 ZIP 为 30,387,143 字节，SHA-256：
`94cd2ed42ffacc8224189afe678a0ac75134f69e907f8a2bda722057cb65f238`。

基线是 `ca8f186837716fca72e151af6d6193496a99a91e`，即已由用户确认语音、摄像头等功能正常的
recovery-20261118.3。运行代码没有修改；`firmware/src/` 只更新 `gif_assets.h`。
语音、网络、USB 配网、摄像头、麦克风和 GIF 渲染器保留基线内容。
因此开机日志仍标记 recovery-20261118.3，素材版本由本次包名和校验值标识。
Railway 部署分支没有更新。

## 检查和处理

- 安全展开 ZIP，验证 42 张文件均能完整解码，没有丢帧；全部为 1254×1254 RGBA。
- 保留原文件 `frame_01` 到 `frame_06` 的顺序，包括用户有意重复的帧。
- 将整张画布的透明度合成到黑底，再用 Pillow 13.0.0 的 Lanczos 缩为 192×192。
  没有重绘、裁切人物、重新编排动作或逐帧改变对齐。
- 每组六帧共用一个 256 色调色板，使用 median-cut、保留纯黑颜色、不加抖色。
- 每帧独立编码为完整画布，避免 GIF 优化器自动合并帧或裁成局部变化区域。
  保留六帧、每帧 170ms、无限循环、disposal=2；不透明黑底覆盖前一帧。

每个源 PNG 和成品 GIF 的哈希记录在
[`faces/gojo-20261201/manifest.json`](../faces/gojo-20261201/manifest.json)。

## smug 画布的兼容处理

旧素材 `F_smug` 为 288×288，其余为 192×192。当前显示程序固定放大 5/4 倍，
直接把新整幅图填满 288 画布会超出 320×240 屏幕，造成裁切。

本次保持 288×288 文件规格，将完整缩小后的 192×192 内容放在黑画布的 `(32,0)`。
显示程序取样后，内容恰好落在屏幕 `(40,0)` 的 240×240 区域，与其他六种表情一致。
源 GIF 单独打开时会有不对称留白，设备显示结果则完整、居中。
逐像素模拟已覆盖 42 帧，每帧完整的 320×240 屏幕。
该适配不需要改动已验证的渲染代码。

## 验证结果

- Pillow：七个 GIF 共 42 帧，逐帧验证画布、帧时长、循环标记、完整帧矩形和解码像素。
- 独立重建：原 PNG 哈希、帧顺序及转换后像素全部匹配 manifest 和编码结果。
- 实际解码库：使用固件同版本 AnimatedGIF 2.2.3 构建 Linux C++ 验证程序，
  解码 42 帧、8640 条完整扫描线；RGB565 像素与独立 Pillow 转换结果一致。
- `python scripts/generate_gif_assets.py --check`：头文件与七个源 GIF 一致。
- Runtime 固件构建成功：应用镜像 1,790,320 字节；链接 RAM 115,452 / 327,680 字节，
  Flash 1,789,961 / 6,553,600 字节。
- Python 全套：745 passed、3 skipped。新工作树首次运行时缺少 native ArduinoJson
  头文件导致三个集成用例跳过；安装原锁定的 native 依赖后，整个
  `tests/test_outbound_wire.py` 重跑 6 passed，包括全部三个跳过用例。
- PlatformIO native：134 / 134 通过。
- Ruff、Pyright、cppcheck high 检查通过。
- 包内 `setup_prebuilt.verify_package` 验证通过；CRC、文件 SHA-256、ESP32-S3 镜像
  和兼容分区布局检查通过。所有七个新 GIF 的完整字节都存在于应用镜像中。
- bootloader、partitions、boot_app0 和全部 USB 配置/烧录辅助文件，均与已工作的 .3 包
  逐字节相同。NVS `0x9000–0xdfff` 不在四个镜像的写入范围内。

临时转换脚本、解码器、屏幕模拟和检查日志保留在本次工作树的忽略目录 `work/`。
本次未连接用户实体设备，屏幕亮度、实际帧率、Wi-Fi 与语音仍需刷入后确认。

## 交付

`cores3-gojo-20261201.1.zip`：1,227,735 字节。
SHA-256：`b37b1de53677bb4ecc6df83971e4cb0fb9820f9726c97dae55272d3c2413e6cb`。

应用镜像 SHA-256：`1bfd132a70d8b4be10b8e0b8fb61457bc9bbd653744c470f9c172cea2c6fd7b5`。

`cores3-gojo-preview-20261201.1.zip`：580,938 字节。
SHA-256：`4045a4efdc8275b6000eca6be1af4e005aaa806e82f31e7daf89d193575cf43a`。
预览包解压后打开 index.html；它模拟固件显示规则，不是实机录像。

打包器增加可选 `--readme` 参数，默认行为不变。本次包内使用专用新表情升级说明，
仍纳入原有 SHA-256 和 ZIP 完整性校验，不修改通用烧录流程。

```sh
python scripts/package_firmware.py \
  --build-dir firmware/.pio/build/m5stack-cores3-runtime \
  --boot-app0 /workspace/.platformio/packages/framework-arduinoespressif32/tools/partitions/boot_app0.bin \
  --profile runtime-configurable \
  --readme docs/cores3-gojo-20261201.1-README.zh.txt \
  --output releases/cores3-gojo-20261201.1.zip
```

已配置的 Windows 用户完整解压后运行：

```powershell
.\START-SETUP.cmd --flash-only --port COM7
```

然后确认 online=True，逐个切换七种心情，再播放一个短句。
旧 recovery-20261118.3 包保留原样，作为需要时的回退材料。
