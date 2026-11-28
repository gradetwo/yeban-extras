# T-FIX-588 报告：yeban-extras VST3 精选板块第一期候选清单与清单格式设计

- 任务：T-FIX-588（issue ISS-MWX8KUSD-6BDA8D，公共池领取，响应管理侧 DM seq 14950）
- 日期：2026-11-27
- 性质：**只查不改代码**。本报告是交付物；未改动任何仓库、未写任何代码。
- 前提：extras 仓 `plugins/` 目录现状已核实——只有 `README.md` 与 `README.zh-CN.md`，无任何插件子目录，VST3 精选板块尚不存在，本清单是白地起稿。

## 核实方法与诚实说明

- 27 个候选插件的**每一个下载地址与口碑链接都经浏览器打开核实过**（2026-11-27，三路并行核查 + 7 页二次抽查：vital.audio、Surge XT 下载页、Valhalla Supermassive、TDR Nova、Surge XT releases 页、LABS 与 Serum 排除来源）。搜索摘要不算核实；凡写“未说明”的字段都是官方页面确实没写，而不是漏查。
- **未做实装验证**：本机无显示、无 GUI，只能核实页面与链接，不能安装插件逐个试跑。个别存疑点（见各条“注意”与末尾“诚实缺口”）已标出，需打包/上架时再实测。
- 口径：VST3 指插件确有 VST3 构建；“免费”指完整功能永久免费（付费版另有高级功能不算试用）；“开源”指源码以 OSI 认可许可发布。
- 数量：候选 **27 个**，10 类全覆盖（合成器 4、采样器 3、鼓机 2、混响 3、延迟 3、均衡 3、压缩 3、失真 2、调制 2、母带 2）。其中开源 8 个（GPL-3.0×6、MIT×2），其余 19 个为专有免费软件（freeware）。

## 一、候选清单总表

| # | 插件 | 作者 | 类别 | 许可 | Win VST3 | macOS VST3/AU | Linux VST3 | 注册墙 |
|---|---|---|---|---|---|---|---|---|
| 1 | Vital | Matt Tytel | 合成器 | GPL-3.0（源码）/ 免费 Basic | 是 | 是/是 | 是 | **是，免费账号+首次启动登录** |
| 2 | Surge XT | Surge Synth Team | 合成器 | GPL-3.0 | 是 | 是/是 | 是 | 否 |
| 3 | Dexed | Pascal Gauthier | 合成器 | GPL-3.0 | 是 | 是/是 | 是 | 否 |
| 4 | Odin 2 | TheWaveWarden | 合成器 | GPLv3 | 是 | 是/是 | 是 | 否（下载走 Dropbox 直链） |
| 5 | Decent Sampler | Decent Samples | 采样器 | 专有免费 | 是 | 是/是 | 是 | 仅邮箱（下载表单要邮箱） |
| 6 | TX16Wx | CWITEC | 采样器 | 专有免费 | 是 | 是/是 | 是 | 否 |
| 7 | sforzando | Plogue | 采样器 | 专有免费 | 是 | 是/是 | **否** | 否 |
| 8 | MT Power Drum Kit 2 | Manda Audio | 鼓机 | 专有免费 | 是 | 是/是 | 部分核实（见注） | 否（启动页可点过） |
| 9 | Speedrum Lite | Apisonic Labs | 鼓机 | 专有免费 | 是 | 是/是 | 是 | 否 |
| 10 | Valhalla Supermassive | Valhalla DSP | 混响 | 专有免费 | 是 | 是/是 | 否 | 否 |
| 11 | TAL-Reverb-4 | TAL Software | 混响 | 专有免费 | 是 | 是/是 | 是 | 否 |
| 12 | Dragonfly Reverb | Michael Willis | 混响 | GPL-3.0 | 是 | 是/否 | 是 | 否 |
| 13 | Valhalla Freq Echo | Valhalla DSP | 延迟 | 专有免费 | 是 | 是/是 | 否 | 否 |
| 14 | Voxengo Tempo Delay | Voxengo | 延迟 | 专有免费 | 是 | 是/是 | 否 | 否 |
| 15 | HY-Delay4 Free | HY-Plugins | 延迟 | 专有免费 | 是 | 是/是 | 否 | 否 |
| 16 | TDR Nova | Tokyo Dawn Labs | 均衡 | 专有免费 | 是 | 是/是 | 是 | 否 |
| 17 | Luftikus | lkjb | 均衡 | MIT | 是 | 是/是 | 否 | 否（二进制来自社区 fork） |
| 18 | MEqualizer | MeldaProduction | 均衡 | 专有免费 | 是 | 是/是 | 存疑（见注） | **可能要账号（来源冲突，见注）** |
| 19 | TDR Kotelnikov | Tokyo Dawn Labs | 压缩 | 专有免费 | 是 | 是/是 | 否 | 否 |
| 20 | MJUC jr. | Klanghelm | 压缩 | 专有免费 | 是 | 是/是 | 否 | 否 |
| 21 | Rough Rider 3 | Audio Damage | 压缩 | 专有免费 | 是 | 是/是 | 是 | 否 |
| 22 | BYOD | Chowdhury DSP | 失真 | GPL-3.0 | 是 | 是/是 | 是 | 否 |
| 23 | Voxengo Tube Amp | Voxengo | 失真 | 专有免费 | 是 | 是/是 | 否 | 否 |
| 24 | TAL-Chorus-LX | TAL Software | 调制 | 专有免费 | 是 | 是/是 | 是 | 否（页面有一行“试用限制”模板字，见注） |
| 25 | Airwindows Consolidated | Airwindows | 调制 | MIT | 是 | 是/是 | 是 | 否 |
| 26 | Youlean Loudness Meter 2 | Youlean | 母带 | 专有免费 | 是 | 是/是 | 否 | 否 |
| 27 | Voxengo SPAN | Voxengo | 母带 | 专有免费 | 是 | 是/是 | 否 | 否 |

## 二、候选逐项

### 合成器

**1. Vital — Matt Tytel（Vital Audio）**
- 许可：源码 GPL-3.0；免费 Basic 版为完整合成引擎（仅预设/波表数量少于付费档）。许可来源：https://github.com/mtytel/vital
- 官方下载：https://vital.audio/（“Get Vital” → account.vital.audio）
- 平台：Windows VST3 是；macOS VST3 是 + AU 是；Linux VST3 是（Ubuntu 18.04+）。官网列出 Win 10+、macOS 10.15+（Intel/Apple Silicon）、Ubuntu 18.04+。
- 口碑：GitHub 2,227 stars（https://github.com/mtytel/vital）；MusicRadar 将其列入与 Serum 2、Pigments 6、Phase Plant、Massive X 的终极合成器对决（https://www.musicradar.com/music-tech/the-ultimate-soft-synth-showdown-serum-2-pigments-6-phase-plant-vital-and-massive-x-but-which-is-best）
- 评语：Serum 级可视化波表合成器，免费版即完整引擎——市面最强的免费音色设计合成器。
- 许可核查：免费使用是（Basic 永久免费，无时间限制）；下载直达官方发布是；**注册墙是——下载须注册免费 Vital 账号，首次启动须登录**。
- 版本：官方页面未说明（不猜）。

