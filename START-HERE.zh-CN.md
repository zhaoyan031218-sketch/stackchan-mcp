# CoreS3 猫耳五条悟表情包：gojo-20261201.1

基于已通过用户实机验收的 recovery-20261118.3，仅替换固件内嵌表情。
沿用现有语音、摄像头、麦克风、网络、显示和配网代码。
本次新表情仍需用户烧录后验收。

[下载烧录包](https://github.com/zhaoyan031218-sketch/stackchan-mcp/raw/refs/heads/codex/gojo-faces-20261201/releases/cores3-gojo-20261201.1.zip)

完整解压到新文件夹，用数据 USB 线接上 CoreS3，关闭串口监视器。
在新包目录打开 PowerShell：

```powershell
.\START-SETUP.cmd --flash-only --port COM7
```

若实际端口不是 COM7，请替换为设备管理器中的端口。
此模式保留 .3 的 Wi-Fi 和设备 token，不重新配置 Railway／Kelivo。
直接双击不带参数的 START-SETUP.cmd 会进入首次设置流程；这次升级使用上面的命令。

烧录完成后等待机器人重启、连网。在 Kelivo 检查 online=True，
依次切换 calm、thinking、happy、sleepy、shy、smug、pouty，最后测试一句短语音。

[下载离线屏幕预览](https://github.com/zhaoyan031218-sketch/stackchan-mcp/raw/refs/heads/codex/gojo-faces-20261201/releases/cores3-gojo-preview-20261201.1.zip)，
解压后打开 index.html。这是按固件显示规则模拟的预览，不是实机录像。

[包内详细说明](docs/cores3-gojo-20261201.1-README.zh.txt) ·
[素材与验证记录](docs/gojo-face-assets-troubleshooting-2026-12-01.md) ·
[发布文件校验值](releases/SHA256SUMS.txt)

当前固件运行代码保留 .3 原样，因此 BOOT 日志仍显示 recovery-20261118.3；
新表情版本由包名、素材 manifest 和 firmware.bin 的 SHA-256 确认。
旧 .3 烧录包保持不变，留作回退材料。不要整片擦除设备。
