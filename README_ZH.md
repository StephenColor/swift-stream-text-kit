![StreamTextKit](assets/banner.svg)

# StreamTextKit

**一个 token 一个 token 到达，也一帧都不掉。**

几乎所有带 AI 对话的 App，每来一个 token 就把整段回答重新解析一遍。一段话看不出来，
一屏内容就开始掉帧：文字存储整段重写、TextKit 全部重排、滚动条跳回底部、光标闪一下。
StreamTextKit 把这件事做成增量的——**只重解析正在写的那个块、只重建那一块的富文本、
只重测那一块的高度、只对文字存储做一次稀疏替换。**

纯 Swift · UIKit · iOS 15+ · 零依赖 · 零 SwiftUI · iOS 16+ 走 TextKit 2，
iOS 15 走 TextKit 1 · Swift 6 严格并发零警告

**[English](README.md) · [中文](README_ZH.md)**

---

## 一个 token 的成本

| 普通聊天界面，每个 token | StreamTextKit，每个 token |
|---|---|
| 重新解析整段回答 | 只重解析**正在写的那个块** |
| 重建整篇文档的富文本 | 只重建**一块** |
| 重新测量所有高度 | 只测**一块**，其余命中缓存 |
| 替换整个 `NSTextStorage` | 只替换**变化的尾部** |
| 强行把滚动拉到底部 | 读者在底部时才开始跟随 |

![一个 token 的成本](assets/01-streaming.png)

解析器把每个已完成的块当作不可变值。渲染器、高度缓存、文字视图全都依赖这一条不变式，
测试套件也正是证明它：把同一篇文档按**单字符**喂进去，得到的块、行内样式和文字，必须
与一次性解析完全一致。

```swift
import StreamTextKit

final class ChatViewController: UIViewController {
    private let text = StreamTextView(theme: .dark)

    override func viewDidLoad() {
        super.viewDidLoad()
        text.frame = view.bounds
        text.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        view.addSubview(text)
        text.isStreaming = true          // 末尾光标 + 自动跟随底部
    }

    func receive(_ token: String) {
        text.append(token)               // Markdown、emoji、代码块直接喂
    }

    func complete() {
        text.finishStreaming()
    }
}
```

## 包里有什么

**`MarkdownStreamParser`** —— 标题、带语言标记的代码块、引用、有序/无序/任务列表
（支持缩进嵌套）、分隔线、软换行与硬换行，以及行内的粗体、斜体、粗斜体、行内代码、
删除线、链接和转义。还没配对的标记会照常显示，配对一到立刻变成样式范围——写到一半的
`**` 不会把后面的文字吃掉。已完成的块永远保留自己的 `MarkdownBlockID`。

![流水线](assets/02-incremental.png)

**`MarkdownAttributedRenderer`** —— 一块生成一份富文本：主题字体（支持动态字体）、
代码的语言标签与语法配色、引用的竖线、列表的悬挂缩进。

**`CodeHighlighter`** —— 词法分析，不是正则。Swift、JavaScript/TypeScript、Python、
JSON、shell、SQL：关键字、类型、带转义的字符串、三引号与模板字符串、带进制前缀的数字、
行注释与块注释、属性与函数调用。

![代码高亮](assets/04-code.png)

**`StreamTextLayoutEngine`** —— 带块级缓存的高度计算。iOS 16+ 用 TextKit 2、iOS 15 用
TextKit 1，都不需要窗口。已关闭的块直接命中缓存，只有正在写的块需要重测。

**`StreamTextView`** —— 底下是 `UITextView`（选中、链接、无障碍、动态字体、系统文字
引擎），上面加增量写入、更新时保持选中、读者一拖动就停止跟随到底部再恢复，以及一个
可选的光标：它是子视图而不是字符，所以 `documentText` 就是“复制”按钮应该复制的内容。

**`StreamTextEngine`**（actor）+ **`StreamTextPacer`** —— 解析离开主线程，以
`AsyncStream<MarkdownDocumentUpdate>` 发布，每个主循环回合最多写一次。

## 实测，而非估计

| 基准 | 做什么 | 均值（XCTClockMetric） | 峰值内存 |
|---|---|---|---|
| 流式解析 | 12 KB 回答按 16 字符增量喂入 | **12.0 ms**（RSD 8.3%） | 32.0 MB |
| 增量排版 | 120 块里只改 1 块，宽度 345 | **92 µs**（RSD 18.3%） | 32.2 MB |
| 富文本重建 | 120 块全量重建 | **2.0 ms**（RSD 3.1%） | 45.7 MB |
| 代码高亮 | 160 行 Swift | **3.0 ms**（RSD 2.6%） | 31.9 MB |
| 视图写入 | 向真实 `UITextView` 写入 110 个 token | **合计 50.0 ms，约 0.45 ms/次** | 35.9 MB |