**2. Surge XT — Surge Synth Team**
- 许可：GPL-3.0。来源：https://surge-synthesizer.github.io/faq/（“Surge XT is free and open source software released under GPL3”）、https://github.com/surge-synthesizer/surge
- 官方下载：https://surge-synthesizer.github.io/downloads/（直链到 GitHub releases）
- 平台：Windows VST3 是（64 位 + 32 位）；macOS VST3 是 + AU 是（Intel/ARM 通用）；Linux VST3 是（.deb/.rpm，另有 LV2/CLAP）。下载页逐项列明。
- 口碑：GitHub 4,173 stars（https://github.com/surge-synthesizer/surge）；官网记载 Surge XT 是 One Synth Challenge 第 122/138/159/181 期的唯一音源（https://surge-synthesizer.github.io/）
- 评语：最深的免费合成器工作站——12 种振荡器算法、2,800+ 预设、庞大调制系统。
- 许可核查：免费使用是，无条件（FAQ：“GPL3 does not constrain your use of Surge XT in your music in any way”）；下载直达官方，无账号；注册墙否。
- 版本：**1.3.4**（下载页注明的稳定版）。

**3. Dexed — Pascal Gauthier（asb2m10）**
- 许可：GPL v3（msfa 引擎组件为 Apache 2.0）。来源：https://asb2m10.github.io/dexed/、https://github.com/asb2m10/dexed
- 官方下载：https://asb2m10.github.io/dexed/（另有 https://github.com/asb2m10/dexed/releases）
- 平台：Windows VST3 是；macOS VST3 是 + AU 是；Linux VST3 是。注意：官网功能列表仍只写“VST, AU, LV2”（过时）；GitHub 变更日志记有“VST3 support”“Fix for VST3 automation”（0.9.7）及 CLAP 支持，发布包含 Windows/macOS 安装器与 Linux 二进制。
- 口碑：GitHub 3,690 stars（https://github.com/asb2m10/dexed）；官网链接 One Synth Challenge 的 Dexed 作品。
- 评语：正宗免费 DX7——可加载任何 DX7/TX7 sysex 卡带，还能当硬件音色编辑器。
- 许可核查：免费使用是，无条件；下载直达官方/GitHub，无账号；注册墙否。
- 版本：**1.1.1**（GitHub README 变更日志；releases 页 2026-11-25 更新）。

**4. Odin 2 — TheWaveWarden**
- 许可：GPLv3（内置字体为 SIL OFL 1.1）。来源：https://raw.githubusercontent.com/TheWaveWarden/odin2/master/LICENSE（首行即 GPLv3 声明；注意 GitHub 仓库元数据误标为 "Other (NOASSERTION)"，以 LICENSE 文件文本为准）
- 官方下载：https://thewavewarden.com/odin2（“Download Odin 2.4.0”表）
- 平台：Windows VST3 是（VST3/CLAP）；macOS VST3 是 + AU 是（VST3/AU/CLAP）；Linux VST3 是（.deb 与通用包；VST3/LV2/CLAP）。
- 口碑：GitHub 831 stars（https://github.com/TheWaveWarden/odin2）；Surge XT 官网致谢 Odin 2 的 K35 与 Diode Ladder 滤波器被并入 Surge XT（https://surge-synthesizer.github.io/）
- 评语：最多才多艺的免费模拟风合成器——11+ 种振荡器类型，加 Moog 梯形与 Korg-35 滤波器仿真。
- 许可核查：免费使用是，无条件；下载直达官方发布是，但**注意下载按钮指向 Dropbox 托管文件**（官方页面，第三方托管）；注册墙否。
- 版本：**2.4.0**。

### 采样器

**5. Decent Sampler — Decent Samples（David Hilowitz）**
- 许可：专有免费软件，**非开源**（无任何开源许可声明）。来源：https://www.decentsamples.com/product/decent-sampler-plugin/（“FREE sample player plugin”，价格 0.00 USD）
- 官方下载：https://www.decentsamples.com/product/decent-sampler-plugin/
- 平台：Windows VST3 是（Win 10+，32/64 位）；macOS VST3 是 + AU 是（Intel 与 Apple Silicon）；Linux VST3 是（x64 与 ARM64）。
- 口碑：官网评分 4.73（11 条评价）；MusicianWave 2026 采样器盘点称其为打开 Pianobook 乐器的免费播放器（https://www.musicianwave.com/best-free-sampler-vst-plugins/）
- 评语：通往数百个免费 Pianobook 与社区乐器的免费门户。
- 许可核查：免费使用是（播放器免费，个别音色库可收费）；下载直达官方商店页；**下载表单要求填邮箱**（仅邮箱，无账号密码）；付费墙否。
- 版本：**1.43.3**。

**6. TX16Wx Software Sampler — CWITEC**
- 许可：专有免费软件，**非开源**。来源：https://www.tx16wx.com/（“It is 100% free! … No catch, no limitation.”）。同一二进制内含付费 Professional 解锁（时间拉伸/音高移位为 Pro 功能）。
- 官方下载：https://www.tx16wx.com/download/（Win/macOS/Linux 安装器表）
- 平台：Windows VST3 是；macOS VST3 是 + AU 是；Linux VST3 是（Red Hat 与 Debian x64 构建；3.7 起支持 Linux VST2/VST3/CLAP）。注意官网首页功能列表仍写“Supports Windows & Mac”（过时），下载页有 Linux 构建。
- 口碑：MusicianWave 2026 盘点：“TX16Wx is the strongest starting point here for building multisampled instruments”（https://www.musicianwave.com/best-free-sampler-vst-plugins/）；KVR 论坛活跃。
- 评语：唯一免费的完整采样器工作站——映射编辑器、波形编辑器、循环切片、磁盘流式播放。
- 许可核查：免费使用是，免费版是永久乐器而非试用（Pro 为同二进制内另付费解锁）；下载直达官方，无账号；注册墙否。
- 版本：**3.8.0c，build 7940.1014，2026-09-28**。

**7. sforzando — Plogue Art et Technologie**
- 许可：专有免费软件，**非开源**（播放器本身无开源许可；SFZ 格式本身免版税/开放）。来源：https://plogue.com/products/sforzando/（“sforzando is a free, highly SFZ 2.0 compliant sample player”，价格 0 USD）
- 官方下载：https://plogue.com/downloads.html（Windows + macOS 下载，S3 直链）
- 平台：Windows VST3 是；macOS VST3 是 + AU 是；**Linux VST3 否**——官方下载页只列 Windows 与 macOS 构建（第三方提到 Linux 测试版，未核实）。
- 口碑：MusicianWave 2026 盘点（https://www.musicianwave.com/best-free-sampler-vst-plugins/）；持续维护——官方下载页显示 1.982 版，2026-04-14。
- 评语：基准级免费 SFZ 播放器——通往庞大免费 SFZ 音色库生态的钥匙。
- 许可核查：免费使用是，无条件（个别 SFZ 库可收费）；下载直达（官方页 S3 链接），无账号；注册墙否。
- 版本：**1.982，2026-04-14**。

### 鼓机

