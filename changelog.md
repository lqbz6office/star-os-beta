## 4.0.0-beta.3 (versionCode 63)

### 配套应用改为「刷入时安装」，不再等开机
- AI识屏 → 天才助手 → xws → 数据中心 → SystemPlus(4100/5100) 在 Magisk 应用里刷入模块时由 `customize.sh` 直接 `pm install`
- 签名冲突时自动覆盖进模块 `system` 对应路径（重启生效）
- 只有 Recovery/ATB 没有 pm、或刷入期部分失败（无 `payload_installed_400` 标记）时才开机兜底
- 手表桌面仍在开机后最后安装并设为默认 HOME；设置 APK 仍是刷入时先装、开机补装
- 资源包未变，沿用 beta.2 的 `star_os_assets-4.0.0-beta.2.zip`（sha256 `f5bf6986…`）

## 4.0.0-beta.2 (versionCode 62)

### 设置闪退修复 + Star 定制设置（自己改，不是照搬 Nature）
- 以原版 `settings.apk.1` 为底重新改：**保留原厂平台签名块、不再重签**（上次闪退的根因就是用 Star 证书重签，丢了平台证书 + 私有 API 权限）
- 关于页「CaremeOS」→「Star OS」；版本号改读 Star 专属属性 `ro.staros.version.display=Star OS 4.0.0`，静态版本串改 `StarOS 4.0.0`；不加 Nature 的「自然版本 / ADB / 自检」行
- 移除 `persist.natureos.version`；设置安装失败时自动把 Star 设置覆盖进模块 `system` 对应路径（重启生效、可逆）

### 预置应用更新（先配套，后桌面）
- 天才助手 **1.9.50**（`com.xtc.vassistant`，替换旧侧边栏 1.8.50）
- 手表桌面 **14.6.00 Ver8**（`com.xtc.i3launcher`，替换 Ver7.3）
- 新增小天才服务 **xws 11.3.16**（`com.xtc.xws`）
- 新增数据中心 **13.1.03**（`com.xtc.datacenter`）
- SystemPlus **3.1**：4100 / 5100 分版（`model.conf` 的 `MODEL=w5` 选 5100，默认 4100）
- 负载完成标记改为 `payload_done_400`，覆盖升级后会自动重装新一批应用

### 下载镜像提速（解决原镜像太慢）
- 资源包主地址改为自建边缘网关 `staros.lqbz.dpdns.org/rel/...`（CF 缓存 + Range 续传），备用域 `xgj236.dev`，GitHub 代理只作兜底
- App 更新清单/公告优先走自建网关，jsDelivr / gh-proxy / ghfast 依次降级
- APK 下载链接增加 `xgj236.dev` 与 GitHub Release 直连兜底

## 4.0.0-beta.1 (versionCode 61)

### 液态玻璃 UI 重做
- 新增零依赖设计系统 Liquid：液态极光背景、玻璃卡片、镜面胶囊按钮、按压回弹、分段 Tab、内嵌玻璃输入框；全部静态渐变，不跑实时模糊/折射，适配 W4100
- 主界面、插件中心、Pro 开通页、实验室、Beta、应用、扩展、桌面增强、小优化、分区镜像页统一换新
- 主界面新增「自定义 ›」入口

### Pro 开通 / 续费独立页
- 从插件中心拆出为独立 ProActivity：设备码、三档切换、授权码激活/续费、公开索引台账校验
- 页面只做开通/续费，不展示权益介绍、不新增任何确认步骤；旧 Pro 入口与「去激活 Pro+」统一跳转独立页

### Dock 栏与灵动岛重做
- Dock：底部液态玻璃水珠把手，可拖动换边并记住；点按/上滑呼出；2 列最多 12 个应用可滚动；长按移除；设置页支持 ↑/↓ 排序
- 灵动岛：活动优先级 音乐 > 充电 > 电量/时间 > 空闲；点按弹簧变形成展开卡片，5 秒无操作自动收回；常态不拦截触摸
- 音乐监听改为通知使用权 + MediaSession 事件驱动，未授权时低频 root 轮询兜底；前台 MIN 通道保活，支持配置变化重建

