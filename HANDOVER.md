# 会话交接文档 —— 四服务每日签到自动化

> 初版：2026-11-18 14:45（Asia/Shanghai）
> 修订：2026-12-07 14:52（Doubao 下线，改五服务；补「余额取最后一条 BALANCE」；新增 WorkBuddy 余额口径未结项）
> 修订：2026-12-09 10:25（Qoder 下线，改四服务；连续 9 天无 CLAIMABLE 活动，余额只减不增）
> 修订：2026-12-11 16:20（SCNet 接入，改五服务；接口只能从客户端渲染进程调用，走 CDP）
> 修订：2026-12-11 16:26（SCNet 下线，改回四服务；接入规则：必须打开客户端才能签到的服务不接入）
> 修订：2026-12-15 10:22（四个服务的积分均不再累计，计划任务 DailyCheckinAll 已停用；代码保留）
> 接手须知：先读这份，再读各目录的 README，最后才动代码。

---

## 1. 一句话现状

**2026-12-15：已全部停用。** 四个服务的积分都不再累计（领了也不涨），计划任务 `DailyCheckinAll` 已 `Disable`（Status=Disabled，Next Run=N/A）。代码、日志与文档全部保留，恢复只需重新启用任务。

停用前：四个桌面 AI 客户端的「每日签到 / 每日领额度」是**不开客户端的纯 HTTP 自动化**，由一个 Windows 计划任务 `DailyCheckinAll` 统一调度，跑完自动发汇总邮件和提醒邮件到 `181013051@qq.com`。

**接入规则（2026-12-11 定）：签到必须打开客户端才能完成的，一律不接入。** SCNet 接入当天验证后即下线（见附录 C）——它的接口只认客户端渲染进程里的请求，必须拉起客户端走 CDP，不符合纯 HTTP 的标准。

两个服务已下线、目录保留作归档：DoubaoWork（`882607f`，见**附录 A**）、Qoder CN（2026-12-09，见**附录 B**）。

| 服务 | 桌面程序 | 签到机制 | 当前状态 |
| --- | --- | --- | --- |
| WorkBuddy | `D:\Program Files\WorkBuddy` | 领 100 积分/天，有连签 | ✅ 正常（连签 69 天） |
| Trae CN | `D:\Programs\Trae CN` | 领 100 Credits/天 | ✅ 正常 |
| MiniMax Code | `D:\Program Files\MiniMax Code` | 7 天签到表，当天 400~1000 点 | ✅ 正常 |
| Loomy（讯飞） | `D:\Program Files\Loomy` | 无签到按钮，每日赠送额度自动刷新 | ✅ 正常 |

计划任务当前状态：**`Disabled`**（2026-12-15 停用；停用前为 `Ready`、`Last Result: 0`、三个触发点 `10:20 / 14:20 / 22:20`）。`run.ps1` 的 `$Jobs` 仍是上述四项（`run.ps1:30-35`），只是不再被调度。

已下线、目录保留作归档：DoubaoWork（附录 A）、Qoder CN（附录 B）、SCNet（附录 C）。

---

## 2. 目录地图

根目录：`C:\Users\Lenovo\Documents\deepseek-harness\default-workspace`

```
checkin-all/       统一执行器 + 邮件（核心，改动从这里开始）
wb-checkin/        WorkBuddy
trae-checkin/      Trae CN
mm-checkin/        MiniMax Code
loomy-checkin/     Loomy
scnet-checkin/     SCNet（已下线，不调度，仅归档）
qoder-checkin/     Qoder CN（已下线，不调度，仅归档）
doubao-checkin/    DoubaoWork（已下线，不调度，仅归档）
```

每个子目录的文件分工是固定的：

| 文件 | 作用 |
| --- | --- |
| `claim.js` | 真正的业务逻辑：取 token → 查状态 → 领取 → 复查 → 打印 `BALANCE {json}` |
| `daily.ps1` | 包装脚本，给 `checkin-all\run.ps1` 调用；负责日志、客户端兜底、退出码 |
| `token/auth/*.js` | 凭证读取与刷新（各服务不同，见第 4 节） |
| `README.md` | 该服务的接口、算法、边界、踩坑 |
| 其余 `probe*.js` / `tmp-*.js` 等 | 逆向期的一次性探测脚本，**不要删也不要改**，出问题时是唯一的考古线索 |

---

## 3. 统一执行器 `checkin-all\run.ps1`

### 调用契约

