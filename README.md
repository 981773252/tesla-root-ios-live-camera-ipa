# 特斯拉root-手机iPhone的iOS开启远程实时摄像头功能栏，安装包ipa

> 中国区 Tesla App（iOS 4.63.5）解锁「实时摄像头 / Live Camera」入口，附带钥匙串修复注入程序、完整签名安装教程与图解。

本仓库提供两套东西，缺一不可：

| 文件 | 作用 |
|---|---|
| **IPA 安装包** | 在 `main.jsbundle`（Hermes v96）里打好的补丁，解锁实时摄像头入口与预览页 |
| **`TeslaKeychainFix.dylib` 注入程序** | 修复免费个人证书重签后钥匙串组丢失导致的「每次重登 / 手机钥匙无法设置」 |

> ⚠️ 请先阅读 [DISCLAIMER.md](DISCLAIMER.md)。IPA 为脱壳重打包包，**不含** Tesla 官方签名，需要自行用轻松签 / Sideloadly 等工具重签安装。本仓库不提供任何 Apple 证书、描述文件或账号。

---

## 一、效果与适用范围

| 项目 | 补丁前 | 补丁后 |
|---|---|---|
| 首页「实时摄像头」入口 | 中国区账号隐藏 | ✅ 显示，直接进入 `VehicleCamerasScreen` |
| 预览页连接门控 | 被弹窗 / hermes 状态拦截 | ✅ 已移除 |
| 登录态持久化 | 免费证书下每次冷启动重登 | ✅ 由注入 dylib 修复 |
| 手机钥匙 | 「启动蓝牙以便使用手机钥匙」，无法设置 | ✅ 出现「设置」按钮 |
| 两个点不动、忽略不掉的黄色感叹号 | 常驻首页 | ✅ 从渲染数组中移除 |