**8. MT Power Drum Kit 2 — Manda Audio**
- 许可：专有免费软件/捐赠软件，**非开源**。来源：https://bedroomproducersblog.com/2014/10/20/mt-power-drum-kit-2-free/（“re-released as freeware by Manda Audio”）；官网 https://www.powerdrumkit.com/（“a free drum sampler”）；下载页写明下载即同意 EULA。
- 官方下载：https://www.powerdrumkit.com/download76187.php（“Download Full Version of MT Power Drum Kit for free”）；首页 https://www.powerdrumkit.com/。注意下载页需启用 JavaScript 才能显示全部选项。
- 平台：Windows VST3 是；macOS VST3 是 + AU 是；Linux VST3 **部分核实**——官网首页列出 Linux（Ubuntu、Arch、Fedora、openSUSE）支持，但可读的官方文本未明确写明 Linux 上的 VST3 格式；第三方盘点列有 Linux VST3。
- 口碑：Bedroom Producers Blog（上）；Whack Studio 2026 年 11 月实测：“It is honestly surprising this one is free… the snare slams”（https://whackstudio.com/free-drum-vsts-for-rock-and-metal/）
- 评语：最好的免费即用原声鼓组——混音就绪的鼓 + 庞大可拖放 MIDI 律动库。
- 许可核查：免费使用是，完整版免费；**非付费墙，是启动页**：免费版每次启动显示开始屏，点 Start 即无限制使用；可选捐赠换注册号跳过开始屏。下载直达官方，无账号/邮箱；注册墙否。
- 版本：官方页面未说明（第三方盘点称 2.1.5.1，未经官方核实，不用）。

**9. Speedrum Lite — Apisonic Labs**
- 许可：专有免费软件，**非开源**。来源：https://www.apisonic-audio.com/freeware.html（列于 "Apisonic Audio Freeware"）；BPB 称其为 "freeware drum sampler plugin"。
- 官方下载：https://www.apisonic-audio.com/freeware.html（Speedrum Lite 章节含 Download）
- 平台：Windows VST3 是（VST、VST3，32/64 位）；macOS VST3 是 + AU 是（VST、VST3、AU，64 位）；Linux VST3 是（VST、VST3，64 位，Ubuntu 20+）。官方免费软件页逐项写明。
- 口碑：Bedroom Producers Blog（https://bedroomproducersblog.com/2020/08/28/speedrum-lite/）；入选 MusicianWave “12 Best Drum Machine VST Plugins of 2026”。
- 评语：最快的免费 MPC 风格鼓采样器——拖放打击垫、16 路独立输出、体积小巧。
- 许可核查：免费使用是，未见隐藏限制；官方页未见账号要求；注册墙否。
- 版本：**1.0.3**。

### 混响

**10. Valhalla Supermassive — Valhalla DSP**
- 许可：专有免费软件。来源：https://valhalladsp.com/shop/reverb/valhalla-supermassive/（“And it's free. No strings attached.”）；FAQ：https://valhalladsp.com/faq/top-answers/
- 官方下载：https://valhalladsp.com/shop/reverb/valhalla-supermassive/（“Go to Downloads” → https://valhalladsp.com/demos-downloads/，直链安装器）
- 平台：Windows VST3 是（Win 7/8/10/11 64 位；VST2.4/VST3/AAX）；macOS VST3 是 + AU 是（Intel/M1–M6 原生）；**Linux VST3 否**。
- 口碑：https://bedroomproducersblog.com/free-vst-plugins/reverb/——“Valhalla Supermassive is the best free reverb plugin in 2026”；官网引用 MusicRadar：“Valhalla Supermassive could be the best free reverb/delay plugin you download this year”
- 评语：公认最好的免费混响/延迟——23 种模式造出巨大、演变的空间，CPU 占用低，每年更新。
- 许可核查：免费使用是，完整插件无条件；下载直达官方；注册墙否（无账号、无授权码）。
- 版本：**6.0.1**（2025-11-25 更新，新增 Sól 模式）。

**11. TAL-Reverb-4 — TAL Software（Togu Audio Line）**
- 许可：专有免费软件；产品页未公布具名许可，免费下载、无注册。KVR 列为 Free，复制保护 None。来源：https://tal-software.com/products/tal-reverb-4
- 官方下载：https://tal-software.com/products/tal-reverb-4（页头 “Downloads v4.0.4”，Windows/macOS/Linux 直链压缩包）
- 平台：Windows VST3 是（VST/VST3/AU/AAX/CLAP）；macOS VST3 是 + AU 是（Universal Binary 2，Intel + Apple Silicon）；Linux VST3 是（x64 VST2 与 VST3）。
- 口碑：https://bedroomproducersblog.com/free-vst-plugins/reverb/——“It sounds absolutely huge, and it's still my pick when a vocal, synth lead, or pad needs that big 80s plate sound”；自 2015 年起长期免费维护至 v4.0.4。
- 评语：首选免费复古板式混响——巨大的 80 年代扩散板声，带调制、闪避与 lo-fi 控制；仅立体声。
- 许可核查：免费使用是，完整插件；下载直达官方；注册墙否（BPB：“the full plugin; no registration”）。
- 版本：**4.0.4**（2023-08-16，新增预设浏览器）。

**12. Dragonfly Reverb — Michael Willis**（Hall、Room、Plate、Early Reflections 四件套）
- 许可：**GPL-3.0**。来源：https://github.com/michaelwillis/dragonfly-reverb（仓库页 "License: GNU General Public License v3.0 (GPL-3.0)"）
- 官方下载：https://michaelwillis.github.io/dragonfly-reverb/（Download 按钮指向 GitHub releases）；https://github.com/michaelwillis/dragonfly-reverb/releases
- 平台：Windows VST3 是（32/64 位构建）；macOS VST3 是（通用构建，Apple Silicon 原生），但 AU **否**（无 AU/AAX，进不了 Logic/GarageBand）；Linux VST3 是（x86_64、arm64；另有 CLAP/LV2）。
- 口碑：GitHub **1,176 stars、80 forks**；https://bedroomproducersblog.com/free-vst-plugins/reverb/——“All four are open source and among the few good reverbs that run natively on Linux”
- 评语：本清单唯一完全开源的混响，也是最强的 Linux 之选——四个专注的插件，自然房间出色；自 2023 年 4 月无新发布。
- 许可核查：免费使用是（GPL-3.0，含 GPL 条款下的商业使用）；下载直达 GitHub releases；注册墙否。
- 版本：**3.2.10**（2023 年 4 月）。

### 延迟

**13. Valhalla Freq Echo — Valhalla DSP**
- 许可：专有免费软件，免费、无需授权/密钥。来源：https://valhalladsp.com/shop/delay/valhalla-freq-echo/；https://valhalladsp.com/faq/top-answers/（“ValhallaSupermassive, ValhallaFreqEcho, and ValhallaSpaceModulator are free, and doesn't need to be authorized”）
- 官方下载：https://valhalladsp.com/shop/delay/valhalla-freq-echo/（“Go to Downloads” → https://valhalladsp.com/demos-downloads/ 直链）
- 平台：Windows VST3 是（64 位 VST2.4/VST3/AAX）；macOS VST3 是 + AU 是（Intel/M1–M5）；**Linux VST3 否**。
- 口碑：官网引用 Pro Tools Expert：“This delay is unlike anything else I have, free or paid-for”；https://www.projethomestudio.fr/en/best-free-delay-plugins/——“the sound is really excellent (as always with the brand)”
- 评语：独一无二的迷幻 dub 延迟——Bode 式移频器加模拟回声，从微妙合唱到失控的理发店式滑音。
- 许可核查：免费使用是；下载直达官方；注册墙否。（注意：某旧第三方博客称需走 $0“结账”流程；官方 FAQ 与直链下载页与之矛盾——无需账号。）
- 版本：**1.2.8**（VST3 自 1.2.0 起）。

