# 在线 TXT 记事本 — TXTting（Online TXT Notepad）

[TXTting](https://txtting.com/) 是一个免费的在线 TXT 记事本：打开网页就能写，边写边自动保存，无需注册、没有密码。写完复制链接，就能在手机和电脑之间同步、分享这段文字，也可以自定义一个好记的网址。

不用安装、不用登录、不用先想好文件名——适合临时记一段话、跨设备传文字、把会议速记或代码片段发给同事。功能总览见 [功能介绍](https://txtting.com/features)，新手入门见 [使用技巧](https://txtting.com/tips)。

## 怎么用

1. 打开 [txtting.com](https://txtting.com/)，点「新建笔记」开始写（也可以自定义网址，或生成好记名如 `river-moon-tiger-42`）。
2. 内容自动保存，顶部状态会显示是否已保存到服务器。
3. 复制链接发给对方，或在另一台设备打开同一链接继续编辑。

需要说明的隐私边界：知道链接的人就能查看和编辑这篇笔记，所以链接不要公开发布到不该看的人面前。随机生成的笔记名是 12 位加密随机串，不容易被猜到；敏感内容可以用下面的阅后即焚。更多说明见 [链接安全](https://txtting.com/link-safety)。

## 后缀速查：同一篇笔记，换个后缀换个形态

笔记链接后面加上不同后缀，同一份内容会以不同格式打开。假设笔记地址是 `txtting.com/你的笔记名`：

| 后缀 | 打开后是什么 | 适合场景 |
| --- | --- | --- |
| （无后缀） | 在线编辑页 | 写和改 |
| `.txt` | 纯文本原文 | 提取纯文本、给程序读取 |
| `.md` | Markdown 原文 | 粘贴到其他 Markdown 工具 |
| `.html` | 渲染后的网页版 | 把笔记当网页分享 |
| `.remark` | 幻灯片放映 | 用 Markdown 做演示，见 [幻灯说明](https://txtting.com/slides) |
| `.json` | JSON 数据（name / text / updated_at） | 脚本和自动化读取 |
| `.rss` | RSS 订阅源 | 用阅读器订阅这篇笔记的更新 |
| `.print` | 干净的打印版 | 打印或另存 PDF |
| `.ics` | 日历事件文件 | 导入手机/电脑日历 |
| `.vcf` | 联系人名片文件 | 导入通讯录 |

`.ics` 格式约定（零配置）：第一行是事件标题，单独一行写 `2026-12-20 15:00-16:30` 定起止时间，`地点：`、`备注：` 开头的行进对应栏位；只写日期就是全天事件，没写时间则按最后编辑时间生成 1 小时事件。

`.vcf` 格式约定：`姓名：`、`电话：`、`邮箱：` 分行写（网址、公司、职位、地址、备注同理）；不写标签也可以，第一行当姓名，单独一行的电话、邮箱、网址会被自动识别。

Markdown 相关用法（编辑、渲染、幻灯三形态）见 [在线 Markdown 编辑](https://txtting.com/markdown)。

## 常见场景

- **跨设备传文字**：电脑上写、手机上打开同一链接复制；不方便输长链接时，生成 6 位数字短码（10 分钟有效、用一次失效），在首页输入即可直达；也可以扫二维码打开。详见 [跨设备传文字](https://txtting.com/transfer)。
- **阅后即焚**：编辑器「更多 → 阅后即焚」生成一次性链接（7 天有效）。对方打开先看到确认页，点「打开并焚毁」后内容只显示一次、整篇随即删除，二次打开就是 404。注意打开后作者自己也找不回来。
- **会议速记 / 临时记录**：打开就写、自动保存，会后把链接发到群里；需要存档时加 `.txt` 或 `.md` 后缀导出原文。
- **Markdown 幻灯**：用 Markdown 写内容，加 `.remark` 后缀直接放映，见 [幻灯说明](https://txtting.com/slides)。
- **日程与名片**：把活动信息写成笔记，加 `.ics` 导入日历；把联系方式写成笔记，加 `.vcf` 导入通讯录。

## 常见问题

**需要注册或付费吗？**
不需要。打开就能写，没有账号、没有密码。

**链接安全吗？别人能改我的笔记吗？**
知道完整链接的人就能查看和编辑，所以请把链接当钥匙保管。随机笔记名是 12 位加密随机串；敏感内容建议用阅后即焚，或写完后删除。原理与防滥用机制见 [链接安全](https://txtting.com/link-safety)。

**笔记能删吗？**
能。编辑页里可以删除整篇笔记，删除后链接即失效。

**手机上能用吗？**
能。手机和电脑打开同一链接即可，内容自动同步；短码和二维码都是为手机取件准备的。

更多问题见 [常见问题](https://txtting.com/faq)，工作原理见 [如何运作](https://txtting.com/how-it-works)。

## 更多

- 官网：[txtting.com](https://txtting.com/)（在线 TXT 记事本 / Online TXT Notepad）
- [功能介绍](https://txtting.com/features) · [使用技巧](https://txtting.com/tips) · [跨设备传文字](https://txtting.com/transfer) · [在线 Markdown 编辑](https://txtting.com/markdown) · [幻灯说明](https://txtting.com/slides) · [链接安全](https://txtting.com/link-safety) · [常见问题](https://txtting.com/faq) · [关于](https://txtting.com/about)
- 问题反馈与举报：support@txtting.com

---

# Online TXT Notepad — TXTting

[TXTting](https://txtting.com/) is a free online TXT notepad: open the page and write, auto-saved as you type, no sign-up and no password. Copy the link to sync or share the text between phone and computer, with custom or memorable URLs.

One note, many formats — append a suffix to the note URL: `.txt` plain text, `.md` Markdown source, `.html` rendered page, `.remark` slideshow, `.json` data, `.rss` feed, `.print` print view, `.ics` calendar event, `.vcf` contact card.

Handy extras: 6-digit pickup codes (valid 10 minutes, single use) and QR codes for moving text across devices, burn-after-reading one-time links, and memorable names like `river-moon-tiger-42`.

Privacy note: anyone with the full link can view and edit the note, so treat the link like a key. Random note names are 12-character cryptographically random strings; use burn-after-reading for sensitive text.

- Website: [txtting.com](https://txtting.com/)
- [Features](https://txtting.com/features) · [Tips](https://txtting.com/tips) · [Transfer text across devices](https://txtting.com/transfer) · [Markdown editor](https://txtting.com/markdown) · [Slides](https://txtting.com/slides) · [Link safety](https://txtting.com/link-safety) · [FAQ](https://txtting.com/faq)
- Support: support@txtting.com