所有数字都由 `tool/extract_metrics.py` 从 CI 日志里解析，`assets/03-benchmarks.png`
也是用这份数据渲染的，截图不会和 CPU 实际做的事脱节。

![性能](assets/03-benchmarks.png)

## 真实 Apple 工具链验真

最近一次验真：Run [`48284820600`](https://github.com/StephenColor/swift-kits-ci/actions/runs/48284820600) — `success`（三个包全绿）

| 包 | 测试 | 警告 | 基准（XCTClockMetric） |
|---|---|---|---|
| `swift-stream-text-kit` | **196 项执行，0 失败**（4.7 s） | **0** | 解析 12.0 ms · 排版 92 µs · 富文本 2.0 ms · 高亮 3.0 ms · 视图写入 50.0 ms / 110 次 |

工具链：Xcode 26.6、Apple Swift 6.3.3、`macos-latest` + iOS 模拟器；参数
`-strict-concurrency=complete -warnings-as-errors`。同一次运行还会编译、安装、启动演示 App
并截图。

同一套 CI 还会编译、安装、启动并截图包内的演示 App（`Examples/StreamTextDemo`），
所以“能编译但跑不起来”的改动无法上线。

![演示 App](assets/06-demo.png)

## 支持的 Markdown

一个有文档的 GFM 子集——模型输出真正会用的那部分。标题、代码块、引用、列表、任务列表、
分隔线、粗体/斜体/粗斜体、行内代码、删除线、链接、图片和转义。刻意不支持：setext 标题
（那要改写已完成的块）、引用式链接、原生 HTML、表格。不认识的内容一律原样作为文字保留。

## 环境要求

* iOS 15.0+、Swift 5.9+、Xcode 15+
* 零第三方依赖（`Foundation`、`UIKit`、`QuartzCore`）
* 零 SwiftUI

## 已验证测试与已修 Bug 日志

- **测试套件 —— 196 项测试：通过 196、跳过 0、失败 0。** GitHub Actions run `48284820600`（commit `bcc2e4b`）、Xcode 26.6 / Swift 6.3.3、iOS 模拟器、`-strict-concurrency=complete -warnings-as-errors` —— 0 条 Swift 警告。
- **测试全绿之后才抓出并修掉的真 Bug：11 个** —— 解析 · TextKit · 流式渲染。
- **Bug 日志摘录（据审计记录译出）：**

> 流结束时（结尾没有换行）的闭合围栏被当成代码内容渲染了出来；1...2 多出了一个幽灵“.2”；CRLF 文档变成一整行（因为 `"\r\n"` 是一个 Swift Character）；嵌套的粗体与斜体互相覆盖。

以上数字与公开的 [2026 归档站](https://stephencolor.github.io/ios-flutter-2026-archive/) 一致：十款 Swift/UIKit 套件合计 2,133 项测试、45 个真 Bug（2026 年 12 月审计）。

## 已知局限 / 不在范围内

- **本仓库是展示页，不是商品本身。** 这里只有 README、授权、架构图与截图；完整 Swift 包源码、196 项 XCTest 套件与 `Examples/StreamTextDemo` 都在付费压缩包里。本仓没有任何 `.swift` 文件。
- **技术栈：** 纯 Swift / UIKit，iOS 15+，Swift 5.9+；iOS 16+ 用 TextKit 2，iOS 15 用 TextKit 1；仅 Foundation + UIKit + QuartzCore —— 零 SwiftUI、零第三方依赖。
- **Markdown 是有文档的 GFM 子集，不是完整 Markdown。** 有意不支持：setext 标题、引用式链接、原始 HTML 与表格；识别不了的内容按可见文本保留。
- **语法高亮只覆盖六种语言：** Swift、JavaScript/TypeScript、Python、JSON、shell 与 SQL。
- **它只负责渲染文本，不连模型、不管会话。** 解析在主 actor 之外运行，视图每个主循环轮次最多写一次；流式传输、工具调用与持久化由你负责。
- **演示在 CI 中构建：** 同一个 job 会构建、安装、启动并截图 `Examples/StreamTextDemo`；基准是 GitHub Actions macOS runner + iOS 模拟器上的 `XCTClockMetric` 数字。

## 购买前须知（FAQ）

**压缩包里有什么？买之前能先试用吗？**
Gumroad 压缩包里是完整 Swift 包源码、196 项 XCTest 套件、`Examples/StreamTextDemo`（自带 Xcode 工程）、中英文 README 与商业授权（此 ZIP 不含 CHANGELOG）。本仓库展示的是 README、架构图与截图 —— 没有源码。

**拿到的是什么授权？能用在客户项目里吗？**
商业授权，一次买断：可用于不限数量的自有、运营或作为客户外包项目交付的 App，可修改、可闭源发布；不得转售或再分发源码。完整条款见 `LICENSE-COMMERCIAL.md`。

**退款、支付方式和全家桶怎么算？**
30 天退款保证 —— 回复 Gumroad 收据即可退款。Gumroad 结账目前仅支持银行卡付款，结账页不提供 PayPal。也可以看 [Swift/UIKit 10-in-1 全家桶](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit-bundle)：十款一起 **$19.90**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试：2,130 通过、3 跳过、0 失败、0 警告 · 30 天退款）。

## 获取

完整源码、测试套件与演示 App 在 Gumroad 上，一次买断（**$2.90**），商业授权；也可在 [Codester 以 $15 购买](https://www.codester.com/items/79097/)：

**[StreamTextKit for iOS — 增量流式文字引擎](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit)**

这个仓库是公开展示页：文档、截图和 API 导览，不含任何源码。

## 同系列套件

十款 UIKit 套件同一套规则：纯 Swift、不用 SwiftUI、零第三方依赖，每个数字都由 `macos-latest` 上的 `XCTMetric` 实测；Gumroad 各 `$2.90`，前三款另有 Codester `$15`：

| 套件 | 是什么 | 购买 |
| --- | --- | --- |
| **AsyncFeedKit** | 后台 CoreText 排版、ImageIO 降采样与单飞解码池，让信息流不卡顿。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | 一个 actor 掌管 token、刷新航班与钥匙串，一百个并发 `401` 只换一次 token。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit**（本套件） | 面向逐 token AI 文本的 TextKit 2 增量排版：一个块重解析、一次写进文本存储。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | 离线优先的 iOS REST 写入队列：WAL 持久化、幂等重放、合并、退避与 409 冲突处理。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **VoiceSessionKit** | iOS 实时语音会话引擎：会话状态机、打断策略、零分配 PCM 环形缓冲、vDSP 频谱、能量 VAD 与 UIKit 控件。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **ResumableUploadKit** | 经得起断网与 App 被杀的大文件断点续传：actor 协调器拒绝陈旧结果、流式分片 SHA-256/MD5/CRC-32、自适应分片、双槽位防崩溃清单与 UIKit 进度中心。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **SheetPhysicsKit** | 物理驱动的底部弹窗：闭式解弹簧、带精确反解的橡皮筋、UIScrollView 同款投影与 `snapBias`、带 generation 令牌的状态机、嵌套滚动仲裁器、键盘 + intrinsic 档位、Reduce Motion / VoiceOver 与纯 UIKit 转场层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **AgendaGridKit** | 扛得住夏令时、重叠与真实拖拽的日历时间轴：显式 Calendar 时间轴（23 h / 25 h 日）、带列宽扩展的重叠簇、带 `+N more` 的全天横幅、O(log N + K) 区间索引、吸附策略、generation 令牌异步提交 + 撤销/重做、可回收的可访问 UIKit 层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **TileCropKit** | 大图分片：EXIF 感知金字塔 + 缩放滞回、旋转视口 SAT 分片选择、带字节上限 LRU 与 generation 令牌的 actor 解码池、闭式内接裁剪几何、拖动合并撤销、分条带 PNG/JPEG/HEIC 导出与纯 UIKit 裁剪层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |
| **BiometricLockKit** | 像系统那样锁住 App：Face ID / Touch ID 与录入变更检测、加盐 150,000 轮 PBKDF2 PIN 与常数时间比对、无视改时钟的退避限制器、generation 令牌锁状态、切后台隐私遮罩与可访问的纯 UIKit 锁屏（200 项测试、0 警告）。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit) |

> **想要全部 10 款？** 直接入手 **[Swift/UIKit 10-in-1 全家桶 — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-stream-text-kit-bundle)**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试、0 失败、0 警告 · 30 天退款）。
