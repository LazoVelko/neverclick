<div align="center">

<sup>[English](../README.md) ｜ [Deutsch](README.de.md) ｜ [Español](README.es-419.md) ｜ [Français](README.fr.md) ｜ [日本語](README.ja.md) ｜ [한국어](README.ko.md) ｜ [Português (Brasil)](README.pt-BR.md) ｜ [Русский](README.ru.md) ｜ **简体中文**</sup>

<br/>

<div align="center">
  <a href="https://neverclick.com">
    <img width="100" alt="Neverclick 徽标" src="https://github.com/user-attachments/assets/bcfc6210-e8ae-4d14-880f-025a15c2abbd" />
  </a>
</div>

# Neverclick

<strong>Neverclick 是一款用键盘执行鼠标操作的桌面应用程序。</strong>

[下载](https://www.neverclick.com/) ｜ [文档](https://www.neverclick.com/docs) ｜ [Discord](https://discord.gg/mJQ3KpsqP9) ｜ [Twitter/X](https://x.com/LazoVelko) ｜ [Reddit](https://www.reddit.com/r/neverclick/)

</div>

https://github.com/user-attachments/assets/2ba988e9-3faf-4423-a2dd-1f1e60e53cb2

### 在任何应用程序中都能使用。

Neverclick 使用计算机视觉检测屏幕上的 UI 元素。

https://github.com/user-attachments/assets/5ae876be-0f65-40cd-8355-5e26ee2f0faa

### 窗口模式与全屏模式

按 <kbd>Tab</kbd> 在窗口模式和全屏模式之间切换。

https://github.com/user-attachments/assets/3e36e752-6b12-40b6-bc3a-bfdb928aecdc

### 轻松切换窗口。

在窗口模式下，使用 <kbd>Shift</kbd> + <kbd>W</kbd>/<kbd>A</kbd>/<kbd>S</kbd>/<kbd>D</kbd> 切换窗口。

https://github.com/user-attachments/assets/0d8f1f6d-286b-4d5e-95c0-f869d306cff4

### 切换窗口的其他方式：

- 使用 <kbd>Shift</kbd> + <kbd>Q</kbd> 和 <kbd>Shift</kbd> + <kbd>E</kbd> 在重叠的窗口之间循环切换。
- 使用 <kbd>Shift</kbd> + <kbd>Z</kbd> 切换到当前活动窗口后面的窗口。

### 跳到单词的开头或结尾。

使用方向键（或 <kbd>Shift</kbd> + <kbd>J</kbd> <kbd>I</kbd> <kbd>L</kbd> <kbd>K</kbd>）将目标点对齐到边界框的边缘。

https://github.com/user-attachments/assets/5c8559fe-598c-4c3f-89a5-22b54eb4a132

### 点击两者之间的任意位置。

按数字行的按键（<kbd>1</kbd>、<kbd>2</kbd>、<kbd>3</kbd>、<kbd>4</kbd>、<kbd>5</kbd>、<kbd>6</kbd>、<kbd>7</kbd>、<kbd>8</kbd>、<kbd>9</kbd>）来定位目标点。

https://github.com/user-attachments/assets/e0d03e62-65cf-4a60-9720-07225389f57f

### 想点哪里就点哪里。

目标点默认位于中心，但你可以把它移动到任何位置。

https://github.com/user-attachments/assets/e33928f0-ca8a-486e-a02f-10b82e8c3a08

### 一次选择多个标签。

按 <kbd>Ctrl</kbd> + <kbd>D</kbd> 进入双选模式，选择 2 个标签。

按 <kbd>Ctrl</kbd> + <kbd>M</kbd> 进入多选模式，选择多个标签。按 <kbd>Enter</kbd> 完成。

https://github.com/user-attachments/assets/4c1843ac-636d-4a00-a9be-3ead30fca65f

### 沿路径选择标签。

按 <kbd>Ctrl</kbd> + <kbd>P</kbd> 进入路径选择模式。选择 2 个或更多标签，它们之间的所有标签会被自动选中。按 <kbd>Enter</kbd> 完成。

https://github.com/user-attachments/assets/d325c2aa-931a-4977-bdd5-2686000cd399

### 不用鼠标也能选择文本。

激活文本选择工具，然后选取两个标签，即可选中它们之间的文本。

https://github.com/user-attachments/assets/c022bad1-5e6d-4b81-a52c-ef85bd764dba

### 不用鼠标也能轻松拖动项目。

激活拖动工具，然后选取抓取位置和放下位置。适合在文件夹之间拖动文件，或重新排列浏览器中的选项卡。

https://github.com/user-attachments/assets/f7999510-e911-43dd-9c4c-60a468d9bfb3

### 标签的构成

- **边界框**是检测到的 UI 元素的矩形轮廓。
- **标签**是带有字母的标记。
- **目标点**是执行鼠标操作的位置。

目标点默认位于边界框的中心，但你可以移动它。

![标注 Neverclick 标签三个部分的示意图：边界框、标签和目标点](https://github.com/user-attachments/assets/0ef4ef29-d6af-4877-a6e1-5ead6a22cf0d)

### Neverclick 优先使用键盘中部的字母。

不过，按键优先顺序图是可交互的，并且可以完全自定义。

![显示 Neverclick 标签字母优先顺序的键盘图，越靠近中部的按键越优先](https://github.com/user-attachments/assets/171e931e-2d9f-407b-94ab-9ba88a40fa32)

### 没有配置文件。

在图形界面中设置热键。

![用于在图形界面中设置热键的 Neverclick 设置窗口](https://github.com/user-attachments/assets/1643b4db-1ff0-417a-b111-e2217609a28d)

**热键**用于触发工具或操作。

- **Neverclick 工具**是可交互的叠加层（例如左键单击工具、常驻标签工具）。
- **Neverclick 操作**是立即执行的一次性命令（例如滚动、移动窗口）。

**按键绑定**是工具处于激活状态时可以执行的操作。你可以在可交互的虚拟键盘上直观地配置它们。

![用于直观地设置按键绑定的 Neverclick 可交互虚拟键盘](https://github.com/user-attachments/assets/32ebf1d6-462d-4abb-9024-f662912e4f18)

# 视觉模式

**Neverclick 视觉**是一套根据原始像素数据查找 UI 元素的计算机视觉系统。

- 速度极快（即使在较旧的硬件上也能瞬间完成）
- 检测文本的效果很好，非常适合编辑文本和编写代码
- 支持全屏模式
- 检测设置可以调整

Neverclick 视觉是默认的视觉模式。

![Neverclick 视觉根据像素检测 UI 元素，并在屏幕上叠加标签](https://github.com/user-attachments/assets/0a714951-813a-4a63-b5ca-33a81a1feee3)

**千里眼**使用操作系统的辅助功能 API 查找 UI 元素。

- 速度明显慢于 Neverclick 视觉
- 结果可能难以预测
- 只对前台窗口有效（不支持全屏模式）
- 无法检测文本编辑器中的文本
- 检测设置无法调整
- 不过，在某些应用中，它为按钮生成的边界框可能更整齐

千里眼很适合作为 Neverclick 视觉的后备方案。

在标签显示时按 <kbd>[</kbd> 切换到千里眼模式。

![千里眼模式通过操作系统的辅助功能 API 检测 UI 元素](https://github.com/user-attachments/assets/4e951f3d-8bf8-4a4e-9b23-83a5e6be7e85)

**网格模式**将标签均匀地分布在整个屏幕上。它适合点击空白区域，例如右键单击桌面。

在标签显示时按 <kbd>;</kbd> 切换到网格模式。

![网格模式将标签均匀地分布在整个屏幕上，便于点击空白区域](https://github.com/user-attachments/assets/e4e3349e-60d5-4aeb-857e-f7727b690f32)

# 如何安装

#### 1. 从 [neverclick.com](https://www.neverclick.com/) 下载。

#### 2. 运行安装程序并按提示操作。

![在 Windows 上运行的 Neverclick 安装程序](https://github.com/user-attachments/assets/9a4b6992-48b6-44b5-a7a1-70c880409afa)

#### 3. 按 <kbd>Ctrl</kbd> + <kbd>Enter</kbd> 激活左键单击工具，确认它可以正常工作。

#### 4. 通过系统托盘图标打开设置窗口。

![Neverclick 的系统托盘图标，点击即可打开设置窗口](https://github.com/user-attachments/assets/fc872643-1525-4c9a-b331-88d2ec17c40c)

# 还有更多...

- 不用鼠标也能滚动。
- 在屏幕和虚拟桌面之间移动窗口。
- 使用常驻标签工具保存标签，以便反复点击。
- 更多功能即将推出...

https://github.com/user-attachments/assets/698ead2e-8dca-4443-a61b-1352a9e0c492

<div align="center">
  <a href="https://discord.gg/mJQ3KpsqP9">
    <img src="https://img.shields.io/badge/%E5%8A%A0%E5%85%A5%20%20Discord%20%20%E6%9C%8D%E5%8A%A1%E5%99%A8-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="加入 Discord 服务器" width="289"/>
  </a>
</div>

# 常见问题

### Neverclick 是免费的吗？

是的。可以免费下载和使用。没有账户、订阅或试用期。

### 只支持 Windows 吗？

目前是的。暂不支持 Linux 和 macOS。

### Neverclick 支持多屏幕吗？

支持。

### 能在我的 4K 屏幕上使用吗？8K 呢？

都可以。

### Neverclick 支持其他语言吗？

支持。Neverclick 提供英语、德语、西班牙语、法语、日语、韩语、葡萄牙语、俄语和简体中文。标签使用你的键盘布局中的字母，因此在任何语言下都能输入。

### 支持 Dvorak 吗？

支持。Dvorak、Colemak 以及其他替代键盘布局都受原生支持，无论是在 Windows 中设置的，还是在键盘固件中设置的。

### 有便携版吗？

没有。Neverclick 安装在 Program Files 中，因为 Windows 要求这样才能将它注册为辅助功能工具。正因如此，它才能在以管理员身份运行的应用中执行鼠标操作。

### 计算机视觉系统有多快？

瞬间完成。即使在 10 年前的硬件上，激活时也不应有可察觉的延迟。

### 计算机视觉系统有多准确？

效果很好，但偶尔会出现幻觉。我会继续改进它。

### 运行 Neverclick 需要强大的 GPU 吗？

不需要。

### Neverclick 需要多少磁盘空间？

大约 40 MB。

### Neverclick 占用多少内存？

这取决于你的配置：屏幕的数量、分辨率以及显示缩放比例。在常见的 1080p 屏幕上约为 200 MB。屏幕越多或分辨率越高，占用越多。

### 不使用时，Neverclick 会占用 CPU 吗？

不会。Neverclick 不会持续循环运行。它只是待在那里，只有在你激活它时才运行。除了实际使用的时候，它的 CPU 使用率应始终为 0%。

### Neverclick 是基于 ChatGPT 或其他 AI 服务的吗？

不是。Neverclick 的计算机视觉系统完全在你自己的电脑上运行。它不是基于 ChatGPT、Claude 或任何在线 AI 服务构建的。

### 我的数据会被发送到别处吗？

不会。一切都在你的电脑上本地运行。你所做的任何事情都不会离开你的电脑。

### Neverclick 需要联网才能使用吗？

不需要。安装时需要联网，但安装完成后无需联网即可运行。它 100% 离线。

### 代码在哪里？

源代码目前没有托管在这里。这个仓库用于 Issue 和版本发布。

### 这个项目还在维护吗？

是的。我每天都在用它，所以完全有动力不断改进，并在遇到错误时修复。

### 其中有多少是用 AI 做的？

大约 95% 由人（也就是我）完成，5% 由 AI 完成。我开发 Neverclick 已有很多年，早在 AI 时代之前就开始了。我从 2026 年 3 月才开始使用 AI。AI 编写的比例会随时间增加，但我会小心不让它把代码库变成一团乱麻。此外，美术素材主要是我用 Blender 制作的，徽标是我在矢量图形编辑器中绘制的。

### Neverclick 背后有什么故事吗？

有。我是在饱受 RSI（重复性劳损）之苦时开发 Neverclick 的。

### 你现在还受 RSI 困扰吗？

没有了。我几年前就康复了，这要归功于这款软件。

### 徽标代表什么？

它是一个抽象的鼠标光标，把那个点连起来，它也是字母“N”。

<img src="https://github.com/user-attachments/assets/bcfc6210-e8ae-4d14-880f-025a15c2abbd" alt="Neverclick 徽标" width="100"/>

<div align="center">
<a href="https://www.neverclick.com/">
  <img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%20Windows%20%E7%89%88-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="下载 Windows 版" width="219" />
</a>
</div>

<div align="center">
<a href="https://buy.stripe.com/dRmdR98CBamu3z46xweME00">
  <img src="https://img.shields.io/badge/%E6%94%AF%E6%8C%81%E6%9C%AC%E9%A1%B9%E7%9B%AE-8957E5?style=for-the-badge&logoColor=white" alt="支持本项目" width="129"/>
</a>
</div>

<div align="center">

https://github.com/user-attachments/assets/0025bed8-e6e4-4689-bf07-aa8a412e294f

</div>
