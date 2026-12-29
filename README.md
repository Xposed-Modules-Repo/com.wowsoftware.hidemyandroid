# HideMyAndroid

![HideMyAndroid Thumbnail](images/thumbnail.png)

[![Download](https://img.shields.io/badge/Download-2D333B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Xposed-Modules-Repo/com.wowsoftware.hidemyandroid/releases/latest) [![Latest Release](https://img.shields.io/badge/Latest%20Release-2F81F7?style=for-the-badge)](https://github.com/Xposed-Modules-Repo/com.wowsoftware.hidemyandroid/releases/latest)

<a id="english"></a>
## English

[English](#english) | [简体中文](#zh-cn) | [Русская версия](#ru) | [Bahasa Indonesia](#id) | [Hinglish](#hi-latn) | [Français](#fr)

### Support/Discussion

Support: https://t.me/hidemyandroid

HideMyAndroid is a privacy-focused Android module built to reduce app tracking and device fingerprinting through profile-based masking/spoofing.

Official Website: https://www.hidemyandroid.com  
Web App / Dashboard: https://app.hidemyandroid.com  
How to install: https://www.hidemyandroid.com/en/how-to-install/

### Requirements

- Android 9.0+ (Pie or newer)
- Rooted Android device
- Properly working Xposed/LSPosed environment
- NeoZygisk and Vector are required, Proteus is optional (some features need it).
- If you are not familiar with Xposed modules, this project may not be suitable for your setup.

### How It Works

When a target app requests identifiers or environment signals, HideMyAndroid intercepts the request and returns configured spoofed values based on your selected profile.

### Feature List

- Spoof Device Identifiers (Android ID, GAID, GSF ID, Widevine DRM ID, App Set ID, IMEI, Serial, ...)
- Native-Level Protection: spoofed values apply to Java APIs and to native (C/C++) code paths, so apps that read system properties, files or sensors natively see the same values
- Spoof SIM Card Info
- Spoof Mobile Number
- Hide Root
- Hide LSPosed
- Hide VPN Connection
- Hide Active Proxy Connection from Apps
- Browser Fingerprint
- Hide Airplane Mode
- Hide Wi-Fi Information (NAME/MAC)
- Spoof Nearby Wi-Fi Networks
- Spoof Nearby Bluetooth Devices
- Block LAN Scan
- Hide Developer Mode
- Headless Mode (control via ADB)
- Spoof Play Store Installation
- Spoof Timezone Based on IP
- Spoof Region Based on IP
- Spoof GPS Location Based on IP
- Spoof App Identity
- Isolated Account Environment
- Virtual Gmail Accounts Per Profile
- Realistic Sensor Data: accelerometer, gyroscope, compass and motion fusion sensors all come from one simulated motion model, while the compass, barometer and light sensor follow the profile's location, altitude and local time, so cross-checks between sensors stay consistent.
  - Magnetometer: simulate a compass field matching the profile location and device orientation.
  - Motion fusion sensors: keep gravity, linear acceleration, rotation vector and orientation consistent with the simulated motion.
  - Barometer: report air pressure that matches the spoofed location's altitude, with slow weather drift.
  - Sensor list: make the sensor list and each sensor's name, vendor, range and resolution match the simulated device.
- Spoof Device Uptime
- Device Simulation
- Hide My Emulator (add-on): running HideMyAndroid on an Android emulator? Target apps see a real phone instead
- Hide My Contacts (add-on): Keep your real contacts, call log, calendar and SMS away from the apps in a profile. Each profile shows them either nothing at all, or its own realistic set: names and phone numbers from the profile's country, a call history that grows day by day, and everyday calendar events. Your real data stays on the phone untouched, and nothing the apps write reaches it. Available as an add-on; works with a Free account.
- Separate storage: Give each profile its own storage. Apps in the profile keep their photos, downloads and other files there, and no longer see files from your other profiles or your real files. Your real files stay untouched. Premium; needs Android 11 or newer and the Proteus module.
- Import and export files: Copy photos, videos and documents into a profile's own storage, or out of it. Works with Separate storage. Premium; needs Android 11 or newer and the Proteus module.
- Separate clipboard: Apps in a profile copy and paste only among themselves. What you copy in other apps stays out of the profile. Premium.
- Remove photo metadata: Apps in a profile get the JPEG photos you pick or import without camera, location and capture time. Other file types and your originals are not changed. Premium.
- Profile-Based System
- Backup & Restore app's data
- Auto backup & restore: Turn it on for a profile and its apps are backed up when you switch away from it and restored when you switch back, so each profile keeps its own data for most apps.
- Cloud Profiles (Premium add-on): move profiles between phones. Back up any or all profiles with their app data, encrypted on your phone with your own password before upload, then restore them on your other phones
- Per-Profile Proxy (HTTP / SOCKS): each profile can use its own independent proxy configuration
- Saved proxies: Save a proxy once and reuse it in any profile. Editing a saved proxy updates every profile that uses it.
- Domain rules: Choose which domains go through your proxy and which connect directly. Rule sets can be shared between profiles, and a connection log shows each connection. Premium.
- Hide Suspicious Keyboards
- Virtual Default Keyboard Value
- Many More Features

To hide apps from other apps, use HMA-OSS alongside HideMyAndroid.

### Free vs Premium

| Features                                          | Freemium | Premium (Subscription) |
| ------------------------------------------------- | :------: | :--------------------: |
| Maximum profiles                                  |    5     |       Unlimited        |
| Maximum profile creation per day                  |  20/day  |       Unlimited        |
| Hide device identifiers                           | Partial  |          Full          |
| Native-level (C/C++) protection                   | Partial  |           ✅           |
| Backup & restore app data                         |    ✅    |           ✅           |
| Auto backup & restore per profile                 |    ✅    |           ✅           |
| Proxy per profile (HTTP / SOCKS)                  |    ✅    |           ✅           |
| Saved proxies (reuse a proxy across profiles)     |    ✅    |           ✅           |
| Hide active VPN from apps                         |    ✅    |           ✅           |
| Spoof Wi-Fi SSID/BSSID                            |    ✅    |           ✅           |
| Hide Developer Options state                      |    ✅    |           ✅           |
| Spoof installer as Google Play                    |    ✅    |           ✅           |
| Hide suspicious keyboards from enabled keyboard lists |    ✅    |           ✅           |
| Virtual default keyboard value spoofing           |    ✅    |           ✅           |
| Device Simulation                                 |    ✅    |           ✅           |
| Hide My Emulator (for emulators)                  |  Add-on  |         Add-on         |
| Hide My Contacts (contacts, call log, calendar, SMS) |  Add-on  |         Add-on         |
| Hide active proxy connection from apps            |          |           ✅           |
| Domain rules (proxy or direct per domain)         |          |           ✅           |
| Hide Root                                         |          |           ✅           |
| Hide LSPosed                                      |          |           ✅           |
| Browser Fingerprint                               |          |           ✅           |
| Spoof SIM card info                               |          |           ✅           |
| Spoof mobile number                               |          |           ✅           |
| Hide airplane mode state from apps               |          |           ✅           |
| Spoof nearby Wi-Fi networks                       |          |           ✅           |
| Spoof nearby Bluetooth devices                    |          |           ✅           |
| Block private LAN scan behavior                   |          |           ✅           |
| Spoof timezone by geo                             |          |           ✅           |
| Spoof locale/region by geo                        |          |           ✅           |
| Spoof GPS by geo                                  |          |           ✅           |
| Spoof app identity                                |          |           ✅           |
| Virtual Gmail accounts per profile                |          |           ✅           |
| Virtual account isolation per profile             |          |           ✅           |
| Separate storage per profile (Android 11+)        |          |           ✅           |
| Import and export files (Android 11+)             |          |           ✅           |
| Separate clipboard per profile                    |          |           ✅           |
| Remove photo metadata (JPEG)                      |          |           ✅           |
| Simulate accelerometer sensor data                |          |           ✅           |
| Simulate gyroscope sensor data                    |          |           ✅           |
| Simulate light sensor data                        |          |           ✅           |
| Simulate magnetometer (compass) data              |          |           ✅           |
| Simulate motion fusion sensors (gravity, rotation vector, orientation) |          |           ✅           |
| Simulate barometer (air pressure) data            |          |           ✅           |
| Match sensor list to the simulated device         |          |           ✅           |
| Spoof device uptime                               |          |           ✅           |
| Headless Mode (control via ADB)                   |          |           ✅           |
| Backup & restore all profiles and app data (ZIP)  |          |           ✅           |
| Cloud Profiles (move profiles between phones)     |          |         Add-on         |

Location, locale, and timezone hooks apply when a proxy provides geo info — or from a custom location you set yourself, with no proxy required.

Plans & pricing: https://www.hidemyandroid.com/en/#pricing

### Important Notice

System-level modification always carries risk.  
Please back up your ROM and important data before use.

### Disclaimer

Use at your own risk.  
By installing or using HideMyAndroid, you are solely responsible for how you use it.  
The developers are not responsible for misuse, violations of laws/platform policies, account penalties, data loss, instability, or bootloops.

### Ongoing Updates

HideMyAndroid is actively maintained with continuous feature and stability updates.

### Feature Requests

Feature requests are welcome.  
If you need a specific capability, share your use case and we will prioritize based on community demand.

---

<a id="zh-cn"></a>
## 简体中文

[English](#english) | [简体中文](#zh-cn) | [Русская версия](#ru) | [Bahasa Indonesia](#id) | [Hinglish](#hi-latn) | [Français](#fr)

### 支持与讨论

Support: https://t.me/hidemyandroid

HideMyAndroid 是一款以隐私保护为核心的 Android 模块。它通过基于配置文件的隐藏与伪装机制，降低应用跟踪和设备指纹识别风险。

官方网站: https://www.hidemyandroid.com  
Web 应用 / 控制台: https://app.hidemyandroid.com  
安装教程: https://www.hidemyandroid.com/zh/how-to-install/

### 使用要求

- Android 9.0+（Pie 或更高版本）
- 已 Root 的 Android 设备
- 可正常运行的 Xposed/LSPosed 环境
- NeoZygisk 和 Vector 必须安装，Proteus 为可选项（部分功能需要它）。
- 如果你不熟悉 Xposed 模块，本项目可能不适合你的设备环境。

### 工作机制

当目标应用请求设备标识符或环境信号时，HideMyAndroid 会拦截请求，并根据你选择的配置文件返回已设置的伪装值。

### 功能一览

- 伪装设备标识符（Android ID、GAID、GSF ID、Widevine DRM ID、App Set ID、IMEI、Serial 等）
- 原生层保护：伪装的值同时作用于 Java API 和原生（C/C++）代码路径，因此以原生方式读取系统属性、文件或传感器的应用也会看到相同的值
- 伪装 SIM 卡信息
- 伪装手机号
- 隐藏 Root
- 隐藏 LSPosed
- 隐藏 VPN 连接状态
- 对应用隐藏当前代理连接状态
- 浏览器指纹
- 隐藏飞行模式状态
- 隐藏 Wi-Fi 信息（名称/MAC）
- 伪造附近 Wi-Fi 网络
- 伪造附近蓝牙设备
- 阻止局域网扫描
- 隐藏开发者模式状态
- Headless 模式（通过 ADB 控制）
- 伪装为通过 Play 商店安装
- 基于 IP 伪装时区
- 基于 IP 伪装地区
- 基于 IP 伪装 GPS 位置
- 伪装应用身份
- 账号隔离环境
- 每个配置文件使用虚拟 Gmail 账号
- 拟真的传感器数据：加速度计、陀螺仪、磁力计和运动融合传感器均来自同一个模拟运动模型，而磁力计、气压计和光线传感器会跟随配置文件的位置、海拔和当地时间，使各传感器之间的交叉校验保持一致。
  - 磁力计：模拟与配置文件位置和设备朝向一致的指南针磁场。
  - 运动融合传感器：使重力、线性加速度、旋转矢量和方向与模拟运动保持一致。
  - 气压计：报告与模拟位置海拔一致的气压，并带有缓慢的天气漂移。
  - 传感器列表：让传感器列表及每个传感器的名称、厂商、量程和分辨率与模拟设备一致。
- 伪装设备运行时间
- 设备模拟
- Hide My Emulator（附加组件）：在 Android 模拟器上运行 HideMyAndroid？让目标应用看到真机而不是模拟器
- Hide My Contacts（附加组件）：让配置文件中的应用接触不到您真实的联系人、通话记录、日历和短信。每个配置文件向这些应用显示的要么是一片空白，要么是它自己的一套逼真数据：来自配置文件所在国家的姓名和电话号码、逐日增长的通话记录，以及日常的日历事件。您的真实数据原封不动地保留在手机上，应用写入的任何内容都不会进入其中。以附加组件形式提供；免费账号即可使用。
- 独立存储：为每个配置文件提供独立的存储空间。配置文件中的应用会把照片、下载内容和其他文件保存在其中，不再看到其他配置文件的文件或您的真实文件。您的真实文件不受影响。Premium 功能；需要 Android 11 及以上版本和 Proteus 模块。
- 导入和导出文件：可将照片、视频和文档复制到配置文件自己的存储空间，也可以从中复制出来。需配合独立存储使用。Premium 功能；需要 Android 11 及以上版本和 Proteus 模块。
- 独立剪贴板：配置文件中的应用只能在彼此之间复制和粘贴。您在其他应用中复制的内容不会进入配置文件。Premium 功能。
- 移除照片元数据：您选取或导入的 JPEG 照片交给配置文件中的应用时，不含相机信息、位置和拍摄时间。其他类型的文件和您的原始照片不会改变。Premium 功能。
- 基于配置文件的系统
- 备份与恢复应用数据
- 自动备份与恢复：为配置文件开启后，切换离开时会备份其应用，切换回来时恢复，让每个配置文件为大多数应用保留各自的数据。
- Cloud Profiles（Premium 附加组件）：在手机之间迁移配置文件。将部分或全部配置文件（包括已保存的应用数据）备份到云端，上传前会在您的手机上用您自己设置的密码加密，之后可在您的其他手机上恢复
- 按配置文件设置代理（HTTP / SOCKS）：每个配置文件可使用独立代理配置
- 已保存的代理：保存一次代理，即可在任意配置文件中重复使用。编辑已保存的代理后，所有使用它的配置文件都会同步更新。
- 域名规则：选择哪些域名经过您的代理、哪些直连。规则集可在多个配置文件之间共用，连接日志会显示每个连接。Premium 功能。
- 隐藏可疑键盘
- 虚拟默认键盘值
- 更多功能持续更新

要对其他应用隐藏应用，请将 HMA-OSS 与 HideMyAndroid 搭配使用。

### 免费版 vs 高级版

| 功能                                               | 免费版 | 高级版（订阅） |
| -------------------------------------------------- | :----: | :------------: |
| 最大配置文件数量                                   |  5 个  |      无限      |
| 每日最大创建配置数                                 | 20 个/天 |      无限      |
| 隐藏设备标识符                                     |  部分  |      完全      |
| 原生层（C/C++）保护                                |  部分  |       ✅       |
| 备份与恢复应用数据                                 |   ✅   |       ✅       |
| 每个配置文件的自动备份与恢复                            |   ✅   |       ✅       |
| 每个配置文件独立代理（HTTP / SOCKS）               |   ✅   |       ✅       |
| 已保存的代理（可在多个配置文件间复用）                    |   ✅   |       ✅       |
| 对应用隐藏当前 VPN 状态                            |   ✅   |       ✅       |
| 伪装 Wi-Fi SSID/BSSID                              |   ✅   |       ✅       |
| 隐藏开发者选项状态                                 |   ✅   |       ✅       |
| 伪装安装来源为 Google Play                         |   ✅   |       ✅       |
| 在已启用键盘列表中隐藏可疑键盘                     |   ✅   |       ✅       |
| 虚拟默认键盘值伪装                                 |   ✅   |       ✅       |
| 设备模拟                                           |   ✅   |       ✅       |
| Hide My Emulator（适用于模拟器）                   | 附加组件 |    附加组件    |
| Hide My Contacts（联系人、通话记录、日历、短信）      | 附加组件 |    附加组件    |
| 对应用隐藏当前代理连接状态                         |        |       ✅       |
| 域名规则（按域名选择代理或直连）                      |        |       ✅       |
| 隐藏 Root                                          |        |       ✅       |
| 隐藏 LSPosed                                       |        |       ✅       |
| 浏览器指纹                                         |        |       ✅       |
| 伪装 SIM 卡信息                                    |        |       ✅       |
| 伪装手机号                                         |        |       ✅       |
| 对应用隐藏飞行模式状态                            |        |       ✅       |
| 伪造附近 Wi-Fi 网络                                |        |       ✅       |
| 伪造附近蓝牙设备                                   |        |       ✅       |
| 阻止私有局域网扫描行为                             |        |       ✅       |
| 按地理位置伪装时区                                 |        |       ✅       |
| 按地理位置伪装语言区域/地区                        |        |       ✅       |
| 按地理位置伪装 GPS                                 |        |       ✅       |
| 伪装应用身份                                       |        |       ✅       |
| 每个配置文件使用虚拟 Gmail 账号                    |        |       ✅       |
| 每个配置文件的虚拟账号隔离                         |        |       ✅       |
| 每个配置文件的独立存储（Android 11+）              |        |       ✅       |
| 导入和导出文件（Android 11+）                      |        |       ✅       |
| 每个配置文件的独立剪贴板                           |        |       ✅       |
| 移除照片元数据（JPEG）                             |        |       ✅       |
| 模拟加速度传感器数据                               |        |       ✅       |
| 模拟陀螺仪传感器数据                               |        |       ✅       |
| 模拟光线传感器数据                                |        |       ✅       |
| 模拟磁力计（指南针）数据                           |        |       ✅       |
| 模拟运动融合传感器（重力、旋转矢量、方向）         |        |       ✅       |
| 模拟气压计（气压）数据                             |        |       ✅       |
| 传感器列表与模拟设备匹配                           |        |       ✅       |
| 伪装设备运行时间                                   |        |       ✅       |
| Headless 模式（通过 ADB 控制）                  |        |       ✅       |
| 备份与恢复全部配置文件及应用数据（ZIP）            |        |       ✅       |
| Cloud Profiles（在手机之间迁移配置文件）           |        |    附加组件    |

位置、语言和时区 Hook 在代理提供地理位置信息时生效 — 也可使用您自行设置的自定义位置，无需代理。

套餐与价格: https://www.hidemyandroid.com/zh/#pricing

### 重要提示

系统级修改始终存在风险。  
使用前请先备份 ROM 和重要数据。

### 免责声明

请自行承担使用风险。  
安装或使用 HideMyAndroid，即表示你需对其使用方式承担全部责任。  
对于误用、违反法律/平台政策、账号处罚、数据丢失、系统不稳定或开机循环（bootloop），开发者不承担责任。

### 持续更新

HideMyAndroid 正在持续维护，并不断进行功能与稳定性更新。

### 功能建议

欢迎提交功能建议。  
如果你需要特定能力，请分享你的使用场景，我们会根据社区需求优先级进行评估。

---

<a id="ru"></a>
## Русская версия

[English](#english) | [简体中文](#zh-cn) | [Русская версия](#ru) | [Bahasa Indonesia](#id) | [Hinglish](#hi-latn) | [Français](#fr)

### Поддержка / Обсуждение

Support: https://t.me/hidemyandroid

HideMyAndroid — это модуль Android, ориентированный на конфиденциальность, созданный для снижения отслеживания приложений и идентификации устройства по отпечатку через маскировку/подмену на основе профилей.

Официальный сайт: https://www.hidemyandroid.com  
Веб-приложение / Панель управления: https://app.hidemyandroid.com  
Инструкция по установке: https://www.hidemyandroid.com/ru/how-to-install/

### Требования

- Android 9.0+ (Pie или новее)
- Android-устройство с root-доступом
- Корректно работающая среда Xposed/LSPosed
- NeoZygisk и Vector обязательны, Proteus необязателен (для некоторых функций он нужен).
- Если вы не знакомы с модулями Xposed, этот проект может не подойти для вашей конфигурации.

### Как это работает

Когда целевое приложение запрашивает идентификаторы или сигналы окружения, HideMyAndroid перехватывает запрос и возвращает заранее настроенные подменённые значения в зависимости от выбранного профиля.

### Список функций

- Подмена идентификаторов устройства (Android ID, GAID, GSF ID, Widevine DRM ID, App Set ID, IMEI, серийный номер и др.)
- Защита на нативном уровне: подменённые значения применяются и к Java API, и к нативному (C/C++) коду, поэтому приложения, которые читают системные свойства, файлы или датчики нативно, видят те же значения
- Подмена данных SIM-карты
- Подмена номера телефона
- Скрытие Root
- Скрытие LSPosed
- Скрытие VPN-соединения
- Скрытие активного прокси-соединения от приложений
- Отпечаток браузера
- Скрытие режима полёта
- Скрытие информации о Wi-Fi (имя/MAC)
- Подмена ближайших сетей Wi-Fi
- Подмена ближайших Bluetooth-устройств
- Блокировка сканирования локальной сети
- Скрытие режима разработчика
- Headless-режим (управление через ADB)
- Подмена факта установки через Play Маркет
- Подмена часового пояса по IP
- Подмена региона по IP
- Подмена GPS-координат по IP
- Подмена идентичности приложения
- Изолированная среда для аккаунтов
- Виртуальные аккаунты Gmail для каждого профиля
- Реалистичные данные сенсоров: акселерометр, гироскоп, магнитометр и датчики слияния движения используют одну имитируемую модель движения, а магнитометр, барометр и датчик освещённости следуют местоположению, высоте и местному времени профиля, поэтому перекрёстные проверки между датчиками остаются согласованными.
  - Магнитометр: имитирует магнитное поле компаса по местоположению профиля и ориентации устройства.
  - Датчики слияния движения: согласует гравитацию, линейное ускорение, вектор вращения и ориентацию с имитируемым движением.
  - Барометр: сообщает атмосферное давление, соответствующее высоте подменённого местоположения, с медленным погодным дрейфом.
  - Список датчиков: список датчиков и имя, производитель, диапазон и разрешение каждого датчика соответствуют имитируемому устройству.
- Подмена времени работы устройства
- Симуляция устройства
- Hide My Emulator (дополнение): запускаете HideMyAndroid на Android-эмуляторе? Целевые приложения видят настоящий телефон вместо эмулятора
- Hide My Contacts (дополнение): Держите настоящие контакты, журнал звонков, календарь и SMS подальше от приложений в профиле. Каждый профиль показывает им либо ничего, либо собственный реалистичный набор: имена и номера телефонов из страны профиля, историю звонков, которая пополняется день за днём, и обычные события календаря. Ваши настоящие данные остаются на телефоне нетронутыми, и ничто из того, что записывают приложения, в них не попадает. Доступно как дополнение; работает с бесплатным аккаунтом.
- Отдельное хранилище: Дайте каждому профилю собственное хранилище. Приложения профиля хранят в нём фото, загрузки и другие файлы и больше не видят файлы других профилей и ваши настоящие файлы. Ваши настоящие файлы остаются нетронутыми. Доступно в Premium; требуется Android 11 или новее и модуль Proteus.
- Импорт и экспорт файлов: Копируйте фото, видео и документы в собственное хранилище профиля и из него. Работает с функцией «Отдельное хранилище». Доступно в Premium; требуется Android 11 или новее и модуль Proteus.
- Отдельный буфер обмена: Приложения в профиле копируют и вставляют данные только между собой. То, что вы копируете в других приложениях, не попадает в профиль. Доступно в Premium.
- Удалять метаданные фото: Приложения в профиле получают выбранные или импортированные вами фото JPEG без данных о камере, местоположении и времени съёмки. Файлы других типов и ваши оригиналы не меняются. Доступно в Premium.
- Система на основе профилей
- Резервное копирование и восстановление данных приложений
- Автоматическое резервное копирование и восстановление: Включите его для профиля: приложения профиля сохраняются в резервную копию, когда вы уходите из него, и восстанавливаются, когда вы возвращаетесь. Так у каждого профиля остаются свои данные для большинства приложений.
- Cloud Profiles (Premium-дополнение): переносите профили между телефонами. Сохраняйте в облако любые или все профили вместе с сохранёнными данными приложений: они шифруются на вашем телефоне вашим собственным паролем ещё до загрузки. Затем восстанавливайте их на других своих телефонах
- Прокси для каждого профиля (HTTP / SOCKS): каждый профиль может использовать собственную независимую конфигурацию прокси
- Сохранённые прокси: Сохраните прокси один раз и используйте его в любом профиле. Если изменить сохранённый прокси, обновятся все профили, которые его используют.
- Правила доменов: Выберите, какие домены идут через ваш прокси, а какие подключаются напрямую. Наборы правил можно использовать в нескольких профилях, а журнал соединений показывает каждое соединение. Доступно в Premium.
- Скрытие подозрительных клавиатур
- Виртуальное значение клавиатуры по умолчанию
- И многие другие функции

Чтобы скрыть приложения от других приложений, используйте HMA-OSS вместе с HideMyAndroid.

### Бесплатно vs Премиум

| Функции                                                           | Бесплатно | Премиум (Подписка) |
| ----------------------------------------------------------------- | :-------: | :----------------: |
| Максимальное количество профилей                                  |     5     |  Без ограничений   |
| Максимальное количество создаваемых профилей в день               |  20/день  |  Без ограничений   |
| Скрытие идентификаторов устройства                                | Ограниченно |       Полное       |
| Защита на нативном уровне (C/C++)                                 | Ограниченно |         ✅         |
| Резервное копирование и восстановление данных приложений          |    ✅     |         ✅         |
| Автоматическое резервное копирование и восстановление для каждого профиля |    ✅     |         ✅         |
| Прокси для каждого профиля (HTTP / SOCKS)                         |    ✅     |         ✅         |
| Сохранённые прокси (один прокси для нескольких профилей)          |    ✅     |         ✅         |
| Скрытие активного VPN от приложений                               |    ✅     |         ✅         |
| Подмена Wi-Fi SSID/BSSID                                          |    ✅     |         ✅         |
| Скрытие состояния «Параметры разработчика»                        |    ✅     |         ✅         |
| Подмена установщика на Google Play                                |    ✅     |         ✅         |
| Скрытие подозрительных клавиатур из списка активных               |    ✅     |         ✅         |
| Подмена виртуального значения клавиатуры по умолчанию             |    ✅     |         ✅         |
| Симуляция устройства                                              |    ✅     |         ✅         |
| Hide My Emulator (для эмуляторов)                                 | Дополнение |     Дополнение     |
| Hide My Contacts (контакты, журнал звонков, календарь, SMS)       | Дополнение |     Дополнение     |
| Скрытие активного прокси-соединения от приложений                 |           |         ✅         |
| Правила доменов (прокси или напрямую для каждого домена)          |           |         ✅         |
| Скрытие Root                                                      |           |         ✅         |
| Скрытие LSPosed                                                   |           |         ✅         |
| Отпечаток браузера                                                |           |         ✅         |
| Подмена данных SIM-карты                                          |           |         ✅         |
| Подмена номера телефона                                           |           |         ✅         |
| Скрытие режима полёта от приложений                               |           |         ✅         |
| Подмена ближайших сетей Wi-Fi                                     |           |         ✅         |
| Подмена ближайших Bluetooth-устройств                             |           |         ✅         |
| Блокировка сканирования локальной сети                            |           |         ✅         |
| Подмена часового пояса по геолокации                              |           |         ✅         |
| Подмена локали/региона по геолокации                              |           |         ✅         |
| Подмена GPS по геолокации                                         |           |         ✅         |
| Подмена идентичности приложения                                   |           |         ✅         |
| Виртуальные аккаунты Gmail для каждого профиля                    |           |         ✅         |
| Изоляция виртуальных аккаунтов для каждого профиля                |           |         ✅         |
| Отдельное хранилище для каждого профиля (Android 11+)             |           |         ✅         |
| Импорт и экспорт файлов (Android 11+)                             |           |         ✅         |
| Отдельный буфер обмена для каждого профиля                        |           |         ✅         |
| Удалять метаданные фото (JPEG)                                    |           |         ✅         |
| Симуляция данных акселерометра                                    |           |         ✅         |
| Симуляция данных гироскопа                                        |           |         ✅         |
| Симуляция данных датчика освещённости                             |           |         ✅         |
| Симуляция данных магнитометра (компас)                            |           |         ✅         |
| Симуляция датчиков слияния движения (гравитация, вектор вращения, ориентация) |           |         ✅         |
| Симуляция данных барометра (атмосферное давление)                 |           |         ✅         |
| Список датчиков как у симулируемого устройства                    |           |         ✅         |
| Подмена времени работы устройства                                 |           |         ✅         |
| Headless-режим (управление через ADB)                             |           |         ✅         |
| Бэкап и восстановление всех профилей и данных приложений (ZIP)    |           |         ✅         |
| Cloud Profiles (перенос профилей между телефонами)                |           |     Дополнение     |

Хуки местоположения, региона и часового пояса применяются при наличии геоинформации у прокси — либо с произвольным местоположением, которое вы задаёте сами, без прокси.

Тарифы и цены: https://www.hidemyandroid.com/ru/#pricing

### Важное уведомление

Любое изменение на системном уровне всегда сопряжено с риском.  
Перед использованием обязательно создайте резервную копию ROM и важных данных.

### Отказ от ответственности

Используйте на свой страх и риск.  
Устанавливая или используя HideMyAndroid, вы несёте полную ответственность за способ его применения.  
Разработчики не несут ответственности за неправомерное использование, нарушение законов / правил платформ, блокировку аккаунтов, потерю данных, нестабильность или bootloop.

### Постоянные обновления

HideMyAndroid активно поддерживается с непрерывными обновлениями функций и стабильности.

### Запросы функций

Запросы новых функций приветствуются.  
Если вам нужна определённая возможность, опишите ваш сценарий использования, и мы расставим приоритеты на основе спроса сообщества.

---

<a id="id"></a>
## Bahasa Indonesia

[English](#english) | [简体中文](#zh-cn) | [Русская версия](#ru) | [Bahasa Indonesia](#id) | [Hinglish](#hi-latn) | [Français](#fr)

### Dukungan / Diskusi

Support: https://t.me/hidemyandroid

HideMyAndroid adalah modul Android yang berfokus pada privasi, dibuat untuk mengurangi pelacakan aplikasi dan sidik jari perangkat (device fingerprinting) melalui penyamaran/pemalsuan berbasis profil.

Situs Resmi: https://www.hidemyandroid.com  
Aplikasi Web / Dasbor: https://app.hidemyandroid.com  
Cara instalasi: https://www.hidemyandroid.com/id/how-to-install/

### Persyaratan

- Android 9.0+ (Pie atau lebih baru)
- Perangkat Android yang sudah di-root
- Lingkungan Xposed/LSPosed yang berfungsi dengan baik
- NeoZygisk dan Vector wajib, Proteus opsional (beberapa fitur memerlukannya).
- Jika Anda tidak terbiasa dengan modul Xposed, proyek ini mungkin tidak cocok untuk konfigurasi Anda.

### Cara Kerja

Ketika aplikasi target meminta identifier atau sinyal lingkungan, HideMyAndroid akan mencegat permintaan tersebut dan mengembalikan nilai palsu yang telah dikonfigurasi sesuai dengan profil yang Anda pilih.

### Daftar Fitur

- Memalsukan Identifier Perangkat (Android ID, GAID, GSF ID, Widevine DRM ID, App Set ID, IMEI, Serial, ...)
- Perlindungan Tingkat Native: nilai palsu diterapkan pada API Java dan jalur kode native (C/C++), sehingga aplikasi yang membaca properti sistem, file, atau sensor secara native melihat nilai yang sama
- Memalsukan Info Kartu SIM
- Memalsukan Nomor Ponsel
- Sembunyikan Root
- Sembunyikan LSPosed
- Sembunyikan Koneksi VPN
- Sembunyikan Koneksi Proxy Aktif dari Aplikasi
- Sidik Jari Browser
- Sembunyikan Mode Pesawat
- Sembunyikan Informasi Wi-Fi (NAMA/MAC)
- Memalsukan Jaringan Wi-Fi di Sekitar
- Memalsukan Perangkat Bluetooth di Sekitar
- Blokir Pemindaian LAN
- Sembunyikan Mode Pengembang
- Mode Headless (kontrol via ADB)
- Memalsukan Instalasi dari Play Store
- Memalsukan Zona Waktu Berdasarkan IP
- Memalsukan Wilayah Berdasarkan IP
- Memalsukan Lokasi GPS Berdasarkan IP
- Memalsukan Identitas Aplikasi
- Lingkungan Akun Terisolasi
- Akun Gmail Virtual Per Profil
- Data Sensor Realistis: akselerometer, giroskop, magnetometer, dan sensor fusi gerak berasal dari satu model gerakan simulasi, sedangkan magnetometer, barometer, dan sensor cahaya mengikuti lokasi, ketinggian, dan waktu lokal profil, sehingga pemeriksaan silang antar sensor tetap konsisten.
  - Magnetometer: menyimulasikan medan kompas sesuai lokasi profil dan orientasi perangkat.
  - Sensor fusi gerak: menjaga gravitasi, akselerasi linear, rotation vector, dan orientasi konsisten dengan gerakan simulasi.
  - Barometer: melaporkan tekanan udara yang sesuai dengan ketinggian lokasi palsu, dengan pergeseran cuaca yang lambat.
  - Daftar sensor: membuat daftar sensor serta nama, vendor, jangkauan, dan resolusi tiap sensor sesuai perangkat simulasi.
- Memalsukan Waktu Aktif Perangkat
- Simulasi Perangkat
- Hide My Emulator (addon): menjalankan HideMyAndroid di emulator Android? Aplikasi target melihat ponsel asli, bukan emulator
- Hide My Contacts (addon): Jauhkan kontak, log panggilan, kalender, dan SMS asli Anda dari aplikasi di dalam profil. Setiap profil menampilkan kepada aplikasi tersebut kosong sama sekali, atau kumpulan data realistisnya sendiri: nama dan nomor telepon dari negara profil, riwayat panggilan yang bertambah hari demi hari, dan acara kalender sehari-hari. Data asli Anda tetap utuh di ponsel, dan apa pun yang ditulis aplikasi tidak pernah sampai ke data tersebut. Tersedia sebagai addon; berfungsi dengan akun gratis.
- Penyimpanan terpisah: Berikan setiap profil penyimpanannya sendiri. Aplikasi di dalam profil menyimpan foto, unduhan, dan file lainnya di sana, dan tidak lagi melihat file dari profil lain atau file asli Anda. File asli Anda tetap utuh. Fitur Premium; memerlukan Android 11 ke atas dan modul Proteus.
- Impor dan ekspor file: Salin foto, video, dan dokumen ke penyimpanan milik profil, atau keluar darinya. Berfungsi bersama Penyimpanan terpisah. Fitur Premium; memerlukan Android 11 ke atas dan modul Proteus.
- Clipboard terpisah: Aplikasi di dalam profil hanya bisa menyalin dan menempel di antara mereka sendiri. Apa yang Anda salin di aplikasi lain tidak masuk ke profil. Fitur Premium.
- Hapus metadata foto: Aplikasi di dalam profil menerima foto JPEG yang Anda pilih atau impor, tanpa data kamera, lokasi, dan waktu pengambilan. Jenis file lain dan foto asli Anda tidak diubah. Fitur Premium.
- Sistem Berbasis Profil
- Pencadangan & Pemulihan data aplikasi
- Cadangan & pemulihan otomatis: Aktifkan untuk sebuah profil: aplikasinya dicadangkan saat Anda beralih dari profil itu dan dipulihkan saat Anda kembali, sehingga setiap profil menyimpan datanya sendiri untuk sebagian besar aplikasi.
- Cloud Profiles (addon Premium): pindahkan profil antar ponsel. Cadangkan sebagian atau semua profil, termasuk data aplikasi yang tersimpan, ke cloud. Data dienkripsi di ponsel Anda dengan kata sandi Anda sendiri sebelum diunggah, lalu bisa dipulihkan di ponsel Anda yang lain
- Proxy Per Profil (HTTP / SOCKS): setiap profil dapat menggunakan konfigurasi proxy independennya sendiri
- Proxy tersimpan: Simpan proxy sekali, lalu pakai di profil mana pun. Mengedit proxy tersimpan akan memperbarui semua profil yang memakainya.
- Aturan domain: Pilih domain mana yang lewat proxy Anda dan mana yang terhubung langsung. Set aturan bisa dipakai bersama oleh beberapa profil, dan log koneksi menampilkan setiap koneksi. Fitur Premium.
- Sembunyikan Keyboard Mencurigakan
- Nilai Keyboard Default Virtual
- Dan Banyak Fitur Lainnya

Untuk menyembunyikan aplikasi dari aplikasi lain, gunakan HMA-OSS bersama HideMyAndroid.

### Gratis vs Premium

| Fitur                                                  | Freemium | Premium (Langganan) |
| ------------------------------------------------------ | :------: | :-----------------: |
| Jumlah maksimum profil                                 |    5     |     Tak terbatas     |
| Maksimum pembuatan profil per hari                     | 20/hari  |     Tak terbatas     |
| Sembunyikan pengidentifikasi perangkat                 | Sebagian |        Penuh         |
| Perlindungan tingkat native (C/C++)                    | Sebagian |          ✅          |
| Pencadangan & pemulihan data aplikasi                  |    ✅    |          ✅          |
| Cadangan & pemulihan otomatis per profil               |    ✅    |          ✅          |
| Proxy per profil (HTTP / SOCKS)                        |    ✅    |          ✅          |
| Proxy tersimpan (pakai ulang di beberapa profil)       |    ✅    |          ✅          |
| Sembunyikan VPN aktif dari aplikasi                    |    ✅    |          ✅          |
| Memalsukan Wi-Fi SSID/BSSID                            |    ✅    |          ✅          |
| Sembunyikan status Opsi Pengembang                     |    ✅    |          ✅          |
| Memalsukan installer sebagai Google Play               |    ✅    |          ✅          |
| Sembunyikan keyboard mencurigakan dari daftar keyboard aktif |    ✅    |          ✅          |
| Pemalsuan nilai keyboard default virtual               |    ✅    |          ✅          |
| Simulasi Perangkat                                     |    ✅    |          ✅          |
| Hide My Emulator (untuk emulator)                      |  Addon  |        Addon        |
| Hide My Contacts (kontak, log panggilan, kalender, SMS) |  Addon  |        Addon        |
| Sembunyikan koneksi proxy aktif dari aplikasi          |          |          ✅          |
| Aturan domain (proxy atau langsung per domain)         |          |          ✅          |
| Sembunyikan Root                                       |          |          ✅          |
| Sembunyikan LSPosed                                    |          |          ✅          |
| Sidik Jari Browser                                     |          |          ✅          |
| Memalsukan info kartu SIM                              |          |          ✅          |
| Memalsukan nomor ponsel                                |          |          ✅          |
| Sembunyikan status mode pesawat dari aplikasi          |          |          ✅          |
| Memalsukan jaringan Wi-Fi di sekitar                   |          |          ✅          |
| Memalsukan perangkat Bluetooth di sekitar              |          |          ✅          |
| Blokir perilaku pemindaian LAN privat                  |          |          ✅          |
| Memalsukan zona waktu berdasarkan geo                  |          |          ✅          |
| Memalsukan locale/wilayah berdasarkan geo              |          |          ✅          |
| Memalsukan GPS berdasarkan geo                         |          |          ✅          |
| Memalsukan identitas aplikasi                          |          |          ✅          |
| Akun Gmail virtual per profil                          |          |          ✅          |
| Isolasi akun virtual per profil                        |          |          ✅          |
| Penyimpanan terpisah untuk setiap profil (Android 11+) |          |          ✅          |
| Impor dan ekspor file (Android 11+)                    |          |          ✅          |
| Clipboard terpisah untuk setiap profil                 |          |          ✅          |
| Hapus metadata foto (JPEG)                             |          |          ✅          |
| Simulasikan data sensor akselerometer                  |          |          ✅          |
| Simulasikan data sensor giroskop                       |          |          ✅          |
| Simulasikan data sensor cahaya                         |          |          ✅          |
| Simulasikan data magnetometer (kompas)                 |          |          ✅          |
| Simulasikan sensor fusi gerak (gravitasi, vektor rotasi, orientasi) |          |          ✅          |
| Simulasikan data barometer (tekanan udara)             |          |          ✅          |
| Daftar sensor sesuai perangkat yang disimulasikan      |          |          ✅          |
| Memalsukan waktu aktif perangkat                       |          |          ✅          |
| Mode Headless (kontrol via ADB)                        |          |          ✅          |
| Cadangkan & pulihkan semua profil dan data aplikasi (ZIP) |          |          ✅          |
| Cloud Profiles (pindahkan profil antar ponsel)         |          |        Addon        |

Hook lokasi, lokal, dan zona waktu berlaku ketika proxy menyediakan informasi geo — atau dari lokasi kustom yang Anda tetapkan sendiri, tanpa memerlukan proxy.

Paket & harga: https://www.hidemyandroid.com/id/#pricing

### Pemberitahuan Penting

Modifikasi tingkat sistem selalu membawa risiko.  
Harap cadangkan ROM dan data penting Anda sebelum digunakan.

### Penafian

Gunakan dengan risiko Anda sendiri.  
Dengan memasang atau menggunakan HideMyAndroid, Anda sepenuhnya bertanggung jawab atas cara Anda menggunakannya.  
Pengembang tidak bertanggung jawab atas penyalahgunaan, pelanggaran hukum/kebijakan platform, penalti akun, kehilangan data, ketidakstabilan, atau bootloop.

### Pembaruan Berkelanjutan

HideMyAndroid dikelola secara aktif dengan pembaruan fitur dan stabilitas yang berkelanjutan.

### Permintaan Fitur

Permintaan fitur sangat diterima.  
Jika Anda membutuhkan kemampuan tertentu, bagikan kasus penggunaan Anda dan kami akan memprioritaskannya berdasarkan permintaan komunitas.

---

<a id="hi-latn"></a>
## Hinglish

[English](#english) | [简体中文](#zh-cn) | [Русская версия](#ru) | [Bahasa Indonesia](#id) | [Hinglish](#hi-latn) | [Français](#fr)

### Support / Discussion

Support: https://t.me/hidemyandroid

HideMyAndroid ek privacy-focused Android module hai jo profile-based masking/spoofing ke through app tracking aur device fingerprinting kam karne ke liye banaya gaya hai.

Official Website: https://www.hidemyandroid.com  
Web App / Dashboard: https://app.hidemyandroid.com  
Installation Guide: https://www.hidemyandroid.com/hi-latn/how-to-install/

### Requirements

- Android 9.0+ (Pie ya naya)
- Rooted Android device
- Sahi se kaam karta hua Xposed/LSPosed environment
- NeoZygisk aur Vector zaroori hain, Proteus optional hai (kuch features ko iski zaroorat hoti hai).
- Agar aap Xposed modules se familiar nahi hain, to yeh project aapke setup ke liye sahi nahi ho sakta.

### Yeh kaise kaam karta hai

Jab koi target app identifiers ya environment signals maangta hai, HideMyAndroid us request ko intercept karta hai aur aapke chune hue profile ke hisaab se configured spoofed values return karta hai.

### Feature List

- Device Identifiers spoof karein (Android ID, GAID, GSF ID, Widevine DRM ID, App Set ID, IMEI, Serial, ...)
- Native-Level Protection: spoof ki gayi values Java APIs aur native (C/C++) code paths dono par lagti hain, isliye jo apps system properties, files ya sensors ko natively padhte hain unhe bhi wahi values dikhti hain
- SIM Info spoof karein
- Mobile Number spoof karein
- Root chhupayein
- LSPosed chhupayein
- VPN Connection chhupayein
- Apps se Active Proxy Connection chhupayein
- Browser Fingerprint
- Airplane Mode chhupayein
- Wi-Fi Information chhupayein (NAME/MAC)
- Aas-paas ke Wi-Fi Networks spoof karein
- Aas-paas ke Bluetooth Devices spoof karein
- LAN Scan block karein
- Developer Mode chhupayein
- Headless Mode (ADB se control)
- Play Store Installation spoof karein
- IP ke hisaab se Timezone spoof karein
- IP ke hisaab se Region spoof karein
- IP ke hisaab se GPS Location spoof karein
- App Identity spoof karein
- Alag-alag Account Environment
- Gmail Accounts spoof karein (har profile ke liye alag)
- Real lagne wala Sensor Data: accelerometer, gyroscope, compass aur motion fusion sensors sab ek hi simulated motion model se aate hain, jabki compass, barometer aur light sensor profile ki location, altitude aur local time ko follow karte hain, isliye sensors ke beech cross-checks consistent rehte hain.
  - Magnetometer: profile location aur device orientation se match karta compass field simulate karta hai.
  - Motion fusion sensors: gravity, linear acceleration, rotation vector aur orientation ko simulated motion ke saath consistent rakhta hai.
  - Barometer: spoofed location ki altitude se match karta air pressure report karta hai, dheere-dheere badalte weather drift ke saath.
  - Sensor list: sensor list aur har sensor ka name, vendor, range aur resolution simulated device se match karta hai.
- Device Uptime spoof karein
- Device Simulation
- Hide My Emulator (addon): HideMyAndroid ko Android emulator par chala rahe hain? Target apps ko emulator ki jagah asli phone dikhta hai
- Hide My Contacts (addon): Apne asli contacts, call log, calendar aur SMS ko profile ke apps se door rakhein. Har profile unhe ya to kuch bhi nahi dikhata, ya apna khud ka realistic set: profile ke desh ke naam aur phone numbers, din-ba-din badhti call history, aur rozmarra ke calendar events. Aapka asli data phone par jaisa hai waisa hi rehta hai, aur apps jo kuch likhte hain woh us tak nahi pahunchta. Addon ke roop mein available; Free account ke saath kaam karta hai.
- Alag storage: Har profile ko uska apna alag storage dein. Profile ke apps apni photos, downloads aur baaki files wahin rakhte hain, aur unhein doosre profiles ki files ya aapki asli files nahi dikhtin. Aapki asli files jaisi hain waisi rehti hain. Premium feature; Android 11 ya usse naya aur Proteus module zaroori hai.
- Files import aur export karein: Photos, videos aur documents ko profile ke apne storage mein copy karein, ya wahan se bahar nikaalein. Alag storage ke saath kaam karta hai. Premium feature; Android 11 ya usse naya aur Proteus module zaroori hai.
- Alag clipboard: Profile ke apps sirf aapas mein copy aur paste kar sakte hain. Doosre apps mein aap jo copy karte hain, woh profile mein nahi aata. Premium feature.
- Photo metadata hatayein: Aapki chuni ya import ki hui JPEG photos profile ke apps ko camera ki jaankari, location aur photo lene ke samay ke bina milti hain. Baaki file types aur aapki asli photos mein koi badlaav nahi hota. Premium feature.
- Profile-Based System
- App data ka Backup aur Restore
- Auto backup aur restore: Profile ke liye on karein: profile chhodte samay uske apps ka backup ho jaata hai aur wapas aane par restore, taaki har profile ka apna data zyaadatar apps ke liye bana rahe.
- Cloud Profiles (Premium addon): profiles ko phones ke beech le jayein. Kuch ya saare profiles ka, unke saved app data ke saath, cloud par backup lein. Upload se pehle yeh aapke phone par hi aapke apne password se encrypt hota hai, phir aap ise apne doosre phones par restore kar sakte hain
- Har Profile ka apna Proxy (HTTP / SOCKS): har profile apna independent proxy configuration use kar sakta hai
- Saved proxies: Proxy ek baar save karein aur use kisi bhi profile mein dobara use karein. Saved proxy edit karne par use istemaal karne wale sabhi profiles update ho jaate hain.
- Domain rules: Chunein ki kaun se domains aapke proxy se jaayenge aur kaun se seedhe connect honge. Rule sets kai profiles ke beech share ho sakte hain, aur connection log har connection dikhata hai. Premium feature.
- Suspicious Keyboards chhupayein
- Virtual Default Keyboard Value
- Aur bhi bahut Features

Apps ko doosre apps se chhupane ke liye HideMyAndroid ke saath HMA-OSS use karein.

### Free vs Premium

| Feature                                                    | Freemium | Premium (Subscription) |
| ---------------------------------------------------------- | :------: | :--------------------: |
| Maximum profiles                                           |    5     |       Unlimited        |
| Ek din mein maximum profile banana                         |  20/din  |       Unlimited        |
| Device identifiers chhupayein                              | Partial  |          Full          |
| Native-level (C/C++) protection                            | Partial  |           ✅           |
| Profile data backup aur restore karein                     |    ✅    |           ✅           |
| Har profile ke liye auto backup aur restore                |    ✅    |           ✅           |
| Har profile ke liye proxy (HTTP / SOCKS)                   |    ✅    |           ✅           |
| Saved proxies (ek proxy kai profiles mein)                 |    ✅    |           ✅           |
| Apps se active VPN chhupayein                              |    ✅    |           ✅           |
| Wi-Fi SSID/BSSID spoof karein                              |    ✅    |           ✅           |
| Developer Options state chhupayein                         |    ✅    |           ✅           |
| Installer ko Google Play jaisa spoof karein                |    ✅    |           ✅           |
| Suspicious keyboards chhupayein                            |    ✅    |           ✅           |
| Virtual default keyboard value                             |    ✅    |           ✅           |
| Device simulation                                          |    ✅    |           ✅           |
| Hide My Emulator (emulators ke liye)                       |  Addon  |         Addon         |
| Hide My Contacts (contacts, call log, calendar, SMS)       |  Addon  |         Addon         |
| Apps se active proxy connection chhupayein                 |          |           ✅           |
| Domain rules (har domain ke liye proxy ya direct)          |          |           ✅           |
| Root chhupayein                                            |          |           ✅           |
| LSPosed chhupayein                                         |          |           ✅           |
| Browser Fingerprint                                        |          |           ✅           |
| SIM card info spoof karein                                 |          |           ✅           |
| Mobile number spoof karein                                 |          |           ✅           |
| Airplane Mode state chhupayein                             |          |           ✅           |
| Aas-paas ke Wi-Fi networks spoof karein                    |          |           ✅           |
| Aas-paas ke Bluetooth devices spoof karein                 |          |           ✅           |
| Private LAN scan behavior block karein                     |          |           ✅           |
| Geo ke hisaab se timezone spoof karein                     |          |           ✅           |
| Geo ke hisaab se locale/region spoof karein                |          |           ✅           |
| Geo ke hisaab se GPS spoof karein                          |          |           ✅           |
| App identity spoof karein                                  |          |           ✅           |
| Gmail Accounts spoof karein                                |          |           ✅           |
| Har profile ke liye virtual account isolation              |          |           ✅           |
| Har profile ke liye Alag storage (Android 11+)             |          |           ✅           |
| Files import aur export karein (Android 11+)               |          |           ✅           |
| Har profile ke liye Alag clipboard                         |          |           ✅           |
| Photo metadata hatayein (JPEG)                             |          |           ✅           |
| Accelerometer sensor data simulate karein                  |          |           ✅           |
| Gyroscope sensor data simulate karein                      |          |           ✅           |
| Light sensor data simulate karein                          |          |           ✅           |
| Magnetometer (compass) data simulate karein                |          |           ✅           |
| Motion fusion sensors simulate karein (gravity, rotation vector, orientation) |          |           ✅           |
| Barometer (air pressure) data simulate karein              |          |           ✅           |
| Sensor list ko simulated device se match karein            |          |           ✅           |
| Device uptime spoof karein                                 |          |           ✅           |
| Headless Mode (ADB se control)                             |          |           ✅           |
| Saare profiles aur app data ka backup aur restore (ZIP)    |          |           ✅           |
| Cloud Profiles (profiles ko phones ke beech le jayein)     |          |         Addon         |

Location, locale aur timezone hooks tab apply hote hain jab proxy geo info deta ho — ya phir aapki khud set ki hui custom location se, bina kisi proxy ke.

Plans aur pricing: https://www.hidemyandroid.com/hi-latn/#pricing

### Zaroori Suchna

System-level modification mein hamesha risk hota hai.  
Use karne se pehle apne ROM aur zaroori data ka backup zaroor lein.

### Disclaimer

Apne risk par use karein.  
HideMyAndroid install ya use karke, aap iske use ke tareeke ke liye poori tarah khud zimmedar hain.  
Developers misuse, laws/platform policies ke violation, account penalties, data loss, instability ya bootloops ke liye zimmedar nahi hain.

### Lagataar Updates

HideMyAndroid actively maintained hai aur ismein lagataar feature aur stability updates aate rehte hain.

### Feature Requests

Feature requests ka swagat hai.  
Agar aapko koi khaas capability chahiye, to apna use case share karein aur hum community demand ke hisaab se priority denge.

---

<a id="fr"></a>
## Français

[English](#english) | [简体中文](#zh-cn) | [Русская версия](#ru) | [Bahasa Indonesia](#id) | [Hinglish](#hi-latn) | [Français](#fr)

### Support / Discussion

Support: https://t.me/hidemyandroid

HideMyAndroid est un module Android axé sur la confidentialité, conçu pour réduire le pistage par les applications et l'identification de l'appareil par empreinte (device fingerprinting) grâce au masquage et à la falsification par profil.

Site officiel : https://www.hidemyandroid.com  
Application web / Tableau de bord : https://app.hidemyandroid.com  
Guide d'installation : https://www.hidemyandroid.com/fr/how-to-install/

### Prérequis

- Android 9.0+ (Pie ou plus récent)
- Appareil Android rooté
- Environnement Xposed/LSPosed fonctionnel
- NeoZygisk et Vector sont obligatoires, Proteus est facultatif (certaines fonctions en ont besoin).
- Si vous ne connaissez pas les modules Xposed, ce projet risque de ne pas convenir à votre configuration.

### Fonctionnement

Lorsqu'une application ciblée demande des identifiants ou des signaux d'environnement, HideMyAndroid intercepte la requête et renvoie les valeurs falsifiées configurées selon le profil sélectionné.

### Liste des fonctionnalités

- Falsifier les identifiants de l'appareil (Android ID, GAID, GSF ID, Widevine DRM ID, App Set ID, IMEI, numéro de série, ...)
- Protection au niveau natif : les valeurs falsifiées s'appliquent aux API Java et au code natif (C/C++), si bien que les applications qui lisent nativement les propriétés système, les fichiers ou les capteurs voient les mêmes valeurs
- Falsifier les infos SIM
- Falsifier le numéro de mobile
- Masquer le root
- Masquer LSPosed
- Masquer la connexion VPN
- Masquer la connexion proxy active aux applications
- Empreinte de navigateur
- Masquer le mode avion
- Masquer les informations Wi-Fi (nom/MAC)
- Falsifier les réseaux Wi-Fi à proximité
- Falsifier les appareils Bluetooth à proximité
- Bloquer le scan du réseau local
- Masquer le mode développeur
- Mode headless (contrôle via ADB)
- Falsifier l'installation via le Play Store
- Fuseau horaire basé sur l'IP
- Région basée sur l'IP
- Position GPS basée sur l'IP
- Falsifier l'identité des applications
- Environnement de comptes isolé
- Falsifier les comptes Gmail (séparément pour chaque profil)
- Données de capteurs réalistes : l'accéléromètre, le gyroscope, la boussole et les capteurs de mouvement fusionnés proviennent tous d'un même modèle de mouvement simulé, tandis que la boussole, le baromètre et le capteur de luminosité suivent la position, l'altitude et l'heure locale du profil, afin que les vérifications croisées entre capteurs restent cohérentes.
  - Magnétomètre : simule un champ magnétique de boussole correspondant à la position du profil et à l'orientation de l'appareil.
  - Capteurs de mouvement fusionnés : garde la gravité, l'accélération linéaire, le vecteur de rotation et l'orientation cohérents avec le mouvement simulé.
  - Baromètre : indique une pression atmosphérique correspondant à l'altitude de la position falsifiée, avec une lente dérive météorologique.
  - Liste des capteurs : aligne la liste des capteurs ainsi que le nom, le fabricant, la plage et la résolution de chaque capteur sur l'appareil simulé.
- Falsifier la durée de fonctionnement
- Simulation d'appareil
- Hide My Emulator (add-on) : vous utilisez HideMyAndroid sur un émulateur Android ? Les applications ciblées voient un vrai téléphone au lieu d'un émulateur
- Hide My Contacts (add-on) : Gardez vos vrais contacts, votre journal d'appels, votre agenda et vos SMS hors de portée des applications d'un profil. Chaque profil leur montre soit rien du tout, soit son propre jeu de données réaliste : des noms et numéros de téléphone du pays du profil, un historique d'appels qui s'étoffe jour après jour et des événements d'agenda du quotidien. Vos vraies données restent intactes sur le téléphone, et rien de ce que les applications écrivent ne les atteint. Disponible en tant qu'add-on ; fonctionne avec un compte gratuit.
- Stockage séparé : Donnez à chaque profil son propre stockage. Les applications du profil y conservent leurs photos, téléchargements et autres fichiers, et ne voient plus les fichiers de vos autres profils ni vos vrais fichiers. Vos vrais fichiers restent intacts. Fonction Premium ; nécessite Android 11 ou plus récent et le module Proteus.
- Importer et exporter des fichiers : Copiez des photos, des vidéos et des documents dans le stockage propre à un profil, ou hors de celui-ci. Fonctionne avec l'option Stockage séparé. Fonction Premium ; nécessite Android 11 ou plus récent et le module Proteus.
- Presse-papiers séparé : Les applications d'un profil copient et collent uniquement entre elles. Ce que vous copiez dans d'autres applications n'entre pas dans le profil. Fonction Premium.
- Supprimer les métadonnées des photos : Les applications d'un profil reçoivent les photos JPEG que vous choisissez ou importez, sans les données sur l'appareil photo, la position et l'heure de prise de vue. Les autres types de fichiers et vos originaux ne changent pas. Fonction Premium.
- Système basé sur les profils
- Sauvegarde et restauration des données d'applications
- Sauvegarde et restauration automatiques : Activez-la pour un profil : ses applications sont sauvegardées quand vous le quittez et restaurées quand vous y revenez, si bien que chaque profil garde ses propres données pour la plupart des applications.
- Cloud Profiles (add-on Premium) : déplacez vos profils d'un téléphone à l'autre. Sauvegardez dans le cloud certains ou tous vos profils, y compris les données d'applications enregistrées, chiffrés sur votre téléphone avec votre propre mot de passe avant l'envoi, puis restaurez-les sur vos autres téléphones
- Proxy par profil (HTTP / SOCKS) : chaque profil peut utiliser sa propre configuration de proxy indépendante
- Proxys enregistrés : Enregistrez un proxy une fois et réutilisez-le dans n'importe quel profil. Modifier un proxy enregistré met à jour tous les profils qui l'utilisent.
- Règles de domaines : Choisissez quels domaines passent par votre proxy et lesquels se connectent directement. Les jeux de règles se partagent entre profils, et un journal des connexions affiche chaque connexion. Fonction Premium.
- Masquer les claviers suspects
- Valeur de clavier par défaut virtuelle
- Et bien plus encore

Pour masquer des applications aux autres applications, utilisez HMA-OSS avec HideMyAndroid.

### Free ou Premium

| Fonctionnalité                                             | Freemium | Premium (abonnement) |
| ---------------------------------------------------------- | :------: | :------------------: |
| Nombre maximal de profils                                  |    5     |       Illimité       |
| Nombre maximal de profils créés par jour                   | 20/jour  |       Illimité       |
| Masquer les identifiants de l'appareil                     | Partiel  |       Complet        |
| Protection au niveau natif (C/C++)                         | Partiel  |          ✅          |
| Sauvegarder et restaurer les données des profils           |    ✅    |          ✅          |
| Sauvegarde et restauration automatiques par profil         |    ✅    |          ✅          |
| Proxy par profil (HTTP / SOCKS)                            |    ✅    |          ✅          |
| Proxys enregistrés (réutilisables d'un profil à l'autre)   |    ✅    |          ✅          |
| Masquer le VPN actif aux applications                      |    ✅    |          ✅          |
| Falsifier le SSID/BSSID Wi-Fi                              |    ✅    |          ✅          |
| Masquer l'état des options pour les développeurs           |    ✅    |          ✅          |
| Faire passer l'installateur pour Google Play               |    ✅    |          ✅          |
| Masquer les claviers suspects                              |    ✅    |          ✅          |
| Valeur de clavier par défaut virtuelle                     |    ✅    |          ✅          |
| Simulation d'appareil                                      |    ✅    |          ✅          |
| Hide My Emulator (pour émulateurs)                         |  Add-on  |        Add-on        |
| Hide My Contacts (contacts, journal d'appels, agenda, SMS) |  Add-on  |        Add-on        |
| Masquer la connexion proxy active aux applications         |          |          ✅          |
| Règles de domaines (proxy ou connexion directe par domaine) |          |          ✅          |
| Masquer le root                                            |          |          ✅          |
| Masquer LSPosed                                            |          |          ✅          |
| Empreinte de navigateur                                    |          |          ✅          |
| Falsifier les infos de la carte SIM                        |          |          ✅          |
| Falsifier le numéro de mobile                              |          |          ✅          |
| Masquer l'état du mode avion                               |          |          ✅          |
| Falsifier les réseaux Wi-Fi à proximité                    |          |          ✅          |
| Falsifier les appareils Bluetooth à proximité              |          |          ✅          |
| Bloquer le scan du réseau local privé                      |          |          ✅          |
| Falsifier le fuseau horaire selon la géolocalisation       |          |          ✅          |
| Falsifier les paramètres régionaux/la région selon la géolocalisation |          |          ✅          |
| Falsifier le GPS selon la géolocalisation                  |          |          ✅          |
| Falsifier l'identité des applications                      |          |          ✅          |
| Falsifier les comptes Gmail                                |          |          ✅          |
| Isolation des comptes virtuels par profil                  |          |          ✅          |
| Stockage séparé pour chaque profil (Android 11+)           |          |          ✅          |
| Importer et exporter des fichiers (Android 11+)            |          |          ✅          |
| Presse-papiers séparé pour chaque profil                   |          |          ✅          |
| Supprimer les métadonnées des photos (JPEG)                |          |          ✅          |
| Simuler les données de l'accéléromètre                     |          |          ✅          |
| Simuler les données du gyroscope                           |          |          ✅          |
| Simuler les données du capteur de luminosité               |          |          ✅          |
| Simuler les données du magnétomètre (boussole)             |          |          ✅          |
| Simuler les capteurs de mouvement fusionnés (gravité, vecteur de rotation, orientation) |          |          ✅          |
| Simuler les données du baromètre (pression atmosphérique)  |          |          ✅          |
| Aligner la liste des capteurs sur l'appareil simulé        |          |          ✅          |
| Falsifier la durée de fonctionnement de l'appareil         |          |          ✅          |
| Mode headless (contrôle via ADB)                           |          |          ✅          |
| Sauvegarder et restaurer tous les profils et données d'applications (ZIP) |          |          ✅          |
| Cloud Profiles (déplacer vos profils d'un téléphone à l'autre) |          |        Add-on        |

Les hooks de position, de paramètres régionaux et de fuseau horaire s'appliquent lorsqu'un proxy fournit des informations de géolocalisation — ou à partir d'une position personnalisée que vous définissez vous-même, sans proxy.

Offres et tarifs : https://www.hidemyandroid.com/fr/#pricing

### Avertissement important

Toute modification au niveau du système comporte toujours des risques.  
Sauvegardez votre ROM et vos données importantes avant utilisation.

### Clause de non-responsabilité

Utilisation à vos propres risques.  
En installant ou en utilisant HideMyAndroid, vous êtes seul responsable de la manière dont vous l'utilisez.  
Les développeurs ne sont pas responsables des usages abusifs, des violations des lois ou des règles des plateformes, des sanctions sur les comptes, des pertes de données, de l'instabilité ou des bootloops.

### Mises à jour continues

HideMyAndroid est activement maintenu, avec des mises à jour régulières des fonctionnalités et de la stabilité.

### Demandes de fonctionnalités

Les demandes de fonctionnalités sont les bienvenues.  
Si vous avez besoin d'une fonctionnalité précise, décrivez votre cas d'usage : nous fixerons les priorités en fonction de la demande de la communauté.
