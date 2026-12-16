# uu的神

> **当前版本**：v2.2（versionCode 78）。本版在 v2.1 基础上新增「锁频时也触发高温保护」与「接管游戏魔盒」开关，修复重启后残留锁频标记被自动复用的问题，并保留原版单入口与保活、温控恢复修复。v1.9（versionCode 69）及以上使用 `update-v2.json` 在线更新；v1.8 及更早版本不再提供在线更新，需手动安装 v1.9 或更新版本。
>
> **注意**：高温保护默认关闭，持续锁频期间默认跳过高温保护；长时间高负载有发热与重启风险，请按需在「个性化设置 → 高温保护」中打开「手机太热时自动降温」和（如需）「锁频时也触发高温保护」。

iQOO 15 Ultra (V2546A) 的 GPU / CPU 频率调节工具（Android）。

通过 root 调整 CPU/GPU 频率，提供多档模式、自定义频率、悬浮窗频率小窗和个性化外观。
支持 **临时 root + Shizuku** 与 **永久 root（直接 su）** 两种方式。

## 功能

- 实时显示 CPU 小核 (cpu0–5)、大核 (cpu6–7)、GPU 的当前频率与上下限，以及电池/CPU 温度
- 四种模式：
  - 极致性能：cpu0–5 3.63GHz / cpu6–7 4.61GHz / GPU 1200MHz（锁频）
  - 性能模式：cpu0–5 3.63GHz / cpu6–7 4.26GHz / GPU 1200MHz（锁频）
  - 均衡模式：cpu0–5 上限 2.36GHz / cpu6–7 上限 2.67GHz / GPU 826MHz（自动降频）
  - 省电模式：cpu0–5 上限 1.44GHz / cpu6–7 上限 1.38GHz / GPU 500MHz（自动降频）
- 自定义频率：从设备支持的频率档里选择
- 温控冻结/解冻开关、boost 高频档开关
- 恢复默认：解冻温控、关闭 Boost，把频率交回系统管理
- 悬浮窗：在其他应用上层显示小核 / 大核 / GPU / 内存 四条进度条（显示内容可自定义勾选），点击可收成单项；另有独立温度浮窗（CPU 温度 / 电池温度点按切换），浮窗背景透明材质、透明度可调
- v1.8：GPU 满频修复（解锁 GPU 冷却设备与 kgsl 功率限制）、移除 90°C CPU 硬件热限模块、锁频时暂停会改频的性能服务并保留游戏助手/键盘；高温调校较激进，如出现过热或功能异常请点「恢复默认」
- 应用专属频率：给单个应用设定档位/自定义频率，切过去自动应用，离开恢复全局
- v2.1：从 uu神 中移除风扇测试版入口与相关功能，恢复原版单入口；保留 v70–v73 的保活与温控恢复修复
- v2.2：新增「锁频时也触发高温保护」（CPU 最高温阈值下限 80°C）与「接管游戏魔盒」开关（默认开启：锁频时冻结游戏魔盒守护与 GameWatch，保留游戏助手界面进程）；锁频启动时清理跨重启残留的锁频标记；高温保护默认关闭
- 智能模式：未单独配置的应用按类型自动分配（游戏→中高性能、视频/社交→均衡、其它→跟随全局）
- 游戏时持续锁频：每 0.5 秒写回频率，压过游戏助手的改频；可选择「接管游戏魔盒」
- 运行内存：显示总内存 / 可用 / 内存融合(zram)，支持「温和清理」（只杀后台进程）与「强制清理」（force-stop，需谨慎）
- 后台保活：前台服务 + 常驻通知（通知显示实时频率/温度，并带极致/均衡/恢复默认快捷按钮）
- 其他应用保活：勾选应用加入系统 Doze 白名单、设为活跃待机分组，并跳过本 App 的内存清理
- 高温保护：可选 电池温度 / CPU 最高温 作为来源，超过阈值自动恢复默认；降温后自动重新监控；可单独设置「锁频时也触发高温保护」
- 自动化：充电时切均衡、电量 ≤ 20% 切省电，条件消失恢复上次手动档位
- 自检（root/Shizuku/权限/温控/保活）、性能曲线、配置导出/导入、诊断日志导出
- 桌面快捷方式（长按图标：极致/均衡/恢复默认）、快捷设置磁贴「uu 神 模式」
- 个性化（左右滑动切换页面，折叠分组 + 展开动画）：
  - 封面/背景/视频背景（可调音量）
  - 背景透明度（除文字外全部透明）
  - 全屏背景、白色/黑色/跟随系统
  - 面板颜色（自定义/随季节）、文字颜色、强调色（色相+明度+黑/白）
  - 天气粒子（按定位当地天气自动显示晴/云/雨/雪/雾/雷雨）
  - 节日彩蛋（春节/元宵/国庆/圣诞/元旦，各自独立效果）
  - 更新、还原上一次设置/恢复默认外观