每个 `daily.ps1` 退出码：

| code | 含义 | 执行器判定 |
| --- | --- | --- |
| 0 | 已领取 / 今日已领 / 无需操作 | `OK` |
| 2 | 凭证失效，需要本人重新登录 | `FAIL` + 进 `reauth` 数组 |
| 1 | 其它错误 | `FAIL` |
| -2 | 超时被杀 | `TIMEOUT` |

> Doubao 时代曾把它的 `exit 1` 记 `WARN`；它下线后 `$Jobs` 里已无 `Tolerate` 例外，所有非 0 非 2 都是 `FAIL`。

### 三件必须记住的实现约束

1. **`run.ps1` 必须保持纯 ASCII**。计划任务用 `powershell.exe`（5.1），该版本会把 UTF-8 中文字面量解析成语法错误，脚本在解析阶段整体失败——不执行、不写日志、不发邮件，只留 `Last Result: 1`。中文只能写进 `.js`（Node 按 UTF-8 读没问题）。
2. **`Start-Process -PassThru` 在 5.1 下读不到 `ExitCode`**（有重定向输出时恒为空）。现在每个任务套一层临时 wrapper `.ps1`，wrapper 把 `$LASTEXITCODE` 写进哨兵文件，父进程读文件取值。
3. **余额只认最后一条 `BALANCE`**。`run.ps1:90-92` 用 `BALANCE\s+\{.*\}` 过滤后 `Select-Object -Last 1`。所以各 `claim.js` 里「真实领取成功后**重查余额**、再输出一条 `BALANCE`」的写法才是有效的——旧的、领取前的余额会被后一条覆盖。四个存活服务的 `claim.js` 都已按此改造；「领取后重查」在真实领取场景的验证情况见第 8 节。

### 其他机制

- `Wait-Network`：开跑前最多等 180 秒到 DNS 可用（开机补跑时网络常常还没起来）。
- 单服务 `fetch failed` / `ENOTFOUND` / `getaddrinfo` / `ETIMEDOUT` / `ECONNREFUSED` → 20 秒后重试一次。
- 结果写 `last-run.json`（UTF-8 无 BOM），字段：`at` / `overall` / `reauth[]` / `jobs[]`，每个 job 有 `Name / Exit / Elapsed / State / Tail / Balance`。
- 超时：WorkBuddy / Trae / MiniMax 各 300 秒，Loomy 180 秒。

---

## 4. 四个服务的凭证来源（最容易出问题的地方）

| 服务 | 凭证位置 | 刷新能力 | 失效表现 |
| --- | --- | --- | --- |
| WorkBuddy | `%LOCALAPPDATA%\CodeBuddyExtension\Data\Public\auth\workbuddy-desktop.info`（字段级加密，主密钥在 `~\.workbuddy\keyblob`，**Node 无法纯离线解密**） | 靠客户端启动回写；失败时 `daily.ps1` 最小化拉起客户端抓 | `exit 2` |
| Trae | `%APPDATA%\Trae CN\User\globalStorage\storage.json` 的 `iCubeAuthInfo://icube.cloudide`，用 `trae-checkin\byteCrypto.js` 离线解密 | **不能刷新**（`ExchangeToken` 恒 `20403 Token device not match`），token 7 天有效，靠客户端续期 | `exit 2` |
| MiniMax | `~\.mavis\auth\prod\cn\mcode-public\auth.json` + `auth-state.json` | `POST https://account.minimax.cn/oauth2/token`（refresh_token grant） | `invalid_grant` → `exit 2` |
| Loomy | `~\.loomy-checkin\session.json`（`login.js` 落盘） | 无 refresh token，session 约 14 天 | `exit 2` |

> Qoder（`%APPDATA%\com.qodercn.app.stable\auth.v1.dat`，Chromium v10 AES-256-GCM + DPAPI）已下线，凭证方案见附录 B。

### ⚠️ MiniMax 的刷新纪律（血泪教训，不能改）

2026-11-09 我在客户端运行时自己用 refreshToken 刷新，结果 `400 invalid_grant: this refresh token can no longer be used`，导致客户端被强制登出、`auth.json` 被清空。现在的规矩写死在 `mm-checkin\mm-auth.js`：

1. 刷新成功后**立刻**把 accessToken/refreshToken/expiresAtMs 写回 `auth.json`（generation+1）与 `auth-state.json`。
2. **客户端在运行时绝不自己刷新**（用 `tasklist /FI "IMAGENAME eq MiniMax Code.exe"` 判断），只轮询文件等客户端回写。
3. 只有「客户端没跑 + 剩余 < 2 分钟」才刷新；遇到 `invalid_grant` 直接 `exit 2` 报「需要重登」，不重试。