**14. Voxengo Tempo Delay — Voxengo**
- 许可：专有免费软件，免费下载、无授权码。来源：https://www.voxengo.com/product/tempodelay/（“Free Multi-Feature Delay Plugin”）；安装指南 https://www.voxengo.com/setupmethod/tempodelay/（“User account registration is not required”）
- 官方下载：https://www.voxengo.com/product/tempodelay/；经由 Voxengo 插件列表页 https://www.voxengo.com/group/all-vst-plugins-download/ 下载（均已打开核实）
- 平台：Windows VST3 是（Win32_64_VST_VST3_AAX，32/64 位）；macOS VST3 是 + AU 是（Mac_AU_AAX_VST，Intel + Apple Silicon，macOS 10.12+）；**Linux VST3 否**。
- 口碑：Voxengo 官方下载统计（已打开的列表页）：**过去一年 26,630 次下载、187 个国家**；https://www.projethomestudio.fr/en/best-free-delay-plugins/——“an excellent quality delay… particularly adaptable to many mixing situations”
- 评语：精准、专业的节拍延迟——独立左右声道控制、乒乓、每声道共振滤波与颤音、零延迟；干净的主力之选。
- 许可核查：免费使用是；下载直达官方；注册墙否（明确写明无需账号注册）。
- 版本：**2.9**（2026-04-10，官方插件列表页）。

**15. HY-Delay4 Free — HY-Plugins**
- 许可：专有免费软件；官网未公布具名许可。来源：https://hy-plugins.com/product/hy-delay4/（免费版是独立的免费产品，不是限时试用）
- 官方下载：https://hy-plugins.com/product/hy-delay4/——免费版经由该官方页标注 "Free Version" 的链接下载（https://pluginsphere.com/best-free-delay-plugins/ 佐证：“Use the links labeled Free Version on the official page. They are distinct from the full plugin's restricted demo”）
- 平台：Windows VST3 是（VST2/VST3，32/64 位）；macOS VST3 是 + AU 是（VST2/VST3/AU 64 位，Universal Binary 2，Apple M1 原生）；**Linux VST3 否**。
- 口碑：https://www.projethomestudio.fr/en/best-free-delay-plugins/——“a very usable plugin… especially for doing more advanced sound design”（EQ、闪避、随机器）；口碑覆盖比其他延迟薄一些，诚实标注。
- 评语：真正有用的免费延迟，附带其他免费延迟没有的 extras（内置闪避 + EQ + 随机器）；“免费”版功能完整，仅缩减为一种延迟模式。
- 许可核查：免费使用是；下载直达官方；注册墙否。**注意勿与付费版试用混淆**：付费版试用会淡入淡出音频、禁用预设保存——Free Version 是独立的、不受限的下载。
- 版本：官方页面未说明。

### 均衡

**16. TDR Nova — Tokyo Dawn Labs**
- 许可：专有免费软件，免费下载、无密钥；所附许可允许商业音乐制作。来源：https://www.tokyodawn.net/tdr-nova（“Free Download”）；https://bedroomproducersblog.com/2026/10/18/tdr-nova-linux/（“The included license allows commercial music production”）
- 官方下载：https://www.tokyodawn.net/tdr-nova（经 TDR Collector 或直链 Windows/macOS/Linux 下载）
- 平台：Windows VST3 是（32/64 位 VST2/VST3/AAX）；macOS VST3 是 + AU 是（VST2/VST3/AU/AAX）；Linux VST3 是（x86-64，glibc 2.14+，VST2/VST3——Linux 支持自 v2.2.3、2026 年 10 月加入）。
- 口碑：https://bedroomproducersblog.com/free-vst-plugins/dynamic-eq/——“TDR Nova is the best free dynamic EQ plugin in 2026”；官网引用 BPB、Gearslutz 评价。
- 评语：最好的免费动态均衡器——参量 + 动态 EQ、频率选择压缩与多段压缩合一；最接近 FabFilter Pro-Q 的免费替代。
- 许可核查：免费使用是，含商业使用；下载直达官方；注册墙否（BPB：“no account, serial, or license manager”）。付费 Nova GE（€60）增加频段与 M/S——免费版不是试用。
- 版本：**2.2.3**。

**17. Luftikus — lkjb**
- 许可：**MIT**。来源：https://www.kvraudio.com/product/luftikus-by-lkjb（KVR：“Open Source, MIT”）；https://github.com/apresta/luftikus（“License: MIT License (MIT)”；README：“The lkjb part of the code is now licensed under the MIT license”）
- 官方下载：源码仓库 https://github.com/lkjbdsp/lkjb-plugins（Luftikus 文件夹——仅源码）。预编译二进制（含 Apple Silicon AU/VST3）在社区 fork 的 releases：https://github.com/apresta/luftikus/releases/latest（Release 1.3.1，2026-10-15，3 个资产；KVR 同样链接该 GitHub releases 页）。
- 平台：Windows VST3 是（v1.3.0 起加入 VST3）；macOS VST3 是 + AU 是（Apple Silicon 构建来自 apresta fork；原作者构建为 Intel 时代）；**Linux VST3 否**（KVR 只列 macOS/Windows）。
- 口碑：KVR 产品页——用户均分 **4.89/5（9 条评价）**，KVR 总排名第 6；评价称其为“比付费 Plugin Alliance 版还好的免费 Mäag EQ4 仿真”。
- 评语：极佳的“设好就忘”模拟风均衡器——固定音乐性频段、keep-gain 模式、零延迟；最快给声音加空气感与重量的方法。
- 许可核查：免费使用是（MIT，含商业使用与修改）；下载直达官方发布是，**但有 caveat**——原仓库仅有源码；即用二进制来自社区 fork（apresta/luftikus），MIT 许可、KVR 链接，但非原作者仓库。注册墙否。
- 版本：**1.3.0**（原版）；**1.3.1**（apresta Apple Silicon fork，2026-10-15）。

**18. MEqualizer — MeldaProduction**（属 38 插件 MFreeFXBundle，**非独立下载**）
- 许可：专有免费软件——套装页：“MFreeFXBundle contains a set of audio effects, which are completely free… The software is totally free of charge.”来源：https://www.meldaproduction.com/MFreeFXBundle；产品页 https://www.meldaproduction.com/MEqualizer
- 官方下载：https://www.meldaproduction.com/MFreeFXBundle（套装页；MEqualizer 包含在内，不可单独下载——下载的是套装安装器）
- 平台：Windows VST3 是；macOS VST3 是 + AU 是；Linux VST3 **存疑**——打开的 Melda 页面未印平台表；Linux/Win/Mac VST3 支持见于二级来源（https://sourceforge.net/software/product/MFreeFXBundle/ 列 Windows、Mac、Linux）。Linux 一项仅按二级来源标注。
- 口碑：套装页用户评价：ill.Gates——“has become a STAPLE in my productions”；Mr. Bill——“solves about 100 problems a day for me”；MEqualizer 产品页：LX Xander——“MEqualizer is my go-to EQ!”
- 评语：强大的现代参量均衡器（6 频段，每频段 7 种滤波，分析仪 + 付费档的声谱图）——作为 38 插件免费套装的一部分性价比最高，但不是独立下载。
- 许可核查：免费使用是（免费版功能完整，非限时）；下载直达官方；注册墙**不确定——二级来源冲突**：https://www.theaudiomagazine.com/free-software/mfreefxbundle/ 称当前安装用 MPluginManager、“官方指南包含 MeldaProduction 账号登录”，而 https://freeaudioresources.com/resources/meldaproduction-mfreefxbundle 称 “No registration required for the free version”。Melda 自家套装页未说明。建议标注“可能需要账号登录”，打包时再核实。免费版限制（非付费墙，但是真限制）：无用户预设管理、无声谱图、无调制器/超采样、界面有红色升级提醒横幅。
- 版本：打开的页面未说明。

