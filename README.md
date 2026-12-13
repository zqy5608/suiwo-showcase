# 随握输入法 Suiwo

[English](#english) · [中文](#中文)

<p align="center">
  <a href="https://suiwo.asyncotter.com"><img src="screenshots/icon-180.png" alt="随握输入法" width="96"></a>
</p>

<p align="center"><strong>怎么握，就怎么排。</strong></p>

<p align="center">A Chinese keyboard for the foldable iPhone Duo. Closed, the keys arc along your thumb. Open, the keyboard splits around the hinge.</p>

<p align="center">
  <img alt="Platform: iOS" src="https://img.shields.io/badge/platform-iOS-111111">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white">
  <img alt="Status: coming to the App Store" src="https://img.shields.io/badge/status-coming%20to%20the%20App%20Store-C47B2B">
  <img alt="Source: closed" src="https://img.shields.io/badge/source-closed-555555">
</p>

<p align="center">Coming to the App Store. Requires iOS 18 or later.<br>即将在 App Store 上架，需要 iOS 18 或更新的系统。</p>

The product site does not publish an App Store URL yet, so this page does not link to one.

## Screenshots · 截图

Photos below are the keyboard images published on [suiwo.asyncotter.com](https://suiwo.asyncotter.com). They are copied here unchanged.

| Closed, both hands · 合上，双手 | Closed, right hand · 合上，右手 |
| :---: | :---: |
| <img src="screenshots/keyboard-two-hands.jpg" alt="合上竖屏、双手握持时的键盘，和系统键盘的排法一样" width="420"> | <img src="screenshots/keyboard-right-hand.jpg" alt="合上竖屏、右手握持时的键盘：按键靠右，沿拇指弯成弧形" width="420"> |
| Same arrangement as the system keyboard.<br>和系统键盘一样的排法，换过来不用重新适应。 | Keys sit toward the hand you hold with and arc along the thumb. Farther keys grow. Curve and size are adjustable.<br>按键靠向握持的一侧，沿拇指弯曲，远处的键会放大。弯多少、放多大都能调。 |

| Open, landscape · 展开，横屏 |
| :---: |
| <img src="screenshots/keyboard-unfolded.jpg" alt="展开横屏时的键盘：分成左右两半，中间空出折痕的位置" width="720"> |
| The keyboard splits into two halves. Each thumb takes one side, and the middle stays clear of the hinge.<br>键盘分成左右两半，两只拇指各管一边，中间让开折痕。 |

| Typewriter skin · 打字机皮肤 |
| :---: |
| <img src="screenshots/keyboard-typewriter.jpg" alt="打字机皮肤：深色底，圆形金属圈键帽，键后有连杆，删除键是红色的" width="520"> |
| Round keycaps, metal rings, and type bars. A key sinks, then springs back. The key sound is a recording of a typewriter.<br>圆形键帽、金属圈和连杆，按下去会沉一下再弹回来，按键音是打字机的录音。 |

### TODO — shots the public site does not have

The site describes the views below and does not picture them. This repository does not add stand-ins, mockups, or generated images for any of them.

- Left-hand arc layout
- 9-key Pinyin, handwriting, and Wubi keyboards
- Classic and Mint skins (Typewriter is the only skin pictured)
- The in-app skin editor
- User-dictionary and custom-phrase screens
- Contact heatmap and the typing test
- The AI assistant panel
- A full device frame, or an App Store product page

网站描述了下面这些界面，但没有配图。本仓库不补效果图，也不用生成图片代替。

- 左手弧形布局
- 九宫格拼音、手写、五笔键盘
- 经典皮肤和薄荷皮肤（网站只展示了打字机皮肤）
- App 内的皮肤编辑器
- 用户词库和自定义短语页面
- 落点云图和打字测试
- AI 助手面板
- 整机外框，或 App Store 产品页

## English

随握输入法 (Suiwo) is a Chinese keyboard made for the foldable iPhone Duo. Hold the phone closed and type with one hand: the keys bend into an arc along your thumb. Open it and the keyboard splits into left and right halves, leaving the hinge clear.

It ships as an iPhone app together with the keyboard iOS lists as 随握拼音. You add that keyboard in Settings → General → Keyboard → Keyboards. It needs iOS 18 or later. The [product site](https://suiwo.asyncotter.com) says it is on its way to the App Store.

### Feature highlights

**Folds, rotates, and changes hands.**
Closed portrait, closed landscape, open portrait, and open landscape each keep their own layout, and the keyboard switches when the phone folds or rotates. While typing, hold 「123」 to move between both hands, the right hand, and the left hand. In one-handed mode the empty side has buttons to swap hands or return to both.

Both-hands mode can split into two halves (automatically, always, or never), arc along the thumbs, and enlarge distant keys. One-handed mode adjusts how far the arc bends, how far the keys sit from the screen edge, and how much the far keys grow. Width and height are separate. The candidate bar keeps its height.

**Four ways to type.**
26-key Pinyin, 9-key Pinyin, handwriting, and Wubi 86. Switch from the toolbar, or from the Input page in the app. On the 9-key layout each key stands for three or four letters, and a swipe up types a digit. Handwriting is recognized on the iPhone, with no network; one character at a time works best.

**Two Pinyin engines, one dictionary.**
26-key Pinyin can use the open-source Rime engine, or the engine written for Suiwo. The in-house engine supports whole-sentence conversion, abbreviated Pinyin (简拼), and fuzzy Pinyin. Both engines read the same dictionary. The choice takes effect the next time the keyboard appears.

Fuzzy Pinyin is one switch under Input → Input habits. It treats these pairs as the same: z/zh, c/ch, s/sh, n/l, f/h, r/l, an/ang, en/eng, in/ing, ian/iang, and uan/uang. After a change, the next time the keyboard appears can take a few seconds.

**It remembers where you tap.**
The keyboard records where each letter key is usually pressed, separately for each grip and for folded versus open. After a little more than a hundred taps, a hit that lands between two keys goes to the one you more likely meant. The app draws a contact heatmap. A typing test — about ten everyday phrases, roughly 260 letters, on the same keyboard — can hand those contact points to the keyboard immediately.

**A lexicon that learns.**
Chosen words rank higher next time. Characters you pick separately are stored as one new word, so the next time you type that spelling it is a single candidate. You can attach a custom phrase to a letter code, and it ranks first (type `dz`, get an address, commit it with space). Import reads a Rime dictionary (`.dict.yaml`), Rime `custom_phrase.txt`, a Sogou cell dictionary (`.scel`), CC-CEDICT, or a plain word list. Learned words export back to a Rime dictionary. Long-press a candidate to make the keyboard forget that word.

**Skins and key sounds.**
Three skins are built in: Classic, Typewriter, and Mint. You can make your own in the app — color, keycap shape, type, background, key art, key sound, and the press animation — and share it as a `.suiwoskin` file. The skins page documents the package, including a sample skin named 纸笺. Built-in sounds include soft, wood, crisp, and a typewriter recording (the return key rings). Your own sounds are an option too. The phone's mute switch silences the keys.

**An AI assistant you can leave off.**
It is off by default. Turn it on for polish, correction, continuation, and translation between Chinese and English. Apple's on-device model keeps the text on the phone; it needs an iPhone that supports Apple Intelligence, turned on in Settings. iPhones bought in mainland China are not supported for that model today. You can instead point it at your own OpenAI-compatible service (an address, a model name, and an API key; a service on the local network can omit the key). You can add an action of your own: a name, an instruction, and whether the result replaces the original text or follows it. An optional inline suggestion while you type Pinyin is off by default. With your own service, that mode sends the spelling in progress, the first eight candidates, and up to 100 characters before the cursor to the address you set. After a word is committed it can ask that service for a continuation from up to 200 characters before the cursor. With Apple's on-device model, the same text stays on the phone.

### Why it's interesting

The layout is stored four times — closed or open, portrait or landscape — and follows the phone. One-handed mode lays the keys along an arc that follows the thumb, and enlarges the keys farther from it. Open landscape gives each thumb its own half and leaves the hinge empty. The candidate bar still runs the full width. In that orientation iOS offers a third-party keyboard less than the full screen width, so the two halves stop short of the outer edges. The guide describes that limit as the system's.

26-key Pinyin is two engines on one dictionary: Rime, and an in-house engine with whole-sentence conversion, abbreviated Pinyin, and fuzzy Pinyin. There is one word list for both.

Touch adaptation is per letter key, per grip, and per fold state. The heatmap and a short typing test live in the app, so the model can be inspected and calibrated on purpose.

Handwriting uses the iPhone's built-in recognizer on the device. The lexicon, skins, and settings stay on the phone. There is no account, no analytics, no advertising, and no server of Suiwo's own. The AI assistant stays off until you enable it. The on-device Apple model never sends the text out. Text leaves the phone only when you have filled in your own service address and you use that service.

Skins are edited in the app and can be packed into a `.suiwoskin` file for someone else to import. The field-by-field description stays on the [skins page](https://suiwo.asyncotter.com/skins.html).

Wubi 86 commits automatically when a four-code sequence has a single candidate, and `z` can stand in for any one code. The bundled table comes from [rime-wubi](https://github.com/rime/rime-wubi) 0.7 (LGPL-3.0). Suiwo converted it into its own table format. The product site publishes the upstream file, the conversion script, and the converted table, which that license requires: [五笔码表源文件](https://suiwo.asyncotter.com/source/). You can replace the table from the app. This repository does not include the table or the script. Other open-source components are credited inside the app, on the home screen, under 开源组件与素材.

### On iOS

Full Access is optional. Pinyin, 9-key, handwriting, Wubi, skins, and the lexicon work without it. Key sounds, haptics, the clipboard chip, the contact heatmap, the list of learned words inside the app, and a user-configured AI service need it. With Full Access on, the keyboard still does not send what you type to Suiwo.

Password fields and phone-number fields stay on the system keyboard. A field that only wants digits switches 随握拼音 to a number pad. In an email or URL field the keyboard switches to English on its own, and switches back when you leave.

### Privacy

The [privacy policy](https://suiwo.asyncotter.com/privacy.html) (effective 13 December 2026) says Suiwo collects nothing: no account, no analytics, no ads, and no server of its own. What you type is converted on the phone. The lexicon, tap habits, skins, and settings live on the phone and leave with the app when you delete it.

The only networked feature is the AI assistant, and it is off by default. Text is sent only to a service address you entered, and only while you use it. An API key you enter is stored in the iPhone Keychain.

### Links

| | |
| --- | --- |
| Website | https://suiwo.asyncotter.com |
| Guide | https://suiwo.asyncotter.com/guide.html |
| Making a skin | https://suiwo.asyncotter.com/skins.html |
| Support | https://suiwo.asyncotter.com/support.html |
| Privacy policy | https://suiwo.asyncotter.com/privacy.html |
| Wubi table sources | https://suiwo.asyncotter.com/source/ |
| Issues for this repository | https://github.com/zqy5608/suiwo-showcase/issues |
| Release notes | [RELEASE_NOTES.md](RELEASE_NOTES.md) |

Product support, as published on the support page: [suiwo-support@asyncotter.com](mailto:suiwo-support@asyncotter.com).

Bug reports and feature requests for the product are tracked with GitHub Issues on this repository. A report is more useful with the iPhone model, the iOS version, the Suiwo version (bottom of the app home screen), and the app you were typing in. Please leave passwords, API keys, and private text out of the issue.

### About the source

随握输入法 is a commercial product. Its source code stays private. This repository is the public showcase: the introduction, screenshots, release notes, and issue tracking. It does not contain the app project, build files, or internal documentation.

The images and the wording above follow the public product site. They were not taken from the private codebase.

### Author

Qingyi Zhao (Daniel) — full-stack and AI product engineer.

- GitHub: https://github.com/zqy5608
- LinkedIn: https://www.linkedin.com/in/qingyi-zhao

### Rights

Text and images in this repository are © 2026 Qingyi Zhao, all rights reserved. There is no open-source license, because this repository has no source code to license. See [LICENSE](LICENSE).

### Image sources

Downloaded unchanged from the product site on 13 December 2026. Nothing here is a mockup or a generated stand-in.

| File | Published as |
| --- | --- |
| [screenshots/icon-180.png](screenshots/icon-180.png) | https://suiwo.asyncotter.com/images/icon-180.png (apple-touch-icon, 180×180) |
| [screenshots/icon-64.png](screenshots/icon-64.png) | https://suiwo.asyncotter.com/images/icon-64.png (site icon, 64×64) |
| [screenshots/keyboard-two-hands.jpg](screenshots/keyboard-two-hands.jpg) | https://suiwo.asyncotter.com/images/keyboard-two.jpg (1100×628) |
| [screenshots/keyboard-right-hand.jpg](screenshots/keyboard-right-hand.jpg) | https://suiwo.asyncotter.com/images/keyboard-right.jpg (1100×751) |
| [screenshots/keyboard-unfolded.jpg](screenshots/keyboard-unfolded.jpg) | https://suiwo.asyncotter.com/images/keyboard-open.jpg (1100×380) |
| [screenshots/keyboard-typewriter.jpg](screenshots/keyboard-typewriter.jpg) | https://suiwo.asyncotter.com/images/keyboard-typewriter.jpg (1100×673) |

## 中文

随握输入法是为可折叠的 iPhone Duo 做的中文输入法。合上时单手打，按键沿着拇指弯成一道弧；展开时键盘分成左右两半，让开中间的折痕。

它是一个 iPhone App，带有系统里显示为「随握拼音」的键盘。在「设置 › 通用 › 键盘 › 键盘」里点「添加新键盘…」，选「随握输入法」。需要 iOS 18 或更新的系统。[产品网站](https://suiwo.asyncotter.com)写的是即将在 App Store 上架。网站还没有给出 App Store 链接，所以这里也不放。

### 功能

**合上、展开、换只手，键盘跟着变。**
合上竖屏、合上横屏、展开竖屏、展开横屏各存一套布局，折叠或旋转时自动换用。打字时按住「123」，在双手、右手、左手之间切换。单手时，空出的一侧有换手和恢复双手的按钮。

双手可以分成左右两半（自动、总是、从不），可以沿拇指弯曲，远处的键可以放大。单手可以调弯曲程度、离屏幕边缘的距离，以及远处的键放大多少。宽度和高度分开调。候选栏的高度不变。

**四种输入方式。**
26 键拼音、九宫格拼音、手写和五笔 86，在工具栏上或 App 的「输入」页切换。九宫格每个键代表三四个字母，往上划输入数字。手写用 iPhone 自带的文字识别，在手机上完成，不联网；一次写一个字效果最好。

**两个拼音引擎，同一份词典。**
26 键拼音可以选成熟的开源 Rime 引擎，或者随握自己写的引擎。自己的引擎支持整句转换、简拼和模糊拼音。两个引擎用同一份词典，下次弹出键盘时生效。

模糊拼音在「输入 › 输入习惯」里作为一个开关。它把这些读音当成同一组：z = zh、c = ch、s = sh、n = l、f = h、r = l、an = ang、en = eng、in = ing、ian = iang、uan = uang。改了以后，下次弹出键盘会慢几秒。

**记住你按在哪。**
键盘记下每个字母键平时被按在哪里，按握法、以及合上还是展开分开记。攒够一百多次以后，按在两个键中间时，会判给更可能想按的那个键。App 里能看落点云图。打字测试用同一套键盘打大约 10 句常用语、约 260 个字母，可以把这次的落点直接交给键盘。

**越用越顺手的词库。**
选过的词下次排得更靠前。几个字分开选出来，会存成一个新词，下次打同样的拼音直接出这个词。可以给一段文字配字母编码，打出来时排在候选第一位，比如打 `dz` 出地址，按空格上屏。导入能读 Rime 词典（`.dict.yaml`）、Rime 的 `custom_phrase.txt`、搜狗细胞词库（`.scel`）、CC-CEDICT，以及每行一个词的纯文本词表。学到的词可以导出成 Rime 词典。长按一个候选，可以让键盘忘掉这个词。

**皮肤和按键音。**
自带经典、打字机、薄荷三套皮肤。可以在 App 里自己做：颜色、键帽形状、字体、背景图、按键贴图、按键音和按下效果，并打包成 `.suiwoskin` 分享。做法和示例皮肤「纸笺」在[皮肤制作](https://suiwo.asyncotter.com/skins.html)。内置音色有柔和、木质、清脆，以及打字机录音（换行是铃声），也可以用自己的音效。手机静音时按键不响。

**AI 助手，可以不开。**
默认关闭。打开后可以润色、纠错、续写、中英互译。Apple 本机模型在手机上处理文字，不联网，需要支持 Apple 智能的 iPhone，并在系统设置里打开；在中国大陆购买的设备目前不支持这套模型。也可以接你自己的 OpenAI 兼容服务：填接口地址、模型名和 API Key，局域网里的服务可以不填 Key。也可以自己加操作：起个名字，写一句指令，选择替换原文还是接在后面。打拼音时的边打边联想默认关闭。用你自己的服务时，这个功能会把正在打的拼音、前八个候选和光标前最多 100 个字发到你填的地址；上屏后再把光标前最多 200 个字发过去，取一句续写。用 Apple 本机模型时，这些文字留在手机上。

### 为什么值得看

布局按合上、展开、竖屏、横屏存成四套，跟着手机走。单手时按键沿拇指弯成一道弧，远处的键放大。展开横屏时两只拇指各管一半，中间让开折痕，候选栏仍然横跨整个宽度。这个方向上，iOS 给第三方键盘的宽度比屏幕窄，分开的两半到不了屏幕最边上。使用说明里写明，这是系统决定的。

26 键拼音是两个引擎、一份词典：开源 Rime，以及支持整句转换、简拼和模糊拼音的自有引擎。两个引擎共用这一份词库。

按键习惯按字母键、握法和折叠状态分开记。落点云图和一段不长的打字测试都在 App 里，可以查看，也可以直接用来校准。

手写用 iPhone 自带的识别，在本机完成。词库、皮肤和设置都在手机上。没有账号，没有统计，没有广告，也没有随握自己的服务器。AI 助手默认关闭。Apple 本机模型不把文字送出去。只有你填了自己的服务地址，并且使用它的时候，文字才会发到那个地址。

皮肤在 App 里调，也可以打成 `.suiwoskin` 给别人导入。字段说明在[皮肤制作](https://suiwo.asyncotter.com/skins.html)，没有抄进这个仓库。

五笔 86 在四码只有一个候选时自动上屏，`z` 可以代替任意一码。内置码表来自 [rime-wubi](https://github.com/rime/rime-wubi) 0.7（LGPL-3.0），随握把它转换成了自己的码表格式。按这份许可的要求，产品网站提供了转换前的源文件、转换脚本和转换后的码表：[五笔码表源文件](https://suiwo.asyncotter.com/source/)。也可以在 App 里换上自己的码表。这些文件不放在本仓库。App 用到的其他开源组件，列在 App 首页的「开源组件与素材」里。

### 在 iOS 上

「允许完全访问」不是必须的。不打开，拼音、九宫格、手写、五笔、皮肤和词库都能用。按键音、震动、剪贴板提示、落点云图、App 里学到的词列表，以及你自己配置的 AI 服务，需要打开它。打开之后，键盘也不会把你打的字发给随握。

密码框和电话号码输入框里，iOS 会换成系统键盘。只要求数字的输入框，随握拼音会换成数字键盘。在邮箱、网址这类输入框里会自动切到英文，离开后切回中文。

### 隐私

[隐私政策](https://suiwo.asyncotter.com/privacy.html)（2026 年 12 月 13 日生效）写明：随握不收集任何数据。没有账号，没有统计，没有广告，也没有自己的服务器。拼音、九宫格、五笔和手写都在手机上完成。词库、按键习惯、皮肤和设置存在手机里，删掉 App 就一起删掉。

唯一会联网的是 AI 助手，而且默认关闭。只有你自己填了服务地址，并且使用它的时候，相关文字才会发到你填的那个地址。你填的 API Key 存在 iPhone 的钥匙串里。

### 链接

| | |
| --- | --- |
| 网站 | https://suiwo.asyncotter.com |
| 使用说明 | https://suiwo.asyncotter.com/guide.html |
| 皮肤制作 | https://suiwo.asyncotter.com/skins.html |
| 支持 | https://suiwo.asyncotter.com/support.html |
| 隐私政策 | https://suiwo.asyncotter.com/privacy.html |
| 五笔码表源文件 | https://suiwo.asyncotter.com/source/ |
| 本仓库的 Issues | https://github.com/zqy5608/suiwo-showcase/issues |
| 版本说明 | [RELEASE_NOTES.md](RELEASE_NOTES.md) |

产品网站支持页公布的邮箱：[suiwo-support@asyncotter.com](mailto:suiwo-support@asyncotter.com)。

产品和功能上的问题、建议，记在本仓库的 GitHub Issues。写上手机型号、iOS 版本、随握输入法的版本（App 首页底部），以及在哪个 App 里出的问题，会更容易查。请不要在 Issue 里写下密码、API Key 和私人文字。

### 关于源码

随握输入法是商业产品，源码不公开。这个仓库是公开展示：介绍、截图、版本说明和 Issue。这里没有 App 工程、构建文件或内部文档。

上面的图片和表述来自公开的产品网站，不是从私有代码库抄来的。

### 作者

Qingyi Zhao（Daniel），全栈与 AI 产品工程师。

- GitHub：https://github.com/zqy5608
- LinkedIn：https://www.linkedin.com/in/qingyi-zhao

### 权利

本仓库的文字和图片 © 2026 Qingyi Zhao，保留所有权利。仓库里没有源代码，因此也不使用开源许可证。见 [LICENSE](LICENSE)。

### 图片来源

2026 年 12 月 13 日从产品网站原样下载。没有效果图，也没有生成的替代图。

| 文件 | 来源 |
| --- | --- |
| [screenshots/icon-180.png](screenshots/icon-180.png) | https://suiwo.asyncotter.com/images/icon-180.png（apple-touch-icon，180×180） |
| [screenshots/icon-64.png](screenshots/icon-64.png) | https://suiwo.asyncotter.com/images/icon-64.png（网站图标，64×64） |
| [screenshots/keyboard-two-hands.jpg](screenshots/keyboard-two-hands.jpg) | https://suiwo.asyncotter.com/images/keyboard-two.jpg（1100×628） |
| [screenshots/keyboard-right-hand.jpg](screenshots/keyboard-right-hand.jpg) | https://suiwo.asyncotter.com/images/keyboard-right.jpg（1100×751） |
| [screenshots/keyboard-unfolded.jpg](screenshots/keyboard-unfolded.jpg) | https://suiwo.asyncotter.com/images/keyboard-open.jpg（1100×380） |
| [screenshots/keyboard-typewriter.jpg](screenshots/keyboard-typewriter.jpg) | https://suiwo.asyncotter.com/images/keyboard-typewriter.jpg（1100×673） |