---

## 5. 各服务的接口要点（详细见各自 README）

### WorkBuddy
- 签到：`POST https://www.workbuddy.cn/v2/billing/meter/checkin-activity-status` / `daily-checkin`，body `{}`
- 头：`Authorization: Bearer <accessToken>`、`X-User-Id`、可选 `X-Device-Token`（TuringShield）
- 码：`0` 成功 / `1001`、`10001` 已签到（2026-12-09 实测 `daily-checkin` 返回 `10001 今天已签到，请明天再来`）/ `1002` 无资格 / `1003` 活动结束
- 余额：`POST /billing/meter/get-user-resource-summary` → `Packages[].CycleRemainCapacity` 求和，**必须带 UA + `Accept-Language: zh`**，否则 `10085 请求不合法`
- 口径未结项：2026-12-07 服务端返回 3346、客户端显示 3446，差 100，见第 8 节

### Trae CN
- 签到：`POST https://api.trae.cn/trae/api/v2/ug/checkin_credits/status` / `claim`，body `{"req_source":1}`
- 头：`Authorization: Cloud-IDE-JWT <token>` + `x-device-id` 等设备头
- **坑**：`~\.trae-cn\trae-jwt-token`（925 字节明文 JWT）**不被 ug 接口接受**，恒 `1001 未认证`；必须用 `storage.json` 里解密出的真实 token（1004 字符）
- 余额：`POST /trae/api/v2/pay/ide_user_ent_usage` → `total_balance`
- 有效期：每笔签到 100 单独成 entitlement，grant+31 天到期；每月登录 500 到当月最后一天 23:59:59

### MiniMax Code
- 状态：`GET https://agent.minimax.cn/minimax-cloud/api/v1/signin/status`
- 领取：`POST /minimax-cloud/api/v1/signin/claim`，body `{}`
- 签名（两个都要）：`x-signature = md5(ts + 'I*7Cf%WZ#S&%1RlZJ&C2' + body)`；`yy = md5(encodeURIComponent(url含query) + '_' + bodyJson + md5(String(ms)) + 'ooui')`
- 余额：`GET /minimax-cloud/api/v1/credit/details?page_size=100` → `details[].remaining_amount` 求和（**必须 page_size=100**，默认只回 20 条）
- 有效期：`credit_type 1`（M Plan 套餐）到期 2027-10-28；`credit_type 2`（签到/活动）逐笔约 30 天

### Loomy
- 登录：`https://account.xfinfr.com`，HMAC-SHA1 签名（见 `loomy-checkin\sign.js`）
- 每日额度：`POST https://loomyad.xunfei.cn/api/v1/points/first-login`，body `{}`（幂等，`alreadyProcessed`）
- **没有签到按钮/接口**：`/points/sign-in`、`/checkin`、`/daily` 等全部 404。每日收益 = 每日赠送额度（`dailyQuota` 5000）+ 新手任务自动入账
- 余额：`GET /api/v1/points/balance` → `availableBalance`（= `balance` 永久 + `dailyBalance` 每日）
- 有效期：永久部分不过期；每日 5000 当天有效，按 `dailyCycleDate` 分桶，不结转


---

## 6. 邮件通知

- `checkin-all\mail.js`：纯 Node 标准库 SMTP 客户端（隐式 TLS + AUTH LOGIN），无第三方依赖。支持 `--test` / `--probe` / `--dry` / `--state`。
- `checkin-all\mail.json`：163 凭据（`hejian0625@163.com` + 授权码），ACL 已收紧；无凭据时 `exit 3` 静默跳过。
- 主题：正常 `✅ 签到全部正常 · 时间 · 4/4`；有异常 `⚠️ 签到有异常`；有 `exit 2` 时 `🔐 需要重新登录 · <服务名> · 时间`，且正文顶部多一块黄底提示（含失效原因 + 恢复命令）。
- 正文表格五列：服务 / 状态 / 退出码 / 耗时 / 剩余额度，每行下面附该服务最后几行日志。
- **剩余额度取的是真实余额，不是累计获得**。历史上错用过 `total_credits`（WorkBuddy 显示 4800，真实 3040.64），已修正。

---

## 7. 排障顺序