### 自定义脚本（应用内）
- 新增「自定义脚本」页：性能调度四档（省电/均衡/性能/极速）一键切换并显示当前档位
- 内置 8 个脚本随模块同步到 内部存储/StarOS/custom/（调度四档、WiFi ADB 开关、动画缩放、清理后台、调度/频率信息）；自己的 .sh 放进去也会出现在列表里，点一下以 root 运行并显示输出

### 设置 APK（Nature 移植 Star 版）与 caremeos5 宣传图
- 模块 apk/StarSettings.apk：作者署名改为 Star / 星鲸 / Star OS Team 4.0，重签为 Star OS 证书；「关于」页版本读取 persist.natureos.version=Star OS 4.0.0
- 刷入时 Magisk 内先试装一次，开机后 service.sh 自动补装（签名冲突需核心破解生效；不会强行覆盖系统分区）
- caremeos5/bg_care_me.png 换新：4K 液态玻璃主视觉 + 「Star OS 4.0 一个系统优化模块」

### 提示
- 设置 APK 覆盖原厂设置需核心破解生效；首次刷入建议重启一次
- 本版为内测，Dock/灵动岛/设置替换请先备份

## 3.3.0-beta.14 (versionCode 60)

### 远程激活权益（按设备码，不走激活码）
- 星云后台新增「远程激活权益」：设备码 + 等级（Pro / Pro+ / 终身）+ 到期日 → 下发 `cmd=activate` 到 `star-os-inbox/cmd/<sha256(设备码)[:16]>.json`
- 手表「小优化」远程指令轮询收到 `activate` 后弹窗确认 → 同意即写入本地授权（`staros_pro` + `pro.conf`，`cdk` 记 `REMOTE<id>`，`remote=1`）
- 远程授权**跳过公开索引台账复核**（实验室横幅显示"管理员远程授权 · 有效期至 …"），到期由模块按 `expiry` 自动归零
- **激活码（CDK）路径原样保留**，两套并存

## 3.3.0-beta.13 (versionCode 59)

### 主题店
- **原子投放**：主题包先拷到临时目录、校验 `config.json` 再整体换上去，失败回滚；表盘 `.cl` 与三张预览图也先 `.tmp` 后 `mv`
- **本地主题安装**：入口改名「本地主题安装(.star / .nature)」，`/sdcard/StarOS/face/` 支持 `.star` / `.sosp` / `.nature` / `.zip`
- **兼容 Nature 主题包**：`.nature`（7z）自动解包；含 `pack/` 按我们的包处理，Nature 版式入库 `nature/<名>`，可 `nature apply / restore`（重启生效，先备份）
- **软刷新**：投放后除 dialstore 广播外，再 `setprop persist.sys.themeversion 0`，让系统主题服务重新扫描

### 其它
- 模块 `tools/7za`（解 `.nature` 用）
- `XpInit` 的 XP 接口 import 修正为 `callbacks.XC_LoadPackage`

## 3.3.0-beta.12 (versionCode 57) · 全局应用打开动画

**彻底不走 Xposed 了** —— 按参考模块（全局iOS动画）的方式，直接把编译好的
`res/anim/*.xml` 追加进 `framework-res.apk`，再用 Magisk 挂载替换。

替换的 7 个资源（BBK 这套 ROM 真正在用的是 `bbk_*`）：

```
activity_open_enter / exit
bbk_activity_open_enter / exit
task_open_enter / exit
bbk_task_open_exit
```

动画：淡入 0→1 120ms + 缩放 0.88→1 200ms（decelerate），退出 1→0.94 160ms。
**所有应用、所有设备生效，不依赖 XP 框架。**

### 安全网