**适用条件**（其它版本需重新定位偏移，见 [自制补丁](#九自制补丁)）：

- Tesla App iOS **4.63.5 (4961)**，脱壳 IPA，`com.teslamotors.TeslaApp`
- `main.jsbundle` = Hermes bytecode **v96**，大小 **130,755,079** 字节，原版 md5 `e57981d142202c119183483525663411`
- 中国区账号 / 中国区车辆（`VAPI_countryCode=CN`）
- 车机侧需要 `GUI_mobileCameraAccessEnabled=true`、`FEATURE_CamViewerServiceEnabled=true`、Premium 连通性套餐、`hermes-livestream` 运行；本车机 `feature-2026.26.200-fsd-cn` 实测已全部满足，**无需改车机**
- iPhone 上装有轻松签 / ESign（或 Sideloadly），使用免费个人 Apple ID 即可

---

## 二、整体链路图解

<img src="docs/images/01-overview.svg" alt="整体链路" width="100%">

**一句话原理**：Tesla App 全球只有一个包，中国区实时摄像头功能代码（WebRTC `startWebcam`、`WEBCAM_CREATE_SESSION`、`VehicleCamerasScreen`）本来就在 IPA 里，只是被 `getIsCNUser` 与车辆能力位门控藏起来；补丁把这些门控恒置 true。免费证书重签会剥掉 `keychain-access-groups`，导致登录 token 与手机钥匙密钥存不进共享钥匙串，所以另外用注入 dylib 把 `SecItem*` 请求里的 `kSecAttrAccessGroup` 去掉，回退到默认钥匙串组。

---

## 三、文件清单与下载

| 文件 | 位置 | 大小 | 说明 |
|---|---|---|---|
| `Tesla-4.63.5-LiveCam-v5.ipa` | **Releases 附件** | 649 MB | 打好补丁的成品 IPA |
| `Tesla-4.63.5-LiveCam-v5.zip` | **Releases 附件** | 649 MB | 隔空投送用（IPA + dylib，两文件在 zip 根目录） |
| `dylib/TeslaKeychainFix.dylib` | 本仓库 | 65 KB | 预编译注入程序（arm64 iOS 17.0） |
| `dylib/hook.c` / `build.sh` | 本仓库 | — | 注入程序源码与编译脚本 |
| `tools/patch_ios_bundle.py` | 本仓库 | — | 从原版 bundle 复现全部补丁 |
| `docs/technical.md` | 本仓库 | — | 补丁原理、函数 ID、偏移表 |
| `docs/troubleshooting.md` | 本仓库 | — | 排错清单 |

> GitHub 单文件上限 100 MB，649 MB 的 IPA **只能放在 Releases 附件**里，不能提交进 git。仓库内不含任何 Tesla 二进制副本，只有补丁脚本与 65 KB 的注入程序。

---

## 四、准备工作

1. 一台 iPhone（已安装**轻松签 / ESign**，且已登录自己的 Apple ID、导入过个人证书与描述文件）
2. 一台电脑（用于下载 Release 附件、隔空投送到 iPhone）
3. 从 Releases 下载 `Tesla-4.63.5-LiveCam-v5.zip`，**隔空投送**到 iPhone，用「文件」App 解压
4. 确认 iPhone 上**已卸载**旧版 Tesla App（避免新旧签名身份的钥匙串组不通）
5. 车辆：确认哨兵模式已开启（首页行描述会显示「已启用哨兵模式」）

---

## 五、详细操作步骤（图解）

<img src="docs/images/02-signing-flow.svg" alt="签名流程" width="100%">

### 步骤 1 — 解压并把两个文件放进「文件」App

解压后应看到两个文件：`Tesla-4.63.5-LiveCam-v5.ipa` 和 `TeslaKeychainFix.dylib`。建议放在「我的 iPhone → 下载项」里方便选。

### 步骤 2 — 轻松签导入 IPA

打开轻松签 → **导入 / 签名** → 选择 `Tesla-4.63.5-LiveCam-v5.ipa`。

> ⚠️ 最容易踩的坑：确认选中的是 **v5**，不要选历史版本，更不要选 `Tesla-4.63.5-Original.ipa`（原版对照包，一个字节没改）。

### 步骤 3 — 添加注入程序（关键）

<img src="docs/images/03-esign-ui.svg" alt="轻松签设置示意" width="100%">

1. 进入**插件库 / 添加注入**
2. 选择 **Dylib 文件** → 选 `TeslaKeychainFix.dylib`
3. 目标选**主程序 Tesla**（不是扩展）
4. 「权限」页保持默认即可，**不要**导入任何 entitlements plist，也不要选「保留原包权限」

> plist 是签名时写进代码签名的权限清单，不是注入物；「添加注入」只收 Dylib / Framework。本方案用 dylib 注入绕开了免费账号拿不到 entitlements 的死结，两条路不要混用。

### 步骤 4 — 高级选项

- 点「**从描述文件填入**」，解决 Bundle ID 与描述文件 App ID 不匹配的橙色警告
- 勾「**移除未覆盖扩展**」，解决「N 个扩展没有匹配描述文件」的橙色警告（代价是 Widget / 通知扩展没了，不影响主 App）
- 证书与描述文件选自己 Apple ID 生成的那套

### 步骤 5 — 重新签名

点「开始签名 / 重新签名」，等待完成。签名会生成新的 IPA。

> 注入必须在**签名那一刻**完成；已经装好的 App 事后改不了权限或注入内容。

### 步骤 6 — 安装

先卸载旧包 → 安装新签名的 IPA → 桌面打开 Tesla App → 用**原来的中国区账号**登录一次。

### 步骤 7 — 验证

<img src="docs/images/04-verify.svg" alt="验证示意" width="100%">

- 首页出现「**实时摄像头 / 已启用哨兵模式**」行 ✅
- 强退 App 再打开，**不再要求重新登录** ✅
- 首页「手机钥匙」出现「**设置**」按钮，可设置 ✅
- 两个黄色感叹号（逾期付款 / 需要身份验证）不再出现 ✅
- 点「实时摄像头」进入 `VehicleCamerasScreen` 看画面 ✅

---

## 六、安装签名教程（三种方式对比）

| 方式 | 能否用 | 说明 |
|---|---|---|
| **轻松签 / ESign + 免费个人 Apple ID** | ✅ 推荐 | 本方案默认路径。必须注入 `TeslaKeychainFix.dylib`，否则每次重登、手机钥匙设置不了 |
| **Sideloadly + 免费 Apple ID** | ⚠️ 可用但不推荐 | 免费账号不给 App Group / NFC / Apple Pay / associated-domains；需自行解决钥匙串问题 |
| **付费开发者账号 / TrollStore（巨魔）** | ✅ 最完整 | 能保留原包完整 entitlements，钥匙串、App Group、推送全正常，可以不用注入 dylib |

### 6.1 为什么免费 ID 一定需要注入

原包 entitlements 里有：

```
keychain-access-groups = <TeamID>.com.teslamotors.TeslaApp.SharedKeychainAccess
com.apple.security.application-groups = group.com.teslamotors.TeslaApp
aps-environment = production
```

主二进制里的字符串直接印证：`%@.%@.SharedKeychainAccess`、`setUpWithAppPrefix:withBundleIdentifier:`、`Invalid access group '%1'. Make sure that you have added the access group to your app's Keychain Access Groups Entitlement.`、`-[BLEHelper retryPhoneKeyLoadAfterLockedKeychain]`、`Storing phone key in legacy keychain`。

**登录 token 和手机钥匙的 RSA 密钥都存共享钥匙串组**。免费个人证书重签时该组被剥掉 → `SecItem*` 报 `-34018` → 每次冷启动重登、手机钥匙配不了。dylib 在 constructor 里改写 `__DATA_CONST,__got` 中已绑定的 4 个 `SecItem*` 指针，把参数里的 `kSecAttrAccessGroup` 键删掉，Security.framework 回退到默认组，不需要任何 entitlement。

> 技术细节：Tesla 主程序使用 **dyld chained fixups**（无 `__la_symbol_ptr`），普通 fishhook 无效，因此采用直接改写 GOT 槽位的方式。槽位偏移由 `dyld_info -fixups` 静态解出，重签名不会变。

### 6.2 若你能用付费开发者账号 / TrollStore

可改用 `codesign` 保留原包 entitlements 的方式，不需要注入 dylib：

```bash
codesign -f -s "你的证书" --entitlements entitlements-original.plist \
  --generate-entitlement-der Payload/TeslaV4Unreal.app
```

把 `keychain-access-groups` 里的 Team ID 换成你自己的；注意不能原样套用 Tesla 自己的 Team ID。

### 6.3 两个黄色感叹号为什么点不动、忽略不了

它们不是本地通知，是**服务端下发的账户待办行**，在首页 `VehicleCTARow` 的 CTA 数组里由 `superchargerHasBalance`、`getSecureYourAccountStatus` 等状态驱动：点击走外部跳转（免费证书无 associated-domains），`canDismiss` / `dismissBanner` 的忽略状态依赖 App Group（免费账号拿不到）。本补丁直接把这 5 个横幅行从渲染数组里移除，因此不再出现，也不 affecting 其它行。

---

## 七、补丁内容速览

四个函数整体替换为 `LoadConstTrue; Ret`（不再看服务端状态）：

| 函数 | ID | 偏移 | 大小 | 作用 |
|---|---|---|---|---|
| `capableShowingWebcam` | #101747 | `0x03b88a38` | 101 B | 绕过 `!getIsCNUser` 与 `canShowWebcam` 能力位 |
| `shouldShowVehicleCameraRow` | #115031 | `0x03d78936` | 77 B | 强制显示首页摄像头行 |
| `isWebcamAvailable` | #32311 | `0x0322073d` | 34 B | CN 分支 `canUseCamera` 恒可用 |
| `canShowWebcam`（预览页） | #141923 | `0x041da581` | 170 B | 跳过 showPrompts / `hermesConnected` 门控 |

五处 `JmpFalse` → `Jmp`（让横幅行保持 null 被 `filter` 剔除）：

| 行 | `VehicleCTARow` 内偏移 |
|---|---|
| `VehicleChargingBalanceRow` | `+0x109a` |
| `DismissableSecureYourAccountPromptRow` | `+0x17cb` |
| `FinancingOverduePayment` | `+0x180d` |
| `FinancingLeaseReturnBanner` | `+0x1837` |
| `FinancingIDVerificationBanner` | `+0x1866` |

最后重算 Hermes 文件末尾 20 字节 SHA1（`sha1(file[:-20])`），否则 Hermes 校验失败。成品 bundle md5 `4306efc42e047554a87ccfbd95469e93`。

详见 [docs/technical.md](docs/technical.md)。

---

## 八、常见问题

| 现象 | 处理 |
|---|---|
| 首页没有「实时摄像头」行 | 99% 是签名时导入的不是 v5 IPA，重新导入并重签 |
| 每次打开要重新登录 / 手机钥匙设置不了 | 没注入 dylib，或注入时目标选成了扩展；重签一次 |
| 注入后闪退 | 去掉该 dylib 重签即可，IPA 本身未被改动，回退零成本 |
| 点「实时摄像头」没画面 | App 内拦截已全部拆除，检查车机 `hermes-livestream` 与云端链路，见 [docs/troubleshooting.md](docs/troubleshooting.md) |
| 提示 App ID 不匹配 / 扩展无描述文件 | 「从描述文件填入」+ 勾「移除未覆盖扩展」 |
| 装完两个感叹号还在 | 装的不是 v5；v5 已把它们移除 |

---

## 九、自制补丁

不想用现成 IPA、或 App 升级后想自己打补丁：

```bash
python3 tools/patch_ios_bundle.py main.jsbundle.orig main.jsbundle.patched
```

- 脚本会对源文件做长度与末尾 SHA1 校验，输出每个补丁位置，可复现全部 4 个函数 + 5 处跳转
- 需要重新定位偏移时，用 `hermes-dec`（`pip install hermes-dec`）的 `HBCReader` + `disassemble_function`，按 `docs/technical.md` 的方法查函数头
- 改完后把 `main.jsbundle` 写回 IPA，同步 `_CodeSignature/CodeResources` 里的哈希（可用 `codesign -f -s -` 重签自动更新）
- 注入程序源码与编译命令见 [dylib/README.md](dylib/README.md) 或 [tools/README.md](tools/README.md)

---

## 十、致谢与参考

- 参考项目：[tesla-cn-live-camera-mod](https://github.com/981773252/tesla-cn-live-camera-mod)（Android LSPosed `patched.bundle` 两处补丁思路、车机侧补丁）
- 反汇编工具：[hermes-dec](https://github.com/P1sec/hermes-dec)
- 本项目仅用于个人学习与自有设备的功能研究，详见 [DISCLAIMER.md](DISCLAIMER.md)