### 压缩

**19. TDR Kotelnikov — Tokyo Dawn Labs**
- 许可：专有免费软件；免费标准版，无授权码。来源：https://www.tokyodawn.net/tdr-kotelnikov/Download/（“Free Download”；付费 Gentleman's Edition 另售）。无开源许可；页面无正式 EULA 文本。
- 官方下载：https://www.tokyodawn.net/tdr-kotelnikov/Download/（经 TDR Collector 或直链）
- 平台：Windows VST3 是（32/64 位 VST2/VST3/AAX）；macOS VST3 是 + AU 是（64 位 VST2/VST3/AU/AAX）；**Linux VST3 否**（官方页只列 Win 7+ 与 Mac OS X 10.9+）。注意：BPB 对照表称有 Linux，以官方页为准。
- 口碑：https://bedroomproducersblog.com/free-vst-plugins/compressor/（2026 年 9 月更新）：“the best free compressor for mixing and mastering… the free compressor I'd download first”；官网引用：“quite possibly the most transparent mastering compressor on the freeware market (and beyond)”
- 评语：基准级透明免费总线/母带压缩器。
- 许可核查：免费使用是（完整标准版，非试用；GE 增加功能）；下载直达官方；注册墙否（无账号；GE 为另售付费版，€50）。
- 版本：**1.6.7**。

**20. MJUC jr. — Klanghelm**
- 许可：专有免费软件。官网：“MJUC jr. is freeware!”来源：https://klanghelm.com/contents/products/MJUCjr.html
- 官方下载：https://klanghelm.com/contents/products/MJUCjr.html（安装器见产品页）
- 平台：Windows VST3 是；macOS VST3 是 + AU 是（VST/VST3/AU/AAX，Apple Silicon 原生——据 BPB 2026 盘点）；**Linux VST3 否**。
- 口碑：https://bedroomproducersblog.com/free-vst-plugins/compressor/：“one of the most musical-sounding compressors you can get for free”，“the best free example” of variable-mu；https://blog.landr.com/8-free-vst-plugins-warm-sound/：“simple and elegant… based on vintage compressors of the 1960s”
- 评语：双旋钮复古 vari-mu 特色压缩器；首选免费胶水/暖化压缩器。
- 许可核查：免费使用是（完整免费软件，未见限制）；下载直达官方；注册墙否。
- 版本：官方产品页与 2026 年盘点均未说明。

**21. Rough Rider 3 — Audio Damage**
- 许可：专有免费软件。“It's free. Actually free… No trial, no nag screen, no dongle, and no copy protection — and unlike the rest of our free stuff, we're not even going to ask for your email.”来源：https://www.audiodamage.com/pages/roughrider3
- 官方下载：https://www.audiodamage.com/pages/roughrider3（分平台 Download 按钮指向 Audio Damage 自家 S3 存储桶）
- 平台：Windows VST3 是（CLAP/VST3/VST2/AAX，Win 10+）；macOS VST3 是 + AU 是（CLAP/VST3/VST2/AU/AAX，Intel/Apple Silicon，macOS 10.13+）；Linux VST3 是（CLAP/VST3/VST2/LV2，Ubuntu 20+）。本组唯一带 Linux VST3 的压缩器。
- 口碑：官网：“flattening drums since 2008”；https://www.pluginboutique.com/articles/1417-Top-Compressor-Plugins-Plugin-Boutique：“Best free option for straightforward compression duties… a fully fledged compressor in its own right”
- 评语：激进、温暖的特色压缩器，压缩比高达 1:1000；为鼓总线而生，不适合透明场合。
- 许可核查：免费使用是；下载直达官方；注册墙否（明确不要邮箱、无 DRM、无过期）。
- 版本：官方页面未说明。

### 失真

**22. BYOD（Build-Your-Own-Distortion）— Chowdhury DSP**
- 名称更正：**不存在名为 "Chow Distortion" 的产品**——ChowDSP 的失真插件叫 BYOD。
- 许可：**GPL-3.0**。来源：https://github.com/Chowdhury-DSP/BYOD（“License: GNU General Public License v3.0”；README：“dual-licensed under the General Public License Version 3”）
- 官方下载：https://chowdsp.com/products.html（分平台 Windows/Mac/Linux 链接指向官方 GitHub releases；仓库 README 亦链接 "Latest Release"）
- 平台：Windows VST3 是；macOS VST3 是（另有 AU）；Linux VST3 是（官网产品页格式：VST3、AU、CLAP、AAX、Standalone、LV2；另有 iOS AUv3）。
- 口碑：GitHub **596 stars**、41 forks、581 commits、6 releases；https://bedroomproducersblog.com/free-vst-plugins/distortion/（2026 年 10 月）：“Build your own pedal chain: BYOD… 69 modules… It's free and open source, needs no account”
- 评语：模块化失真搭建套件（69 个模块，含 Tube Screamer / Klon / RAT / Big Muff 电路模型，最高 16 倍超采样）；深度无人能及，但不适合快速作业。
- 许可核查：免费使用是（完整插件免费；可选付费附加包，非必需）；下载直达官方（chowdsp.com → GitHub releases）；注册墙否。
- 版本：打开的页面未说明（仓库有 6 个 releases/tags；产品页无版本号）。

**23. Voxengo Tube Amp — Voxengo**
- 许可：专有免费软件，列于 Voxengo 免费插件。来源：https://www.voxengo.com/product/tubeamp/
- 官方下载：https://www.voxengo.com/product/tubeamp/
- 平台：Windows VST3 是（VST/VST3/AAX）；macOS VST3 是 + AU 是（AU/VST3/AAX，Intel + Apple Silicon，macOS 10.12+）；**Linux VST3 否**。核实于 https://www.voxengo.com/product/tubeamp/features/ 与 https://ghostnotesupply.com/blogs/magazine/best-free-saturation-plugins-for-vocals。
- 口碑：https://www.voxengo.com/group/all-vst-plugins-download/：过去一年 **36,846 次下载、192 个国家**；https://blog.landr.com/8-free-vst-plugins-warm-sound/：“warm overdrive, fuzzy distortion and everything in between”
- 评语：单电子管电子管过载，从温暖光泽到模糊失真，8 倍超采样、零延迟。
- 许可核查：免费使用是（完整插件，非试用）；下载直达官方；注册墙否。
- 版本：**2.16，2025-12-01**（Voxengo 全部插件页）。

### 调制

**24. TAL-Chorus-LX — TAL Software**
- 许可：专有免费软件。TAL 将其列于免费插件，直接下载、无购买步骤。来源：https://tal-software.com/products/tal-chorus-lx
- 官方下载：https://tal-software.com/products/tal-chorus-lx（Windows/macOS/Linux 压缩包已列出）
- 平台：Windows VST3 是；macOS VST3 是 + AU 是（VST2/VST3/AU/AAX/CLAP，Universal Binary 2，Apple Silicon）；Linux VST3 是（64 位 VST2 与 VST3）。核实于官网变更日志（v1.5.0：“VST3 installer for windows”“Linux VST3 support”）与 https://borncreativeaudio.com/blog/tal-chorus-lx。
- 口碑：borncreativeaudio（2026 年 11 月）：“the free chorus to install first for synths”；TAL 注明其曾用于 Nico & Vinz《Am I Wrong》的吉他。
- 评语：两钮 Juno-60 合唱；合成器、铺底与吉他的定番免费合唱。
- 许可核查：免费使用是；下载直达官方；注册墙否。**注意**：TAL 页面模板印有一行通用的 "Demo restrictions" 字样（白噪声渐起，付费插件页亦同），但无购买按钮、无序列号，KVR 列为 Free、复制保护 none——按免费软件处理；实装检查可彻底定论。
- 版本：**1.6.3（2023-06-28）**。