- 自检里加了 framework-res 体积校验（<3MB 不挂载）
- 原有「连续 3 次开机未成功 → 自动禁用模块」仍然有效
- 原文件在 /system 里没动，卸载模块即恢复

## 3.3.0-beta.11 (versionCode 56) · 注入自查

**EdXposed 的开关不在管理器 UI 里,而在 conf 文件里,且系统应用常被漏写。**
这版安装时会把本模块补进 `conf/enabled_modules.list` 与 `conf/modules.list`。

**新增一行注入日志**,每进程一条:

```
StarOS-XP 注入包=android 进程=system_server …
```

排查顺序:如果这行里没有 `android`,说明框架没把模块加载进系统框架,
再多钩子改动都是空的。

## 3.3.0-beta.10 (versionCode 55) · 桌面回到 14.6.00

- 撤掉内置的 14.6.55，桌面恢复用资源包里的 **14.6.00**
- 在线版回到 449KB（不再带 67MB 桌面）
- 动画部分代码不变（修复仍在 beta.9 的基础上）

⚠ 设备上若已装了 14.6.55，这版会尝试降级安装；签名不一致时会改走系统覆盖，重启生效。

## 3.3.0-beta.9 (versionCode 54) · 压制窗口动画样式

"还是右侧平面滑入"说明真正在播的是应用自带的 `windowAnimations` 样式,
它优先于我们塞进 `lp.animation` 的那个。

- 替换 animation 时顺手把 `lp.windowAnimations` 置 0
- apply 分支多打一行:`apply transit=… windowAnimations=…`

## 3.3.0-beta.8 (versionCode 53) · 任务级动画

上一版动画生效了,但显示的是系统默认"从右侧平面滑入"—— 说明只改到了窗口层,
任务层的 `AppWindowAnimator.setAnimation` 把动画盖回去了。

- 新增钩 `com.android.server.wm.AppWindowAnimator#setAnimation`,
  在「进入 + 打开类转场」(6/8/10)时把它换成缩放展开那套
- logcat 会多打一行 `任务动画替换 transit=…`

## 3.3.0-beta.7 (versionCode 52) · 修转场常量

**动画"变回原版"的根因:我把 `TRANSIT_TASK_OPEN` 写成了 7。**
8.1 里 7 是 `TRANSIT_ACTIVITY_CLOSE`,8 才是 `TASK_OPEN` —— 于是既漏掉了
最常用的打开转场,又会去动关闭转场。

- 常量改为 6 / 8 / 10(ACTIVITY_OPEN / TASK_OPEN / TASK_TO_FRONT)
- 命中时写 logcat:`StarOS-Anim 命中 transit=… enter=… apply=…`(前 20 次)
- 查:`su -c 'logcat -d -s StarOS-Anim'`

桌面仍内置 14.6.55。

## 3.3.0-beta.6 (versionCode 51) · 内置新桌面 14.6.55

**桌面换成 Z12 桌面 14.6.55**（`com.xtc.i3launcher` 946550，67MB，随模块走）。

- 放在模块 `extras/i3launcher_14655.apk`，开机安装时**优先用它**，没有再退回资源包里的 14.6.00
- 撞签名冲突仍走「系统覆盖」兜底：覆盖到原桌面在 /system 下的真实路径，重启生效
- 装完会校验并设置默认 HOME

在线版因此从 445KB 涨到 67MB（桌面本体在里面），资源包不变（`22146d65`）。

## 3.3.0-beta.5 (versionCode 50) · 修 scale=0 + EdXposed 诊断

**诊断结果:window_animation_scale = 0** —— 系统把转场关着，钩子再对也看不见。

- 开机时把三个缩放值里的 0 改回 1，并写 `/data/adb/star_os/anim_fix.log` 记录前后值
- 开机 45 秒后再补一次（部分系统会把值写回去）
- 扩展页新增 **修正动画缩放**：立刻生效，不用重启
- 诊断新增 EdXposed 线索：管理器 shared_prefs 列表、enabled_modules.xml、/data/adb/edxp 目录