1. 看 `checkin-all\logs\YYYY-MM-DD.log` —— 有没有这次运行的日志。**如果当天文件根本不存在，说明 `run.ps1` 解析失败**（多半是混进了中文，见第 3 节）。
2. `schtasks /Query /TN DailyCheckinAll /V /FO LIST | Select-String 'Last Result'` —— `1` 表示脚本异常退出，`0` 表示正常。
3. 看 `checkin-all\last-run.json` 的 `jobs[]`，找到 `State != OK` 的那个。
4. 进对应服务目录的 `logs\` 看细节，或手动 `.\daily.ps1` 复现。
5. 邮件没收到但日志显示 `mail: sent` → 查 QQ 邮箱垃圾箱 / 163 发信频率限制。

---

## 8. 交接时仍挂着的事

### WorkBuddy 余额口径差 100（未结项，2026-12-07）

- 现象：邮件/`last-run.json` 里 WorkBuddy 余额与客户端界面差 100（当天脚本 3346、客户端 3446）。
- 已确认的服务端事实：`get-user-resource-summary` 的明细为
  `TCACA_code_007_nzdH5h4Nl0 CycleTotalCapacity=2846 CycleRemainCapacity=2846 TotalCount=35`
  `TCACA_code_008_cfWoLwvjU4 CycleTotalCapacity=500 CycleRemainCapacity=500 TotalCount=1`
  合计 3346，`data.TotalCredits=3346`，`CreditGroups` 为 plan_base 500 / benefit 2846 / 其余 0。
- 时间线：2026-12-07 10:20、10:29 两次调用该接口都返回 **3446**；14:20 起变成 **3346**；14:48:54–14:49:46 连续 8 次采样全部稳定 3346。服务端余额在当天上午之后掉过 100。
- 现有取数方式（`Packages[].CycleRemainCapacity` 求和）与该接口自报的 `TotalCredits` 一致，**不是脚本读错**。
- 未做的一步：抓客户端自己调的余额接口，确认它 3446 的构成（可能是另一个字段或含未入包的赠送额）。方向是复用 `wb-checkin` 的 CDP 思路（`grab-token` 一套，9222 端口）录一次请求，**不要凭猜改口径**。
- 2026-12-09 10:20 实测余额 3328（连签 69 天），仍未与客户端核对。
- 2026-12-09 10:26~10:34 之间，`checkin-activity-status` 曾短暂返回 `streak_days=0`、`total_credits=0`，约 8 分钟后自行恢复为 69 / 6900；期间余额始终 3328，当天 08:54 的 `+100` 已到账。属于服务端短时数据抖动，不是签到失效。同窗口 `daily-checkin` 返回 HTTP 400 + `{"code":10001,"msg":"今天已签到，请明天再来"}`，故 `claim.js` 已同时兼容 `1001` 与 `10001`。

### 领取后重查余额的真实验证

见第 3 节第 3 条：四个 `claim.js` 的「领取后重查」在真实领取路径上的验证仍不完整，首次真实领取后要核对 `last-run.json` 的 `Balance` 与客户端是否一致。

### 凭证续期

Trae（7 天）、Loomy（14 天）都没有可用的 refresh 接口，到期后必须人工处理一次。邮件已经会提示（`🔐 需要重新登录`），但**没有自动化恢复**——如果要做，方向是「检测到 exit 2 时自动拉起对应客户端，等 token 回写后再跑一次」（`daily.ps1` 里已有雏形，靠 `-WindowStyle Minimized`）。

### 积分有效期（2026-12-07 实测）

- Trae：每笔签到 100 单独 31 天到期，最早 12-08 就有一笔；每月 500 到 12-31。
- MiniMax：套餐 2000 到 2027-10-28；签到积分逐笔约 30 天，滚动到期。
- WorkBuddy：接口无到期字段；跨月未清零；活动期 2026-09-30 ~ 2026-12-31，之后规则待 2027-01-01 首跑观察。
- Loomy：永久部分不过期；每日 5000 当天有效。

---

## 9. 常用命令速查

```powershell
# 跑全部（不发信）
cd C:\Users\Lenovo\Documents\deepseek-harness\default-workspace\checkin-all
.\run.ps1 -NoMail

# 只跑某几个
.\run.ps1 -Only MiniMax,Loomy

# 只看表格
.\run.ps1 -Status

# 手动触发计划任务并看结果
schtasks /Run /TN 'DailyCheckinAll'
schtasks /Query /TN 'DailyCheckinAll' /V /FO LIST | Select-String 'Last Result'

