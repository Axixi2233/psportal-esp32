# PS Portal ESP32 引导固件 (`psportal-esp32`)

适用于 **PlayStation Portal（已验证 6.0.0 / 7.3.0，建议 ≤ 7.3.0 / Android 13）** 的独立 ESP32（默认 **ESP32-S3**，同时支持 ESP32-WROOM-32 / ESP32-C3）引导与控制台自动部署固件。

本项目 Fork 自 [milh0usec/psportal-6.0.0-root](https://github.com/milh0usec/psportal-6.0.0-root)（源自 [Sy1ens/qLiteOut](https://codeberg.org/Sy1ens/qLiteOut)），保留上游完整提交历史，并针对国内网络环境与 **[PS Portal 控制台 (`psportal-console`)](https://github.com/Axixi2233/psportal-console)** 做了深度适配与开箱整合。

> **English Summary:** Standalone ESP32-S3 / ESP32 / ESP32-C3 boot firmware for PlayStation Portal (verified on 6.0.0 / 7.3.0, recommended ≤ 7.3.0 / Android 13). Built on `milh0usec/psportal-6.0.0-root` and `Sy1ens/qLiteOut`, adding bundled [psportal-console](https://github.com/Axixi2233/psportal-console) auto-install & loopback wireless ADB authorization, domestic Captive Portal probe support, signed-out PSN login route handling in `main/http_server.c`, and `--export` for one-click 4 MB merged firmware images. **7.3.2 has community TLS alert 46 reports on `dwc.dl.playstation.net`; 8.0.0 (Android 15) is not compatible.**

---

## 核心定制亮点（相对上游的新增能力）

1. **默认内置 Portal 控制台自动部署（支持 6.0.0 / 7.3.0 与 5.1.0 双链）**：
   - 默认内置开源的 [psportal-console](https://github.com/Axixi2233/psportal-console)（`payloads/portal-console.apk`，当前 `v1.3.1`，内置 Wi-Fi 网络管理器与 USB-C 有线 ADB 切换，包名 `cn.axi.psportal`，MIT 协议），不再强依赖外网下载第三方启动器；
   - **6.0.0 / 7.3.0 链（`--fw73 --apk`）** 通过 `rc.sh`、**5.1.0 链（`--apk`）** 通过自动修补内置 RootAdb DEX（原地等长更新并重算校验和），均能自动完成安装、拉起、授予持久化系统权限（`WRITE_SECURE_SETTINGS`、`WRITE_SETTINGS`、`GET_USAGE_STATS`），并通过 `logcat` 捕获控制台本机回环公钥（`portal@local`）写入 `/data/misc/adb/adb_keys`，开箱即用真实进程强杀、卸载与局域网扫码静默安装；
   - 烧录与导出时自动将 `0x300000`–`0x400000`（1 MiB）启动器分区尾部用 `0xFF` 补齐，避免残留旧大体积 APK 数据干扰 `apk_store.c` 反向扫描。
2. **兼容国内 Wi-Fi 联网校验节点（Captive Portal）**：
   - 在 `tools/make_certs.py`（`SANS`）和 `main/http_server.c`（`PROBE_HOSTS`）加入 `connect.rom.miui.com` 与 `connectivitycheck.platform.hicloud.com`；
   - 在 Portal 控制台开启「联网校验: 国内」免代理上网后，日后冷重启切回 ESP32 热点依然能顺利通过 `204` 联网探测。
3. **兼容未登录 PSN 的 ≤ 7.3.0 机器**：
   - 在 ESP32 固件端 `main/http_server.c` 同步支持 `ca.account.sony.com/api/authz/v3/oauth/authorize` 引导路由与内嵌静态资源（与上游 PR #2 的 Python 测试服一致）；
   - 即使机器未登录 PSN 且被官方提示“需升级至 8.0.0 才能登录”，也能直接从 PSN 登录页触发引导。
4. **一键导出 4 MB 单文件成品固件（`--export`）**：
   - 新增 `--export` 参数，自动按目标芯片引导地址（ESP32-S3 / C3 为 `0x0`，ESP32 为 `0x1000`）合并 `bootloader`、`partition-table`、`app` 和 `launcher APK` 为单个 4 MB 镜像，方便他人免 ESP-IDF 直接网页刷写。

---

## 系统兼容性与重要边界

| PS Portal 系统版本 | 兼容状态 | 说明 |
| --- | --- | --- |
| **5.1.0** | 支持（独立固件包） | 使用默认 `www/` 链（`--apk`，不加 `--fw73`），导出 `esp32s3-psportal-fw51-merged.bin`，同样自动部署 Portal 控制台与无线 ADB |
| **6.0.0 / 7.3.0（建议 ≤ 7.3.0，Android 13）** | **推荐支持** | 使用 `--fw73 --apk` 链；已实测自动引导、部署 Portal 控制台与开启无线 ADB |
| **7.3.2** | **待确认 / 已有失败反馈** | 社区已反馈在更新检测（`dwc.dl.playstation.net`）触发 TLS 46 证书拒绝，其余入口尚未证实可用，**建议停留在 ≤ 7.3.0** |
| **8.0.0（Android 15）** | **暂不支持** | 8.0.0 升级至 Android 15 后系统不再信任原有引导证书链，**切勿升级** |

> **休眠 vs 冷重启说明**
> - **日常短按电源键休眠 / 待机**：所有已装应用、Portal 控制台、`音量+ + 音量-` 全局快捷键与无线 ADB 持续有效，无需再次连接开发板或电脑。
> - **彻底关机 / 冷重启**：由于内存放行标记会重置，重启后需重新连一次 ESP32 热点触发引导；打开 Portal 控制台后会自动恢复无障碍热键、息屏时长与无线 ADB。
> - **国内 Wi-Fi 联网校验设置**：保存在系统 `Settings.Global` 中，冷重启后即便暂未重新引导也会持续生效。

---

## 成品下载与关联生态

包含**已编译好的 ESP32-S3 4 MB 单文件引导固件（内置 Portal 控制台）**，以及 PS Portal 适配版**遥光（PS 串流）**与**月光（PC 串流）**：

- **夸克网盘**：https://pan.quark.cn/s/98175eaa323b
- **百度网盘**：https://pan.baidu.com/s/1HD2SSlBt2tfgmnWGoEsKOA?pwd=axix （提取码：`axix`）
- **配套控制台源码**：[Axixi2233/psportal-console](https://github.com/Axixi2233/psportal-console)

---

## 硬件准备与成品刷写（无需编译环境）

- **推荐开发板**：ESP32-S3（4 MB Flash，DIO）+ 数据线（也支持 ESP32-WROOM-32 / ESP32-C3）

如果你已获取合并好的 4 MB 单文件固件：
- **PS Portal 6.0.0 / 7.3.0**：选择 **`esp32s3-psportal-merged.bin`**
- **PS Portal 5.1.0**：选择 **`esp32s3-psportal-fw51-merged.bin`**

1. **网页免工具刷写（推荐）**：用 Chrome / Edge 打开 [esptool-js](https://espressif.github.io/esptool-js/)，连接开发板串口，将对应版本的合并 `.bin` 写入偏移地址 **`0x0`** 即可。
2. **命令行刷写**：
   ```bash
   # 6.0.0 / 7.3.0 固件（5.1.0 请替换为 esp32s3-psportal-fw51-merged.bin）
   esptool --chip esp32s3 -p COM9 -b 460800 write_flash --flash_mode dio --flash_freq 80m --flash_size 4MB 0x0 esp32s3-psportal-merged.bin
   ```

*(如使用分包文件，经典 ESP32-WROOM-32 的 `bootloader.bin` 地址为 `0x1000`，ESP32-S3 / ESP32-C3 为 `0x0`；`partition-table.bin` 为 `0x8000`，`esp32_psportal.bin` 为 `0x10000`，`portal-console.apk` 为 `0x300000`。)*

---

## 自行编译、烧录与导出

适合需要**注入自己电脑的 `~/.android/adbkey.pub`**、**365 天证书续期**、**替换新版控制台 APK** 或 **适配 ESP32 / ESP32-C3** 的开发者。

### 环境要求
- [ESP-IDF v5.5+ / v6.1](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/)
- Python 3、OpenSSL（Windows 可直接使用 Git 自带 OpenSSL）
- 本机 ADB 公钥 `~/.android/adbkey.pub`（运行一次 `adb start-server` 自动生成，或通过 `--adbkey` 指定）

### 常用命令（在激活 ESP-IDF 的终端下执行）

```bash
# 1. 编译并直接烧录至 ESP32-S3（PS Portal 6.0.0 / 7.3.0 + 内置 Portal 控制台）
python tools/build_and_flash.py --target esp32s3 --fw73 --apk --port COM9

# 2. 仅编译并导出 4 MB 单文件合集固件（输出到 firmware-export/）
# 6.0.0 / 7.3.0 -> firmware-export/esp32s3-psportal-merged.bin
python tools/build_and_flash.py --target esp32s3 --fw73 --apk --no-flash --export
# 5.1.0 专用 -> firmware-export/esp32s3-psportal-fw51-merged.bin
python tools/build_and_flash.py --target esp32s3 --apk --no-flash --export

# 3. 为他人编译时指定对方电脑的 adbkey.pub
python tools/build_and_flash.py --target esp32s3 --fw73 --apk --adbkey path/to/adbkey.pub --no-flash --export

# 4. 替换为自定义启动器 APK（<= 1 MiB）
python tools/build_and_flash.py --target esp32s3 --fw73 --apk-path path/to/custom.apk --launcher-pkg com.example.pkg --launcher-activity com.example.MainActivity --port COM9

# 5. 编译其他芯片（如 ESP32-WROOM-32 或 ESP32-C3）
python tools/build_and_flash.py --target esp32 --fw73 --apk --port COM9
python tools/build_and_flash.py --target esp32c3 --fw73 --apk --port COM9
```

> 始终通过 `tools/build_and_flash.py` 构建，不要直接运行裸 `idf.py build`，以确保证书（`certs/`）与嵌入式网页资源（`main/generated/web_content.{c,h}`）按当前目标变体同步生成。

---

## 上手使用步骤（PS Portal 6.0.0 / 7.3.0）

1. 给烧录好固件的 ESP32-S3 通电，等待出现开放 Wi-Fi 热点 **`PSPortalJailbreak`**（`192.168.4.1`）。
2. 让 PS Portal 连接 **`PSPortalJailbreak`**（无需外网），任选以下入口触发引导页：
   - **法律信息入口（通用）**：进入 **设定 → 法律信息 → 其他文件 → 任意一个选项**；
   - **系统更新入口（已登录 PSN）**：进入 **设定 → 系统 → 系统软件更新 → 查看详细信息**；
   - **PSN 登录页入口（未登录 PSN）**：在 **PSN 登录页** 直接触发。
3. 页面加载完成后点击触发按钮，等待约 30–40 秒，引导脚本会自动安装并打开 **Portal 控制台**，同时启动无线 ADB（TCP `5555`）。
4. 切回家庭 Wi-Fi，打开 **Portal 控制台**：
   - 确认顶部绿标显示 `无线ADB <IP>:<端口> • 已就绪`；
   - 从屏幕右上角向左滑出快捷侧边栏（或点击右上角图标），将 **`联网校验`** 切换为 **`国内`**（重连 Wi-Fi 生效，重启持久保留），并按习惯设置 **`息屏时长`**（如 `5分钟`）；
   - 点击主界面「全部应用」右侧 **`+ 安装应用`**，手机浏览器扫码即可无线静默安装遥光、月光等任意 APK；
   - 如需电脑无线调试，执行 `adb connect <PORTAL_IP>:5555` 即可。

*(如冷启动偶发未触发成功，重启 PS Portal 后重试即可；日常使用请以短按电源键休眠代替彻底关机。)*

---

## 补充说明：日版 5GHz Wi-Fi 信道限制

- 日版 PS Portal（区域标识 `JPN`）硬件本身支持国内 5GHz 高频段，但系统 Wi-Fi 国家码策略默认锁定 `JP`（偏重 36–48 与 DFS 信道），常搜不到国内路由器默认的 149–165 信道。
- 日常无风险方案是通过副路由单独开设 44 / 48 信道 5GHz 专网；若进行底层区域码（`/mnt/vendor/persist/.sn.bin`）研究性调整，**操作前务必完整备份原机 `.sn.bin`**，并在官方系统升级前先恢复原区域标识。

---

## 可选菜单配置（`idf.py menuconfig`）

进入 `PS Portal Jailbreak device` 菜单可调整热点参数：

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `PSPP_AP_SSID` | `PSPortalJailbreak` | SoftAP 热点名称 |
| `PSPP_AP_PASSWORD` | *（留空 = 开放热点）* | 填写 8–63 位字符可启用 WPA2-PSK |
| `PSPP_AP_CHANNEL` | `1` | 2.4 GHz 信道 |
| `PSPP_MAX_CLIENTS` | `4` | 最大同时连接设备数 |
| `PSPP_TX_POWER_QDBM` | `60`（15.0 dBm） | 发射功率（ESP32-C3 SuperMini 建议调至 `34` / 8.5 dBm） |

---

## 仓库目录结构

- `main/` — ESP32 固件源码：SoftAP（`wifi_ap.c`）、DNS（`dns_server.c`）、SNTP（`ntp_server.c`）、HTTP/HTTPS 引导与登录路由（`http_server.c`）、Flash APK 分区读取（`apk_store.c`）。
- `tools/` — 本地证书签发（`make_certs.py`）、资源打包（`make_web_content.py`）、一体化构建/烧录/导出脚本（`build_and_flash.py`）。
- `payloads/` — 更新清单 JWT 与默认内置的 `portal-console.apk`（MIT 开源）。
- `www/` — 5.1.0 静态网页与载荷资源。
- `7_3_0_WIP/` — 6.0.0 / 7.3.0 引导链源码与实测验证记录（见 [`7_3_0_WIP/VALIDATION_6_0_0.md`](7_3_0_WIP/VALIDATION_6_0_0.md)）。

---

## 风险提示与致谢（Credits）

- 本项目仅供个人设备学习研究与技术交流使用，与 Sony Interactive Entertainment 无任何关联，使用风险由使用者自行承担。
- 完整保留上游仓库提交记录，诚挚致谢原作者与社区贡献者：
  - **[milh0usec/psportal-6.0.0-root](https://github.com/milh0usec/psportal-6.0.0-root)** — 本仓库的直接上游（6.0.0/7.3.0 链验证、SELinux / `rc.sh` 加固与 PR #2 登录页路由）。
  - **[Sy1ens/qLiteOut](https://codeberg.org/Sy1ens/qLiteOut)** — 原始独立 ESP32 固件架构、5.1.0 链与 `7_3_0_WIP/` 基础。
  - **Redmoneydash** — PS Portal 7.3.0 临时引导 PoC 原作者。
