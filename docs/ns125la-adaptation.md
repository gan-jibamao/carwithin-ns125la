# 新大洲本田 NS125LA（5 寸 TFT）适配记录

日期：2026-12-01 · 基线：CarWithin 1.0.6（18） · 状态：编译通过，实车待验

## 适用车型

- 2025/2026 款 **NS125LA ABS 版**：5 寸 TFT 彩屏，亿连 CarbitLink / EasyConnection（PXC + RV）。
- **CBS 版是普通液晶仪表，没有视频通道，不适用。**
- 同族（NS150LA / NS150GX）理论同协议，未验证。

## 车机侧事实（来自 `zs1211/ns125la-carwith` 文档 + 实车抓包）

| 项 | 值 |
|---|---|
| 热点 | `DIRECT-LA-xxxxxx` / `12345678`，车机为 Group Owner |
| 网关 | `192.168.13.1` |
| 发现 | mDNS `_EasyConn._tcp.` → 10930 |
| 预握手 | 10930 `0x70000010` + `{"phoneType":"Android","packageName":"com.sundirohonda.app"}` → `0x70000011 {"status":true}` |
| 反向端口 | 10922 控制×2（0x00010000 / 0x00020000）、10921 媒体、10920 视频 |
| 身份 | `0x00010010` → `0x00010011`，含 `package`、`pubkey`(X.509)、`encryptedHUID`(RSA/ECB/PKCS1) |
| 附加 | `0x00010040` → `0x00010041` 空包 |
| 媒体配置 | `0x0010` 800×480 @30，请求 `encoder=2`、`wantFps=0`、bitRate 4194304 → 回 `0x0011`，**编码字段回 3（MediaCodec），fps 按 24** |
| 切前台 | 回完 `0x0011` 后在 10922 **P2C 通道推 `0x000201D0` SWITCH_FRONT**，车机才开始拉帧 |
| 开流 | `0x0070` → `0x0071`；`0x0072` 逐帧拉取 |
| 帧格式 | `[4B len = 帧长][H.264 Annex-B]`（NormalMode，无时间戳；MovieMode 才有 8B 尾巴） |

## 代码映射

| 差异点 | 位置 | 实现 |
|---|---|---|
| 车型枚举/标题/尺寸/网关 | `App/MotorcycleProfile.swift` | `case sundiroNS125LA`，800×480，`192.168.13.1` |
| 菜单与持久化 | `App/ReceiverViewController.swift` | rawValue 追加为 27，`menuOrder` 插在春风后，品牌组「本田」 |
| 协议差异开关 | `App/CfmotoOutput.swift` | `PxcProfileOptions`：包名 / phoneOs / 指纹 / 帧尾时间戳 / 扩展位 / 0x10040 应答 |
| 探测包名 | `App/PxcConnection.swift` `probe()` | `options.clientPackage` 优先于已发现包名 |
| 身份包名 | 同上 `clientInfo()` | `package` 与 `phoneOs` 跟 Profile |
| 0x10040 | 同上 `control()` | 回 `0x10041` 空包，旧 Profile 不回 |
| 帧封装 | 同上 `sendH264()` | 本田追加 8 字节毫秒时间戳，长度字段 +8 |
| 媒体回包 | 同上 `media()` | 第 9 字节仅在 `supportExtendProtocol != 0` 时附加 |

旧 Profile（春风 5/6.2、700MT 等 13 个）全部走 `PxcProfileOptions.standard`，字节级行为不变。

## 实车首轮日志（2026-12-01 02:21，iPhone 14 Pro + NS125LA）

结论：MFi 身份、CarPlay 本机会话、10930 探测、10922 身份、`0x10040` 应答、10921 配置与开流**全部通过**；
卡在**没有 `0x0072` 逐帧请求** —— 参考实现回完配置后会补发 `0x000201D0 SWITCH_FRONT` 把仪表切到镜像页，
CarWithin 首版没有这一步。同时确认请求里 `encoder=2`、`wantFps=0`，参考实现固定回 3 / 按 24fps 编。

修复：`PxcProfileOptions` 增加 `sendsSwitchFront`、`encoderOverride`、`fallbackFPS`；
`PxcConnection` 记录 10922 上收到 `0x00020000` 的 P2C 通道，在配置回包后补发 SWITCH_FRONT。

## 实车验收日志检查点

1. `EasyConn mDNS：192.168.13.1:10930，com.sundirohonda.app`
2. `探测#1 ← 0x70000011 {"status":true}`
3. `★ 仪表自报身份 {"sdkVersion":"1.0.13.3",...,"HUID":"..."}`
4. `→ 已回 0x00010041`
5. `媒体配置 command=16` → `回 17（800×480）`
6. `仪表要求开流，已回 113`
7. `第 1 帧 N 字节 已送` 且仪表出图

失败定位：1 失败 → 热点/IP/本地网络权限；2 失败 → 包名被拒；3 后断 → RSA 身份；4 缺失 → 卡在等 DataStart；7 后黑屏 → 帧封装/时间戳。

## 已知风险

- 仪表是否接受 2048-bit RSA 公钥（官方实现用 1024-bit）未验证。
- `phoneOs` 上报 `Android`、指纹 `1.0.0` 为对齐官方 App 的值，未经独立验证。
- iOS 无法使用 Wi-Fi Direct，只能手动加入车机 SoftAP；热点无外网时本地访问依赖路由表，未在实机确认。
- 官方 App 常驻会占用 10920–10922；iOS 侧无该冲突，但同一 Wi-Fi 上其他设备可能抢占。
