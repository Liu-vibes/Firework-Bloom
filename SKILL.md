---
name: firework-bloom
description: 启动和使用 Firework Bloom 透明桌宠，在 Windows 任务栏上方让黑白猫、橘猫和暹罗猫轮流放电子烟花。适用于点播「羊」字烟花、旋转陀螺鞭、调整大小或分享桌宠。
---

# Firework Bloom

在 Windows 10 或 11 上使用，需要 .NET Framework 4.8。程序离线运行，无需修改壁纸。此版本最左边的烟花筒印着「羊」，第一发和压轴都会绽放出这个字。

用户要启动时，用 PowerShell 运行本 Skill 目录中的「assets/Firework Bloom.exe」。把下例中的 $skillDir 设为本 Skill 目录的绝对路径。

~~~powershell
$app = Join-Path $skillDir 'assets\Firework Bloom.exe'
Start-Process -FilePath $app -WorkingDirectory (Split-Path -Parent $app)
~~~

- 如果用户只想看「羊」字烟花，首次启动时给 Start-Process 加上 -ArgumentList '--willow'。常规启动会让三只猫各放一轮。
- 启动前先查看 Firework Bloom 是否正在运行。重复启动会唤醒桌宠或随机放一款。已启动时，点击最左边的红筒即可点播「金柳满天」。
- 点击小猫指定点火者，点击包装选款。右键小猫或托盘猫头，可以选择「自动连放」「暂停动画」或「退出 Firework Bloom」。更多玩法见 [使用说明](assets/使用说明.txt)。
- 用户只问玩法时直接回答。需要复制成品时，提供 assets 中的程序和使用说明。公开版的包装与空中绽字固定，未提供换字工具。