# Loomy 重新登录（session 到期时）
cd ..\loomy-checkin
D:\nodejs\node.exe login.js send 13822190625
D:\nodejs\node.exe login.js verify 13822190625 <6位码> <MSGID>


# 改完 run.ps1 的两步验证（必做）
$b=[System.IO.File]::ReadAllBytes('run.ps1'); "nonAscii=$(@($b | Where-Object { $_ -gt 127 }).Count)"   # 必须 0
powershell.exe -NoProfile -ExecutionPolicy Bypass -File 'run.ps1' -Only WorkBuddy -NoMail
```

---

## 10. 账号与关键标识

| 项 | 值 |
| --- | --- |
| Windows 账户 | `DESKTOP-SN83EBA\Lenovo` |
| Node | `D:\nodejs\node.exe`（v24.20.0） |
| Trae userId | `1141714038826508` |
| MiniMax realUserID | `343189884558561281` |
| Loomy userid | `261111092522799027` |
| WorkBuddy uid | `15d07d30-93b6-4bd4-9761-1879863917a6` |

---

## 附录 A：DoubaoWork（已下线，2026-12）

2026-12-07 的提交 `882607f` 把 Doubao 从 `run.ps1` 的 `$Jobs` 里移除，原因：服务端接口恒报 `710010702`，客户端手动签到同样失败，自动化没有可操作空间。`doubao-checkin` 目录与代码全部保留，不删、不再调度。

- 状态：`POST https://www.doubao.com/alice/ug/campaign/v3/detail/`，body `{"campaign_group_code":"pc_incentive_task_mvp_v3"}`
- 签到：`POST /alice/ug/campaign/landing/checkin`，body `{"scene":"pc_incentive_task_mvp_v3"}` → 恒 `710010702`
- 参数组必须是 `work_desktop`（`aid=497858&web_platform=work_desktop&doubao_pc_version=5.74.35&version_code=20800&...`），加 `Agw-Js-Conv: str` 头，UA 后缀 `SamanthaDoubaoWork/2.31.10`
- **不需要 `a_bogus`**（读接口不带签名也 200）
- 凭证：`~\.doubao-checkin\cookies.json`（29 条 doubao.com cookie，由 `grab-cookies.js` 通过 CDP 导出），无刷新能力，过期需重抓
- 已知结论：该账号本周期 25 天签到额度已用完（`quota/records` 拉全量确认），且服务端接口对任何人报错。**不是我们构造的问题**。
- 账号标识：Doubao user_id `3930094726810905`
- 若将来要恢复：把 `$Jobs` 里那行加回去，并把 `Tolerate = @(1)` 一并恢复，否则服务端报错会直接算 `FAIL`。

---

## 附录 B：Qoder CN（已下线，2026-12-09）

### 下线依据

Qoder 的「每日签到」本质是活动制：`GET /sash/api/v1/me/campaigns` 里找 `claimStatus=CLAIMABLE` 且 `actionType=CLAIM_BENEFIT` 的活动，再 `POST /sash/api/v1/me/campaigns/{campaignId}/claim`。2026-12-01 至 12-09 每次运行都是 `nothing to claim today`（每天 2~3 次，日志可查），期间余额只减不增：

```
12-01 1485 → 12-02 1485 → 12-03 1400 → 12-04 1400 → 12-05 1300
12-06 1300 → 12-07 1200 → 12-08 1100 → 12-09 1000
```

2026-12-09 实测活动列表只剩两个，且都不是可领取的每日签到：

```
act-20261203-279  CLAIMED  VIEW_DETAILS  「领 200 Flova 创作积分」   endAt 2026-12-22
act-20261130-824  CLAIMED  VIEW_DETAILS  「新客首月低至 5 折」       endAt 2026-12-31
```

结论：Qoder 侧的每日发放活动已停（或本账号不再有资格），继续跑只会每天报 `nothing to claim` 并占 2 秒，故从 `$Jobs` 移除，`qoder-checkin` 目录保留。

### 接口与凭证（留档）