## 3.3.0-beta.4 (versionCode 49) · 动画诊断

**测试反馈"没有动画,点完 0.5 秒直接进去了"** —— 这版专门加诊断，一次定位：

- 开机时检查 `window_animation_scale` / `transition_animation_scale`，
  为 **0** 就改回 1（缩放为 0 时任何转场都不会播）
- 扩展页「应用打开动画」卡新增 **诊断** 按钮：显示
  框架类型 / 两个缩放值 / LSPosed 里模块是否 enabled / 作用域列表 /
  `modules.log` 里 `StarOS-Anim` 最后三行
- 结果同时写到 `/sdcard/StarOS/xp/anim_diag.txt`，方便整段发回来

## 3.3.0-beta.3 (versionCode 48) · 缩放展开动画 + 自激活 XP

**动画换成"卡片展开"那种。** 按用户提供的录屏逐帧量出来：卡片从 0.88 倍展开到全屏，
200ms decelerate_quart，同时 120ms 淡入。之前那版抄 QZ 的"淡入+上浮 1.1%"太轻。

**刷入后自动启用 XP。** 安装脚本会探测 LSPosed / EdXposed：

- 检测到 LSPosed：留一个待启用标记，首次打开 StarOS 自动改
  `modules_config.db`（先复制到临时目录、校验表结构、改完再校验、最后才写回，任一步失败原样放弃）
- 扩展页新增「应用打开动画」卡片：显示框架类型 + 「自动启用(实验)」+「打开管理器」

**改完必须重启一次** —— LSPosed 只在开机读配置。

## 3.3.0-beta.1 (versionCode 46) · 应用打开动画

**换掉系统默认的「打开应用」动画。** 参数取自 QZ 桌面的 `task_open_enter`：

- 淡入 0 → 1，167ms，decelerate_quart
- 上移 1.1% → 0，417ms，decelerate_quint
- 只作用于「进入」方向的打开类转场，其它转场保持原样

实现方式：内置「星桥 XP」钩 system_server 的 `AppTransition`，**不改 framework-res**，
可随时关掉，不存在改坏资源包开不了机的问题。

### 怎么启用（重要）

刷入后要在 LSPosed 里给「星桥 XP」勾上作用域 **系统框架**，然后重启一次。
只勾微聊的话动画不会生效（钩子在 system_server 里）。

### 不生效怎么查

LSPosed 日志里搜 `StarOS-Anim`：正常会打「已安装，钩子数 N」；
如果打「AppTransition 不存在」，说明这个 ROM 的类名不同，把日志发我。

# Star OS Beta 更新日志

> 内测通道。正式版日志在 star-os-assets 仓库的 changelog.md。

## 3.1.1-beta.4 (versionCode 41) · 一键云控

**一个按钮，点完等于跑完一整套。** 「小优化」顶部新增主按钮：

1. 把开关表里所有 switchId 写成 1（每条写后读回核对，对不上就 insert）
2. 依次触发 6 条同步链路（应用 / 流量 / 耗电 / 行为 / WiFi / 日志）
3. 汇总：`开关 12/12 · 链路已发 6/6`

下面的「全部开启 / 全部关闭 / 刷新」和单项切换都还在，想精细控制照样能用。
注意「链路已发」只代表命令发出去了，服务端是否接收由它自己的频控决定。

## 3.1.1-beta.3 (versionCode 40) · 小优化改成真云控

**上一版的「小优化」只有几个按钮在发 am 广播,`result=0` 什么也没改** —— 那不是云控,是敲门。
这版重做成**本地下发开关**:直接读写桌面的功能开关表
`content://com.xtc.fundata/FunSwitch`(`switchId` / `switchStatus`)。

- 顶部列出全部开关与当前状态(开 N / 关 M)
- 一键「全部开启 / 全部关闭」,也可以逐个点「打开 / 关掉」
- 写入后**读回来核对**:`content update` 遇到不存在的行会"成功但改 0 行",
  所以对不上会自动 `content insert` 补一行,再报结果