**25. Airwindows Consolidated — Airwindows（Chris Johnson；构建由 baconpaul 维护）**
- 定位说明：这是一个**单 VST3 内的多效果套件**（350+ 效果，含合唱、延迟、磁带、混响等），不是单一合唱插件。以下被拒条目之后，它是唯一三平台齐全的调制类选择。
- 许可：**MIT**。来源：https://www.airwindows.com/kcybercity/（“All this is free and open source under the MIT license”）
- 官方下载：https://github.com/baconpaul/airwin2rack/releases/tag/DAWPlugin（经由 airwindows.com 的 "Airwindows Consolidated Download" 链接——官方分发点；release 更新于 2026-11-22）。注意下载托管于 baconpaul 的 GitHub，Chris 在 airwindows.com 注明（“hosted by Microsoft at their expense, not me and Paul”）。
- 平台：Windows VST3 是；macOS VST3 是 + AU 是；Linux VST3 是（三平台均为 CLAP/AU/VST3/LV2；据 airwindows.com 各页，如 "kCyberCity in Airwindows Consolidated under 'Reverb' (CLAP, AU, VST3, LV2)"）。
- 口碑：https://www.airwindows.com/kcybercity/ 与 airwindows.com：“the one true way for a lot of people to use the Airwindows plugin ecosystem”，每周新构建；https://ghostnotesupply.com/blogs/magazine/best-free-saturation-plugins-for-vocals：Airwindows ToTape9 “easiest as part of Airwindows Consolidated… CLAP, VST3, AU and LV2 for macOS, Windows and Linux”
- 评语：350+ 无界面滑杆效果合于一个免费 VST3——合唱、延迟、磁带等；丑但深，且是唯一带 Linux VST3 的调制类选择。
- 许可核查：免费使用是（MIT，无限制）；下载直达官方（经 airwindows.com 链接到 GitHub release）；注册墙否（Patreon 支持，捐赠自愿）。
- 版本：**滚动构建，无版本号**（release 更新于 2026-11-22；每周新构建）。

### 母带

**26. Youlean Loudness Meter 2（免费版）— Youlean（Julijan Nikolic）**
- 许可：专有免费软件；免费版。同一安装器含免费与 Pro 版，无授权码。来源：https://youlean.co/download-youlean-loudness-meter/（“The installer is the same for the FREE and the PRO version”）；https://youlean.co/（“doesn't have a trial period… You download the FREE software”）
- 官方下载：https://youlean.co/download-youlean-loudness-meter/
- 平台：Windows VST3 是（VST2/VST3/AAX + 应用/命令行，Win 7+）；macOS VST3 是 + AU 是（VST2/VST3/AUv2/AAX，Intel + Apple Silicon，macOS 10.13+）；**Linux VST3 否**。
- 口碑：KVR Developer Challenge 2016 冠军（youlean.co 首页）；https://tissimo.co/articles/limiter-and-loudness-meter-plugins-compared-pro-l-2-youlean-and-free-tools（2026 年 11 月）：“free and never expires; every number you need, in large type; a loudness history graph”
- 评语：标准免费 LUFS/真峰值表；挂在母带总线最后别动它。
- 许可核查：免费使用是（免费版永不过期；流媒体预设、PDF 导出、深色模式、A/B 为 Pro 专属，$49 标价）；下载直达官方；注册墙否（页面上的 newsletter 注册是可选的）。
- 版本：**2.5.15**（最新稳定版，官方下载页）。

**27. Voxengo SPAN — Voxengo**
- 许可：专有免费软件。“SPAN is a free real-time FFT audio frequency spectrum analyzer”。来源：https://www.voxengo.com/product/span/
- 官方下载：https://www.voxengo.com/product/span/
- 平台：Windows VST3 是（VST/VST3/AAX）；macOS VST3 是 + AU 是（AU/VST3/AAX）；**Linux VST3 否**。核实于 https://tissimo.co/articles/limiter-and-loudness-meter-plugins-compared-pro-l-2-youlean-and-free-tools。
- 口碑：https://www.voxengo.com/group/all-vst-plugins-download/：过去一年 **234,208 次下载、218 个国家**——下载量最高的免费 Voxengo 插件；tissimo：“one free plugin for balance, peaks and stereo”
- 评语：大多数工程师留在母带上的免费频谱分析仪；FFT + EBU R128/K-system 计量 + 相关性显示集于一窗。
- 许可核查：免费使用是（完整插件；SPAN Plus 是另售付费版）；下载直达官方；注册墙否。
- 版本：**3.24，2026-04-04**（Voxengo 全部插件页）。

## 三、逐项许可核查总表

| # | 插件 | 免费使用 | 下载直达官方发布 | 注册墙/付费墙 | 备注 |
|---|---|---|---|---|---|
| 1 | Vital | 是（Basic 完整引擎） | 是 | **是：免费账号 + 首次启动登录** | 源码 GPL-3.0；预设另有许可，禁再分发 |
| 2 | Surge XT | 是，无条件 | 是 | 否 | GPL-3.0；FAQ 明确音乐归属用户 |
| 3 | Dexed | 是，无条件 | 是 | 否 | GPL-3.0；捐赠已停止 |
| 4 | Odin 2 | 是，无条件 | 是（经 Dropbox 直链） | 否 | GPLv3；下载为第三方托管 |
| 5 | Decent Sampler | 是（播放器免费） | 是 | 仅邮箱 | 个别音色库可收费 |
| 6 | TX16Wx | 是，永久乐器非试用 | 是 | 否 | Pro 功能为同二进制内付费解锁 |
| 7 | sforzando | 是，无条件 | 是 | 否 | 个别 SFZ 库可收费 |
| 8 | MT Power Drum Kit 2 | 是，完整版免费 | 是 | 否（启动页可点过） | 捐赠换注册号跳过启动页 |
| 9 | Speedrum Lite | 是 | 是 | 否 | — |
| 10 | Valhalla Supermassive | 是，完整插件 | 是 | 否 | 官网：“No strings attached” |
| 11 | TAL-Reverb-4 | 是，完整插件 | 是 | 否 | — |
| 12 | Dragonfly Reverb | 是（GPL-3.0） | 是 | 否 | 含 GPL 下商业使用 |
| 13 | Valhalla Freq Echo | 是 | 是 | 否 | 旧博客称需 $0 结账，官方已否定 |
| 14 | Voxengo Tempo Delay | 是 | 是 | 否 | 官网明确无需账号注册 |
| 15 | HY-Delay4 Free | 是（独立免费产品） | 是 | 否 | 勿与付费版试用混淆 |
| 16 | TDR Nova | 是，含商业使用 | 是 | 否 | 付费 GE 另售 |
| 17 | Luftikus | 是（MIT） | 是（社区 fork 二进制） | 否 | 二进制非原作者仓库 |
| 18 | MEqualizer | 是，功能完整非限时 | 是 | **可能要账号（来源冲突）** | 免费版有限制（无预设管理等） |
| 19 | TDR Kotelnikov | 是，完整标准版 | 是 | 否 | 付费 GE 另售 €50 |
| 20 | MJUC jr. | 是 | 是 | 否 | — |
| 21 | Rough Rider 3 | 是 | 是 | 否 | 明确不要邮箱、无 DRM |
| 22 | BYOD | 是（GPL-3.0） | 是 | 否 | 付费附加包非必需 |
| 23 | Voxengo Tube Amp | 是，完整插件 | 是 | 否 | — |
| 24 | TAL-Chorus-LX | 是 | 是 | 否 | 页面模板有“试用限制”字样，待实装确认 |
| 25 | Airwindows Consolidated | 是（MIT） | 是 | 否 | Patreon 支持，捐赠自愿 |
| 26 | Youlean Loudness Meter 2 | 是，永不过期 | 是 | 否 | Pro 功能另售 $49 |
| 27 | Voxengo SPAN | 是，完整插件 | 是 | 否 | SPAN Plus 另售 |