- 活动：`GET https://openapi.qoder.com.cn/sash/api/v1/me/campaigns`，**必须带 `Cosy-ClientType: 10`**，否则静默返回空列表
- 领取：`POST /sash/api/v1/me/campaigns/{campaignId}/claim`（用 **uuid campaignId**，不是 campaignKey）
- 头：`Authorization: Bearer <token>`、`Cosy-MachineId`、`Cosy-MachineToken`（`D:\Program Files\Qoder CN\resources\umid\runtime-info.exe`）、`Cosy-MachineType`、`Cosy-MachineCode`、`Cosy-Version: 0.5.6`
- 余额：`GET /sash/api/v2/me/usage` → `userQuota.remaining + addOnQuota.remaining`；`expiresAt=253402214400000`（9999-12-31），额度本身不过期
- 凭证：`%APPDATA%\com.qodercn.app.stable\auth.v1.dat`，Chromium v10 AES-256-GCM，DPAPI 解 `Local State` 的 `os_crypt.encrypted_key`；无 refresh 接口，靠客户端续期
- 账号：Qoder userId `01a0ace3-515c-7776-b5ba-1d995fd51f66`

### 恢复条件

等到 `/sash/api/v1/me/campaigns` 重新出现 `claimStatus=CLAIMABLE` + `actionType=CLAIM_BENEFIT` 的活动，再把 `$Jobs` 里那行加回去即可（`daily.ps1`、`claim.js` 都没删）。临时探测命令：

```powershell
cd ..\qoder-checkin
node claim.js --status
```

---

## 附录 C：SCNet（计算服务，已下线，2026-12-11）

### 下线依据

接入当天（2026-12-11）即下线，原因是**签到必须打开客户端才能完成**，不符合「纯 HTTP 自动化」的接入标准：

- `www.scnet.cn/acx/*` 接口拒绝 Node/curl 直连，无论怎么带 `Token` 头都回 `401 用户未登录`。
  HTTP/1.1、HTTP/2、完整浏览器 UA、`sec-ch-ua*`、`Origin/Referer`、`Sec-Fetch-*`、header 大小写、`token`/`Token` 两种写法全部试过，无效。
- 唯一可行路径是客户端渲染进程里的 `fetch`：`scnet.cmd attach` 取 CDP 端点 → `Runtime.evaluate`。
  这意味着每次签到都要拉起 `计算服务.exe`，和「不开客户端」的目标冲突。
- 实测证据（接入当天的真实运行）：

```
16:22:14 --- SCNet (www.scnet.cn)
16:22:29     OK exit=0 15s :: BALANCE {"service":"SCNet","remaining":129267246,"capacity":130000000,...
```

功能本身是通的（每日 3000 万 `SCNet-Max` Tokens，7 天有效；余额 `129,267,246 / 130,000,000`），
下线的唯一理由是不符合接入规则。

### 归档内容（`scnet-checkin\`）

- `claim.js`：CDP 渲染端 fetch，活动查询/领取/余额统计，输出 `BALANCE {json}`
- `daily.ps1`：拉起客户端、`attach`/`detach`、日志与退出码（纯 ASCII）
- `README.md`：接口、余额口径、踩坑记录

### 接口与凭证（留档）

- 活动：`POST /acx/operation/market/activity/published/list`（`activityType=clientActivity`、`status=enable`）
  - `8pL1aTrZ`「客户端每日领取Token活动」：每天 3000 万 `SCNet-Max` Tokens，领取后 7 天有效，12-08 ~ 12-31
  - `wfdR9TsM`「客户端双十一活动」：一次性 `GLM-5.3-Flash` 1 亿 Tokens，11-06 ~ 12-31
- 状态：`POST /acx/market/coupon/redeem-status`，body `{"activityCodeList":[...],"activityCode":"<第一个>"}`；已领 = `status === 20`
- 领取：`POST /acx/market/coupon/claim-and-redeem`，body `{"activityCode":"..."}`；已领错误码 `MARKET030037`（“您已试用过此商品”）
- 余额：`GET /acx/user/customer/group/curuser-group-list?start=0&limit=9999` 取 `isGroupLeader=Leader` 的 `accountId`，
  再 `POST /acx/charge/account/llmapi/resource/list/statistics`，body `{"accountId":"..."}`；有效资源包 `list[].balance` 求和
- 凭证：`%APPDATA%\scnet-client\config.json` 的 `accessToken`（JWT，payload `expireTime` 毫秒），7 天有效，无 refresh 接口
- 账号：`ac8n2rjh16`（userId `12616005590`），团队 accountId `2122864865860616193`（Leader）

### 恢复条件

除非官方提供纯 HTTP 的签到/领券接口（不依赖客户端登录态注入），否则不要恢复。
若要临时手动领取，直接打开客户端在活动页领取即可。
