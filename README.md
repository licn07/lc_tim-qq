# Lc 登录管理工具

> 面向多账号场景的轻量安卓管理工具 —— 上号 / 抓号 / 挂机 / 验号，一套搞定。
>
> 作者：**Lc** · 当前版本：**v231**（2026.12.12）· 界面：ColorOS 同款凝光视效
>
> 工程有两个同构变体，源码逐字一致，仅包名不同：**TIM 版**（`com.tencent.tim`）/ **QQ 版**（`com.tencent.mobileqq`）。到底该装哪个，见下方「[怎么选包](#怎么选包)」。

---

## 怎么选包

2.0 只有一个版本，但分 TIM 版和 QQ 版两个安装包。功能完全一样，区别只在于怎么处理你手机上的 QQ。

> **先确认系统**：2.0 需要 **Android 12（API 31）及以上**。
> 低于这个版本装不上（提示「解析包错误」），请直接用旧版本 v225。

| | **TIM 版** | **QQ 版** |
|---|---|---|
| 安装包名 | `com.tencent.tim` | `com.tencent.mobileqq` |
| 装之前要不要卸载官方 QQ | **不用**，直接装 | **必须卸载**，否则装不上 |
| 怎么处理 QQ | 软件内「伪装卸载 QQ」临时隐藏，用完一键恢复，数据不丢 | 自己就顶着 QQ 包名，没什么可处理 |
| 需要提权 | Root 或 Shizuku，二选一 | **不需要**，零依赖 |
| 「伪装卸载」按钮 | 有 | 无（占着自己的包名，没法再藏） |

### 一句话总结

- **还想正常用 QQ** → 选 **TIM 版**。官方 QQ 原地不动，要上号时临时隐藏，用完还原。
- **这是专门的跑号机、手机里不需要 QQ** → 选 **QQ 版**。省掉每次手动隐藏的步骤，还不用装 Root/Shizuku。

### 两个都装行不行

技术上可以（包名不同），但**不建议**：两个版本共用同一份数据目录 `/storage/emulated/0/1LICN/数据号/` 和同一份日志、同一份账号文件，同时开着会互相抢写入，排查问题时日志也混在一起分不清。

### 别搞错的三件事

1. **官方 TIM 也要小心** —— TIM 版占着 `com.tencent.tim`。手机上有 TIM 的话得先卸掉。
2. **换版本要重装** —— 两个包名不同，从 TIM 版换到 QQ 版不是覆盖升级，是重新安装。账号数据在 `/1LICN/数据号/` 里，不受影响。
3. **升级必须同签名** —— 两个包都是同一把 keystore（`CN=Tim Max, OU=Lc`）签的，所以 TIM → TIM、QQ → QQ 之间可直接覆盖安装，不用卸载。

---

## 这是什么

一套 Kotlin + Jetpack Compose 写的账号管理工具，把「多开上号」这件事里最烦的几步自动化掉。

界面直接调用 ColorOS 17 的凝光视效（液态玻璃），不是仿制 —— 是引入原厂组件库。

---

## 功能

### 上号模式
把账号数据（token）直接登入游戏，不用手打账号密码。

### 抓号模式
启动游戏并抓取登录凭证，自动生成数据号存到 `/1LICN/数据号/`。

### 挂机模式
不启动游戏也能走抓号流程，用于免登录场景。

### 验号模式
输入 token 就能查：昵称、性别、地区、出生年、VIP、角色名、角色 ID、等级、在线状态、最后登录与下线时间、注册时间、角色头像。
验过的会记住时间，下次点开直接看；有效时问你要不要存进数据号列表。

### 便签
保存账号数据时自动记一条，按游戏分组。支持添加、编辑、按序删除、批量选删、清空。
**存储双落点**：优先写 `/1LICN/数据号/便签.txt`（可跨设备），外部无权限时自动存应用私有目录并明确告知。

### 工具页
- 数据号列表
- OP ↔ ACC 格式互转（纯本地计算，不联网）
- 禁玩器、第三方工具入口
- 导出全部日志（**不含账号数据**）

---

## 技术栈

| 项 | 说明 |
|---|---|
| 语言 | Kotlin + Java 17 |
| 最低支持 | **Android 12（API 31）** |
| 编译目标 | SDK 37.2 / buildTools 37.0.0 |
| UI | Jetpack Compose + ColorOS 凝光视效组件 |
| 提权 | Root（`su`）优先，Shizuku 兜底（**仅 TIM 版**） |
| 主要依赖 | Compose、Activity Compose、Shizuku API、Navigation3 |

正式包约 **5.3 MB**（含水印特效、图形资源与全部功能）。

---

## 启动流程

```
冷启动
  → SplashGateActivity   更新检测闸门，通过才放行
  → GuideActivity        首次引导（权限 + 口令验证）
  → MainActivity         主界面
```

每个环节都有兜底：

- **更新检测失败**（断网）→ 读本地缓存 → 再失败给 3 天宽限放行，不把人锁死在启动页
- **弱机渲染不了液态玻璃** → 启动心跳探测，闪退一次后下次自动进纯色安全模式页
- **崩溃** → 日志双落点写入（私有目录 + 外部目录），进得去就能导出

---

## 更新检测

不依赖服务器、不调 GitHub API、不需要 token。

```
APP 启动 ──GET──> GitHub 仓库根目录的 version2.0.json
                      │
                      ├─ 五个源并发竞速，谁先成功用谁
                      │    ① cdn.jsdmirror.com        （国内可用）
                      │    ② gh-proxy.com             （国内可用）
                      │    ③ ghproxy.net              （反代，兜底）
                      │    ④ raw.githubusercontent.com
                      │    ⑤ cdn.jsdelivr.net
                      │
                      └─ 全部失败 → 读本地缓存 → 再失败才算检测未通过
```

单源超时 8 秒，整轮预算 13 秒。前两个是国内镜像，因为 GitHub 官方域名在国内基本全线阻断。

### 文件名分工

| 版本线 | 读哪个文件 | 状态 |
|---|---|---|
| 2.0 TIM | `version2.0.json` | 当前维护 |
| 2.0 QQ | `version2.0-qq.json` | 当前维护 |
| 旧版 v225 | `version.json` | 已停更 |

公告同理：`notice2.0.json` / `notice2.0-qq.json` / `notice.json`。

### 免检与宽限

两个独立机制，都是 **3 天**：

- **免检票**（`PASS`）：真实联网校验通过后写入，3 天内不再联网
- **宽限票**（`SNOOZE`）：网络不通、数据源全挂、用户点「稍后再试」时写入，3 天内放行不弹窗

两张票都存在**应用私有目录**，XOR 加密 + HMAC 签名，密钥由包名派生，外部改不了也复制不走。
**只有真实联网拿到 JSON 才刷新免检时间戳**，走本地缓存放行不续期。

### 更新卡片

检测到新版本后弹出**强制更新**卡片：

- 不可取消，点外部 / 返回键无效
- 只有「去网盘下载」一个出口
- 多个下载源竖排，按 JSON 里的顺序

网络不通时出现「稍后再试」，点了可继续用 3 天。

### version.json 格式

放在仓库**根目录**，文件名用英文，分支 `main`：

```json
{
  "versionCode": 231,
  "versionName": "2026.12.12",
  "minVersionCode": 230,
  "changelog": "1. 修复闪屏\\n2. 优化启动动画",
  "downloads": [
    { "name": "中国移动云盘", "url": "https://yun.139.com/..." },
    { "name": "迅雷云盘", "url": "https://pan.xunlei.com/..." },
    { "name": "UC 网盘", "url": "https://drive.uc.cn/..." }
  ],
  "size": 5603677,
  "md5": "1ccb0053d9eba1befba8d76271ffce74"
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `versionCode` | 是 | 整数，必须大于本地才提示，每次发版递增 |
| `versionName` | 是 | 显示给用户看的版本号 |
| `changelog` | 否 | 更新说明，换行必须写成 `\\n` |
| `downloads` | 是 | 下载源数组，几项就显示几个按钮 |
| `minVersionCode` | 否 | 语义标记，当前代码不参与判更 |
| `size` | 否 | 字节数，>0 才在卡片里显示体积 |
| `md5` | 否 | 下载后校验用 |

**注意**：`changelog` 里的换行必须是 `\\n` 两个字符，直接敲回车会破坏 JSON；数组最后一项后面不能有逗号。

### 发版流程

1. 两个工程改 `versionCode +1`、`versionName` 改当天日期
2. 编译两个 APK，传网盘，拿分享链接
3. 编辑 `version2.0.json` / `version2.0-qq.json`：版本号 / changelog / 三个网盘链接 / size / md5
4. 同步 `notice2.0*.json` 的 `id`（换 `id` 才会重新弹）
5. commit + push

**APK 不上传仓库**，只进网盘；仓库只放 JSON 和 index.html。

`raw.githubusercontent` 推送即生效；jsDelivr 有约 12 小时 CDN 缓存（代码里带时间戳破缓存）。

---

## 构建

### 环境要求

- JDK 17
- Android SDK：platform `android-37.2`、build-tools `37.0.0`
- Gradle 9.6
- AGP 9.4.1（内置 Kotlin 支持，无需单独 kotlin.android 插件）
- **aapt2 需可用**（arm 设备上用 qemu 包装 x86_64 版，见下）

如果 aapt2 报 `Daemon startup failed`，在 `gradle.properties` 里加：

```properties
android.aapt2FromMavenOverride=/path/to/aapt2-wrapper
```

### 命令

```sh
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
cd <工程目录>
/root/gradle-dl/gradle-9.6.0/bin/gradle assembleRelease
```

产物：`app/build/outputs/apk/release/app-release.apk`

### 签名

正式包使用自建 keystore，V1 关、V2/V3/V4 开。

```
证书主体    CN=Tim Max, OU=Lc, O=Lc, L=City, ST=State, C=CN
SHA-256     6139bf10279b9bac1b3737691756fa568dde20fffccec91b755a15f14c0f9e8c
```

> ⚠️ **keystore 与密码必须永久备份**。丢失后所有已发布版本都无法覆盖更新，用户只能卸载重装（数据全丢）。

### 构建耗时

- 全量：3～6 分钟（依赖已缓存）
- 增量（含 R8 + 签名）：40～60 秒

---

## 目录结构

```
app/src/main/java/com/tencent/tim/
├── SplashGateActivity.java   启动闸门：更新检测 + 加载动画
├── GuideActivity.kt          首次引导 + 口令验证 + 「获取口令」入口
├── MainActivity.kt           主界面（三页切换 + 客服弹窗 + 三群卡片）
├── UpdateChecker.kt          更新检测（五源竞速 + 票据免检 + 宽限）
├── UpdateTicket.kt           免检/宽限票据（XOR + HMAC，存私有目录）
├── SignatureGuard.java       签名校验（启动闸门第一行）
├── CrashSafeMode.java        安全模式（启动心跳 + 降级）
├── CrashHandler.java         崩溃捕获（双落点）
├── LogPaths.java             日志路径统一管理
├── LogExporter.java          日志打包（剔除账号数据）
├── GlassSafeMode.java        玻璃特效分档判定
├── S.java                    字符串运行期解码（防明文扫描）
├── data/
│   ├── NoteRepo.kt           便签数据层（双落点 + 回读校验）
│   ├── VerifyEngine.kt       验号引擎
│   └── GameItem.kt           游戏列表
└── page/
    ├── HomePage.kt           首页（模式胶囊 + 账号状态）
    ├── ToolsPage.kt          工具页
    ├── MinePage.kt           我的（崩溃日志入口 + 客服）
    ├── LoginPage.kt          登录页（便签列表 + 添加/编辑/删除）
    └── ...

com/tencent/open/agent/
├── AgentActivity.java        上号/抓号/挂机会话（约 3,500 行）
├── AgentPanel.kt             操作方格面板
└── AgentStyle.java           会话页独立背景

com/liquidglass/java/miba/
├── LiquidGlassView.java      玻璃视口
├── Platform.java             后端能力探测（三档）
└── ...（20+ 个玻璃组件）
```

---

## 已知问题

### 部分机型液态玻璃闪烁 / 闪退

**症状**：荣耀等机型上验证完口令直接闪退，`crash_log.txt` 为空、无 Java 堆栈。

**原因**：液态玻璃依赖的 `RenderEffect` / `RuntimeShader`(AGSL) 在个别 GPU 上会在 native 层直接崩进程 —— 不产生 Java 异常，崩溃捕获抓不到。

**处理**：三层兑底

1. **分档降级**：`GlassSafeMode.applyToPlatform()` 启动时探测 GPU 能力，能开几档开几档，只砍最上面那档（完整 → 基础 → 朴素）。
2. **启动心跳**：`SplashGateActivity` 进页打点 `boot_pending`，主界面第一帧画完清掉。进程没活到第一帧就留下标记，下次启动自动进**安全模式页**（纯色界面 + 一键打包日志）。
3. **机型名单**：已知会崩的机型（如 PFJM10、OPD2101，ColorOS 砍了着色器指令集）直接降档。

还在闪退就发日志，按日志加名单。

### 更新检测依赖网络

国内 GitHub 访问不稳定时，五个源可能全部超时。此时：

- 有免检票 → 直接放行
- 有宽限票 → 直接放行
- 都没有 → 给 3 天宽限放行，不锁死

不会出现「没网就进不去」的情况。

---

## 日志位置

排查问题时看这几个文件：

| 文件 | 内容 |
|---|---|
| `/storage/emulated/0/1LICN/数据号/上号器日志/启动日志.txt` | 每次启动完整过程、结论、各更新源实测结果 |
| `/storage/emulated/0/1LICN/数据号/上号器日志/crash_log.txt` | Java 未捕获异常堆栈 |
| `/storage/emulated/0/1LICN/数据号/上号器日志/shizuku_debug.log` | 提权通道执行记录（仅 TIM 版） |
| `/storage/emulated/0/1LICN/数据号/上号器日志/调试模式` | 存在则显示调试面板 |

**双落点保障**：外部目录写不了（没给「所有文件访问」权限）时，日志同时写进应用私有目录。
应用内入口：**我的 → 查看崩溃日志**，或者客服弹窗的「打包日志」按钮。

---

## 免责声明

本工具仅供学习交流与个人账号管理使用。请勿用于非法用途。

使用本工具产生的任何后果由使用者自行承担，作者不对因使用本工具导致的账号异常、数据丢失或其他损失负责。

—— Lc