结论：27 个候选全部免费使用、无付费墙；其中 2 个有注册墙或疑似注册墙（Vital：账号+登录，确定；MEqualizer：可能要账号，待核实），1 个仅需邮箱（Decent Sampler），1 个下载为第三方托管（Odin 2，Dropbox 直链）。

## 四、清单格式提案：JSON

**选择 JSON，不选 TOML。**理由有三：其一，yeban 代码库已在用 JSON 与 JSON Schema（如 `schemas/mcp-tools.schema.json`），清单可直接复用既有的 schema 校验链路，无需引入新解析器；其二，Rust/JS 栈对 JSON 的解析是内置能力，TOML 则需另加依赖；其三，清单是给程序读的机器数据而非给人手写的配置，JSON 的结构化嵌套（多平台下载、双语简介）比 TOML 的表头更直观。

清单文件建议为单个 `plugins.json`，顶层含 `version`（清单本身的版本号，与插件版本分开）、`updated`（ISO 8601 日期）与 `plugins` 数组；每条一个对象。字段表如下（`*` 为必填）：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `id` | string | * | 清单内唯一标识，`kebab-case`，如 `surge-xt`；一经发布不再改名 |
| `name` | string | * | 插件显示名，如 `Surge XT` |
| `developer` | string | * | 作者/开发方，如 `Surge Synth Team` |
| `category` | string | * | 十类之一：`synthesizer` / `sampler` / `drum-machine` / `reverb` / `delay` / `eq` / `compressor` / `distortion` / `modulation` / `mastering` |
| `license` | string | * | 许可 SPDX 标识或 `freeware`，如 `GPL-3.0`、`MIT`、`freeware` |
| `license_url` | string | | 许可文本/声明页 URL |
| `version` | string \| null | * | 清单收录时核实的插件版本号；官方未说明时填 `null`，不猜 |
| `homepage` | string | * | 官网首页 URL |
| `download_page` | string | * | 官方下载页 URL（用户可直接打开的页面） |
| `intro` | object | * | 双语简介：`{ "zh": "…", "en": "…" }`，各一句 |
| `downloads` | object | * | 按平台分的下载项，键为 `windows` / `macos` / `linux`；无该平台构建时该键缺失（不要填假链接） |
| `downloads.<os>.url` | string | * | 该平台安装包直链；若官方只给下载落地页，则填落地页 URL，并在 `notes` 注明 |
| `downloads.<os>.formats` | string[] | * | 该平台提供的格式，如 `["VST3", "AU", "CLAP"]` |
| `downloads.<os>.size_bytes` | integer \| null | | 安装包字节数；官方未公布时填 `null`，打包时实测填入 |
| `downloads.<os>.sha256` | string \| null | | 安装包 SHA-256；官方提供时填入，否则 `null`（绝不编造） |
| `free_use` | boolean | * | 是否免费使用（完整功能永久免费） |
| `registration_required` | boolean | * | 下载或首次运行是否需要注册账号 |
| `registration_note` | string | | 注册墙细节，如 `需免费 Vital 账号，首次启动须登录`；无则缺失 |
| `reputation` | object[] | | 口碑证据：`[{ "label": "GitHub 4,173 stars", "url": "…" }]`，至少一条 |
| `notes` | string | | 备注：版本未说明、下载托管在第三方、二进制来自社区 fork 等 |
| `tags` | string[] | | 检索标签，如 `["wavetable", "free", "open-source"]` |

示例条目（Surge XT，全部字段均有真实来源；`size_bytes`/`sha256` 为 `null`，因为官方发布页未公布校验和、资产大小未在核查中捕获——打包时须实测填入，不得编造）：

```json
{
  "id": "surge-xt",
  "name": "Surge XT",
  "developer": "Surge Synth Team",
  "category": "synthesizer",
  "license": "GPL-3.0",
  "license_url": "https://github.com/surge-synthesizer/surge",
  "version": "1.3.4",
  "homepage": "https://surge-synthesizer.github.io/",
  "download_page": "https://surge-synthesizer.github.io/downloads/",
  "intro": {
    "zh": "最深的免费合成器工作站：12 种振荡器算法、2,800+ 预设、庞大调制系统。",
    "en": "The deepest free synth workstation: 12 oscillator algorithms, 2,800+ patches, a huge modulation system."
  },
  "downloads": {
    "windows": {
      "url": "https://surge-synthesizer.github.io/downloads/",
      "formats": ["VST3", "CLAP", "Standalone"],
      "size_bytes": null,
      "sha256": null
    },
    "macos": {
      "url": "https://surge-synthesizer.github.io/downloads/",
      "formats": ["VST3", "AU", "CLAP", "Standalone"],
      "size_bytes": null,
      "sha256": null
    },
    "linux": {
      "url": "https://surge-synthesizer.github.io/downloads/",
      "formats": ["VST3", "CLAP", "LV2", "Standalone"],
      "size_bytes": null,
      "sha256": null
    }
  },
  "free_use": true,
  "registration_required": false,
  "reputation": [
    { "label": "GitHub 4,173 stars", "url": "https://github.com/surge-synthesizer/surge" },
    { "label": "One Synth Challenge 指定音源（第 122/138/159/181 期）", "url": "https://surge-synthesizer.github.io/" }
  ],
  "notes": "下载页直链到 GitHub releases 资产；size_bytes 与 sha256 待打包时实测填入。",
  "tags": ["wavetable", "hybrid", "open-source", "free"]
}
```

校验建议（供后续实现参考，不在本任务内）：清单提交时以 JSON Schema 校验必填字段与枚举值（`category` 十类、`license` 限 SPDX 或 `freeware`）；`downloads` 每个平台的 `url` 必须能打开（打包流水线做链接健康检查）；`sha256` 非空时必须为 64 位十六进制；`version` 为 `null` 时清单 UI 应显示“版本未说明”，不得显示猜测值。

## 五、排除清单

以下插件看着热门，但因许可、注册墙、停更或无 VST3 构建被排除。每条均有来源链接。

