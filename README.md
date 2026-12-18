# Sonar AI Pro

海岛奇兵声呐行动的非官方手动推演助手。选择海域，标记命中或落空，查看推荐坐标。概率来自枚举或近似采样，关卡配置与实际游戏可能存在差异。

- [在线使用](https://jie-550w.github.io/Sonar-AI-Pro/)
- [下载离线网页版](https://github.com/jie-550W/Sonar-AI-Pro/raw/main/Sonar_AI_Pro_V4.html)
- [下载 PWA 部署包](https://github.com/jie-550W/Sonar-AI-Pro/raw/main/Sonar_AI_Pro_V4_PWA.zip)
- [Android 测试版与版本记录](https://github.com/jie-550W/Sonar-AI-Pro/releases)
- [完整原始发布包](Sonar_AI_Pro_GitHub_Release.zip)

## 使用

先核对地图尺寸和剩余舰队。点击标记模式，再点对应格。击沉时选中命中格并确认。可在方格和菱形视图间切换。若撤销后仍有矛盾，请检查间隔规则。

## Android 4.5

Android 8+，使用 WebView 加原生悬浮窗。授权显示在其他应用上层后启动，拖动标题栏移动，减号折叠。没有联网、录屏或无障碍权限。数字键盘输入可能受限。测试签名可能随构建变化，尚未真机验证。

使用 JDK 17、Android SDK 35、Gradle 8.9，执行 `gradle assembleDebug`。网页位于 docs，安卓资源位于 app/src/main/assets。各版本目前需同步维护。

参考 [BoomBeachSonarDetection](https://github.com/a2778396472-ops/BoomBeachSonarDetection)。本项目未指定开源许可证，与 Supercell 无官方关联。