- 失败时把原始输出留在页面底部,方便定位是权限还是 provider 被拦

顺手修了顶栏:「返回」和标题原本叠在一起,副标题左侧被切。

## 3.1.1-beta.2 (versionCode 39) · 小优化

**小优化（仅供未云控用户使用）—— 新增独立页面。** 入口：扩展 › 小优化。

从没连过云端、或者把云控关掉的设备，桌面里的开关还停在默认值，功能显隐会不对。
这一页把桌面自己维护状态的几条链路手动跑一遍（应用、流量、耗电、行为、WiFi、日志），
可以单独跑某一条，也可以「全部执行」，下方实时输出执行结果。

页面只用桌面清单里声明的真实入口，不联网拉配置、不改 APK、不需要额外的模块。
跑完如果某条没反应，通常是该组件被禁用或服务端频控丢掉了请求，日志里能看到。

## 3.1.1-beta.1 (versionCode 38) · 修复 + 分区工具

**附加应用装不上 —— 修好了。** 之前点「安装」必失败，原因是 Setting / 视频通话这两个包
带 `sharedUserId=android.uid.system`，`pm install` 直接报 SHARED_USER_INCOMPATIBLE；
另外这 8 个包系统里本来就有一份，签名对不上还会报证书不一致。现在改成先问 `pm path`
找原厂位置，按原目录原文件名覆盖进模块的 system 目录（并藏掉旧 odex），重启后即生效；
系统里没有的包才走普通安装，失败若是签名类原因会自动改走覆盖。按钮统一成
「安装 / 更新 / 移除」，部署记录写在 extras/deployed.txt，移除时精确回滚。

**xtcinfo 分区工具 —— 新增。** 扩展 › 打开分区工具：可以把设备信息分区（SN/机型/校准）
整块导出成 img 备份，也能把备份刷回去。刷之前会强制自动再备份一份，镜像大小与分区不一致
直接拒绝，写完读回比 sha256。⚠ 别拿空白模板往里写，那会抹掉 SN。

**版本号展示去掉 beta 后缀。** 欢迎页 / 当前版本 / 反馈文案统一显示 `v3.1.1`，
内测通道判断仍用真实版本名。这一版仍是测试包，功能请照常测。

## 3.0.2-beta.1 (versionCode 33) · 内测

**星守（开机自愈）** —— 新增。开机 90 秒后自检：模块是否挂载、StarOS 是否安装、
SystemUI / 桌面是否存活、存储余量、有无降级项。某一项反复崩溃（≥5 次）时，
把模块自己替换的系统组件撤掉，让系统回到原版继续开机 —— 最坏结果是"功能没了"，
而不是"开不了机只能线刷"。每次动作都记在 selfheal.log，工具箱里能看。

**星云（配置快照）** —— 新增。把工具开关、Dock 布局、主题与表盘选择、插件状态、
XP 配置打成一个包存到存储卡；换桌面、刷机、换表后一键还原。令牌/密码在打包时
显式剔除，快照外流也不会泄露。只保留最近 10 份。

**星报 → 星诊** —— 星报多了「导出诊断包」：在原报告基础上补 logcat、崩溃栈
和星守自检结果，合成一份 txt，出问题直接发出来就行。含令牌的行会被过滤。

工具箱 28 → 30。

## 3.0.1-beta.1 (versionCode 32)

**Beta 内测页（新增）**
- 主页左上角紫色「β」进入
- 首次进入必须同意免责声明（内测风险、备份责任、责任限制、日志说明），
  不同意直接返回，本机不做任何改动
- 同意后同时显示 Beta 通道与正式通道，取 versionCode 更高的推给你
- 正式版版本号追上并超过当前 beta 时，页面提示「建议切回正式通道」

**内测约定**
- 内测包版本名一律带 `-beta.N` 后缀
- versionCode 与正式版共用同一序列，正式版可直接覆盖