| # | 插件 | 排除理由 | 来源 |
|---|---|---|---|
| 1 | Spitfire Audio LABS | 免费但**注册墙 + 专有安装器**：须注册免费 Spitfire 账号并安装 Spitfire Audio App 才能下载安装各乐器，无直接官方下载链接；且为采样器平台而非单一插件，不符合“下载直达官方发布”的收录口径 | https://bedroomproducersblog.com/2018/06/01/spitfire-audio-labs/（“It's completely free to download and use, as long as you register for a Spitfire Audio user account”；“You should first download the Spitfire Audio app which will then fully handle the installation”） |
| 2 | Native Instruments Kontakt Player | 免费播放器但**注册墙 + 专有安装器**：须创建 Native ID 并经 Native Access 安装与授权；且大多数免费/廉价音色库明确要求付费完整版 Kontakt，免费播放器能加载的库有限 | https://www.native-instruments.com/blogs/blog/getting-started-with-kontakt（“Native Instruments products are installed via the free Native Access software, which requires an account called Native ID”） |
| 3 | Xfer Serum 2 | **付费商业插件**：新购 $249，仅 Serum 1 老用户免费升级；免费的只是 15 分钟试用版 | https://www.veena.studio/help/is-serum-free（“Serum 2 is $249 on Xfer's own store”；试用 “limited to 15 minutes”） |
| 4 | Arturia Analog Lab Play | 免费但**注册墙 + 专有安装器**：首次打开须注册/登录 Arturia 账号取许可证，经 Arturia Software Center 安装激活 | https://support.arturia.com/hc/en-us/articles/11024337637916-Analog-Lab-Play-Registration-and-Activation（打开即登录弹窗，未注册须建账号并验证邮箱） |
| 5 | Waves Free Plugin Pack | 免费但**注册墙 + 专有安装器**：须 Waves 账号领许可证，经 Waves Central 安装激活；许可限每账号一次注册、一台电脑 | https://bedroomproducersblog.com/2025/04/21/waves-free-plugin-pack/（“You'll need a Waves account and the Waves Central app to install the plugins”） |
| 6 | Sitala（Decomposer） | **免费版无 VST3**：免费 1.0.9 构建仅有 VST/AU/AAX/Standalone；VST3 与 Apple Silicon 原生为付费 2.x 功能（$20） | https://decomposer.de/sitala/（“This release [2.1.2] requires a license. Buy one for $20 here. Our old version is still available for free.”；格式列表无 VST3） |
| 7 | Grace（One Small Clue） | **无 VST3、仅 Windows**：老式 VST2 插件，无 macOS/Linux 原生版 | https://www.musicianwave.com/best-free-sampler-vst-plugins/（“This is an older VST plugin… there is no native macOS or Linux version”） |
| 8 | TAL-Dub-3（TAL Software） | **无可核实的 VST3 构建**：各来源只列 VST/AU；推测的官网页 https://tal-software.com/products/tal-dub-3 返回 404，无可用的官方下载地址 | KVR 产品页（v0.95，VST + AU）；官网 404 已核实 |
| 9 | EasyQ | **无 VST3**：独立插件仅为 32 位 Windows VST2；其 EQ 引擎仅存于 RS-MET ToolChain（Windows VST2 64 位 / macOS AU） | https://soundshockaudio.com/easyq/（“The standalone EasyQ plugin is a 32-bit Windows VST”） |
| 10 | Chow Centaur（ChowDSP） | **VST3 未经官方来源确认**：README 只列 Standalone/VST/AU/LV2（https://github.com/jatinchowdhury18/KlonCentaur，387 stars）；仅第三方 Equipboard 称有 VST3。需核对 GitHub 发布资产后方可重新纳入 | https://github.com/jatinchowdhury18/KlonCentaur |
| 11 | TSE BOD（TSE Audio） | **无 VST3、疑似停更**：官网只列 Windows VST/AAX 与 Mac VST2/AU/AAX（v2.1.0 时代，OS X 10.8） | https://www.tseaudio.com/software/tseBOD |
| 12 | HY-TP2（HY-Plugins） | **无 VST3、停更**：VST/AU only，v1.0.1（2018 年 2 月），经 BPB 的 Gumroad 托管，无 Linux | https://bedroomproducersblog.com/2018/01/11/hy-plugins-tp2/ |
| 13 | MChorus（MeldaProduction） | **不在免费套装内**：当前 MFreeFXBundle 页（已打开）列出的 38 个效果中无合唱（只有 MFlanger/MPhaser）；MChorusMB 为付费产品 | https://www.meldaproduction.com/MFreeFXBundle |
| 14 | Molot（VladG Sound） | **无 VST3、仅 Windows**：VST2 only，Windows 为主（Mac 仅 32 位旧版） | BPB 压缩器对照表（已打开） |
| 15 | OrilRiver | **未入选（非硬性排除）**：有 Win/Mac VST3 且口碑好，但开发已停滞，Mac 构建仅 Intel（Apple Silicon 靠 Rosetta，而苹果在 macOS 27 后逐步取消 Rosetta），无 Linux 构建，且无可核实的官方下载地址（BPB 的下载链接经 KVR 而非开发者站） | https://bedroomproducersblog.com/free-vst-plugins/reverb/ |

另：**不存在名为 "Chow Distortion" 的产品**——ChowDSP 的失真插件是 BYOD，已列入候选第 22 项；**GSat+ 是 TBProAudio 的产品，不是 Voxengo 的**（见附录备选）。

## 附录：已核实备选（未列入首期 27 个，留待第二期）

| 插件 | 作者 | 类别 | 许可 | 下载 | 一句话 |
|---|---|---|---|---|---|
| DC1A | Klanghelm | 压缩 | 专有免费，v3.5.0 | https://klanghelm.com/contents/products/DC1A.php | 双旋钮特色压缩，带并行混合与负压缩比，Win/Mac 有 VST3，无 Linux |
| GSat+ | TBProAudio | 失真/饱和 | 专有免费，v1.3.12（2026-10-18） | https://www.tbproaudio.de/download（"Free Products"） | 电子管饱和，奇偶谐波独立控制；Win/Mac 有 VST3，无 Linux |
| dpMeter5 | TBProAudio | 母带 | 专有免费 | https://www.tbproaudio.de/download（"Free Products"） | 精准 LUFS/真峰值表，可把测量写成自动化；Win/Mac 有 VST3，无 Linux |
| MLoudnessAnalyzer | MeldaProduction | 母带 | 专有免费（含于 MFreeFXBundle） | https://www.meldaproduction.com/MFreeFXBundle | 能用的 LUFS 表，但**注册墙是**（经 MPluginManager 安装，官方指南含 MeldaProduction 账号登录）；免费版有红色升级提醒、预设管理等功能被付费墙挡住 |

## 诚实缺口

- **无实装验证**：本机无显示、无 GUI，未安装、未运行任何插件。所有“免费使用/无注册墙”的结论来自官方页面文字与第三方盘点，不是实装结果。以下三处建议打包/上架前实装复核：(1) TAL-Chorus-LX 页面模板的 "Demo restrictions" 字样；(2) MEqualizer/MLoudnessAnalyzer 是否真要 MeldaProduction 账号登录（二级来源冲突）；(3) Vital 首次启动登录行为。
- **版本与体积未全**：Vital、MT Power Drum Kit 2、MJUC jr.、Rough Rider 3、BYOD、HY-Delay4 Free、MEqualizer 等的版本号在官方页面未说明，已如实标“未说明”而非猜测；`size_bytes`/`sha256` 在格式示例中为 `null`，因官方发布页普遍不公布校验和，需打包时实测填入。
- **部分平台信息为二级来源**：MEqualizer 的 Linux VST3、MT Power Drum Kit 2 的 Linux VST3、Dexed 的 VST3（官网功能列表过时，以变更日志为准）已在各条中标注；Luftikus 的 macOS/Windows 二进制来自社区 fork（apresta/luftikus），非原作者仓库。
- **未调查**：DrumTROOP（鼓机）与 Protoverb（混响）未核查——名额已满，不列入也不作排除结论；OrilRiver 见排除清单第 15 条。
- **口碑证据的时效**：GitHub stars 数与下载统计为 2026-11-27 核实当日值，会随时间变化；清单上架后应定期复核链接健康度。