- 每次打开弹出使用说明公告，可收起成一行
- 更新检查：从 JSON 地址检查新版本并提示更新

## 使用条件

- 首次使用前记得给「使用情况访问」权限（用于应用专属频率的前台识别）
- 建议把 App 的省电策略设为「无限制 / 允许后台高耗电」，否则后台锁频/应用专属频率/悬浮窗会被系统清掉

- 机型：iQOO 15 Ultra (V2546A)
- 临时 root（需要保持 Shizuku 运行）或永久 root（直接 su）
- Android 13 及以上（minSdk 21）

## 安装

直接安装仓库根目录的 `uu-shen.apk`（或从最新 Release 下载）。

第一次打开时按提示授予 Shizuku 权限与 root 权限；悬浮窗需要“显示在其他应用上层”权限。

## 注意

- v1.8 的调校较激进（含解锁 90°C 硬件热限、停性能服务），发热和稳定性风险更高；出现异常请立即点 App 内「恢复默认」。
- v2.2 默认关闭高温保护；持续锁频会停用会改频的性能 / 温控服务并卸载 90°C 硬件热限，长时间高负载存在发热和重启风险。若出现重启、卡死或异常，请立即点「恢复默认」或关闭持续锁频。
- 「接管游戏魔盒」默认冻结游戏魔盒守护与 GameWatch；如遇游戏内浮窗、输入法或特定游戏异常，可关闭该开关。

- 所有调频改动只在运行期生效，重启手机后恢复。
- 冻结温控后系统不再按温度自动降频，温度保护也会暂停——请自行做好散热，注意温度。
- 关闭温控有烧机风险，使用造成的后果自负。
- 仅适用于 iQOO 15 Ultra (V2546A)，其他机型可能不工作。

## 更新检查（可选）

`update-v2.json` 格式：

```json
{
  "versionCode": 13,
  "versionName": "1.0",
  "url": "https://raw.githubusercontent.com/<user>/<repo>/main/release/uu-shen.apk",
  "notes": "更新说明"
}
```

在 App 的 个性化设置 → 更新 里填写这个 JSON 的 URL，之后打开 App 会自动检查新版本。
发布新版本时：把 `versionCode` +1，替换 APK，并更新 JSON 里的 url 和 notes。

> 说明：App 只在界面加载时自动检查更新；如果 App 一直挂在后台，需要重新打开 App，或在「个性化设置 → 更新」里点「立即检查更新」。v1.8 及更早版本不会收到在线更新提示，需要手动安装 v1.9 或更新版本。

## 目录结构

```
app/
  AndroidManifest.xml
  src/com/dsh/perf/          # MainActivity / KeepAliveService / ModeTileService 等
  assets/index.html          # 主界面 (WebView)
  assets/dsh_tune.sh         # 调频脚本
  assets/dsh_status.sh       # 状态采集/锁频循环
  assets/rish                # Shizuku rish 脚本
  assets/rish_shizuku.dex    # rish 加载器
  res/mipmap-*               # 应用图标
uu-shen-source.zip           # 源码包（上述 app/ 目录）
uu-shen.apk                  # 最新安装包
```

## 构建

需要 JDK、Android SDK（platform android-23 用于 aapt、android-35 用于 javac）、build-tools dx、apksigner、zipalign。

```
javac -encoding UTF-8 -source 8 -target 8 -classpath android.jar -d obj src/com/dsh/perf/*.java
dx --dex --min-sdk-version=21 --output=classes.dex obj/
aapt package -f -M AndroidManifest.xml -S res -A assets -I android-23/android.jar -F app-unsigned.apk
# 把 classes.dex 加入 apk
zipalign -f 4 app-unsigned.apk app-aligned.apk
apksigner sign --ks keystore --out uu-shen.apk app-aligned.apk
```

签名密钥请自行保管，发布新版本必须用同一个密钥才能覆盖安装。

## 免责声明

本项目仅供学习交流使用，请勿用于商业用途。修改设备频率、关闭温控有损坏硬件或影响系统的风险，使用者自行承担。
