# 什么是 Markdown？
Markdown 是一种轻量级标记语言，你可以使用它向纯文本文档添加格式元素。Markdown 由 [John Gruber](https://daringfireball.net/projects/markdown/) 于 2004 年创建，现在是世界上最流行的标记语言之一。

使用 Markdown 与使用 [WYSIWYG](https://en.wikipedia.org/wiki/WYSIWYG) 编辑器不同。在 Microsoft Word 等应用程序中，你可以单击按钮来设置单词和短语的格式，并且更改会立即显示。Markdown 并非如此。当你创建一个 Markdown 格式的文件时，你向文本添加 Markdown 语法来指示哪些单词和短语应显示为不同格式。

例如，要表示标题，你可以在标题前添加一个井号（例如，# 标题一）。或者要使短语变为粗体，你可以在短语前后添加两个星号（例如，此文本为粗体）。在文本中看到 Markdown 语法可能需要一段时间才能适应，特别是如果你习惯于 WYSIWYG 应用程序。下面的屏幕截图显示了在 [Visual Studio Code](https://markdownguide.cn/tools/vscode/) 文本编辑器中显示的 Markdown文件。

![image](https://github.com/user-attachments/assets/995dd2de-e154-4a69-9d00-49e404ebf7b2)

你可以使用文本编辑器应用程序向纯文本文件添加 Markdown 格式元素。或者，你可以使用 macOS、Windows、Linux、iOS 和 Android 操作系统的众多 Markdown 应用程序之一。还有专门用于编写 Markdown 的几个基于 Web 的应用程序。

根据你使用的应用程序，你可能无法实时预览格式化的文档。但这没关系。据 [Gruber](https://daringfireball.net/projects/markdown/) 所说，Markdown 语法旨在具有可读性和不显眼性，因此即使没有呈现 Markdown 文件中的文本，也可以读取该文本。

# 为何使用 Markdown？
你可能想知道，人们为何使用 Markdown 而不是所见即所得编辑器。为什么在界面中按按钮格式化文本时还要使用 Markdown 来编写？事实证明，人们使用 Markdown 而不是所见即所得编辑器的原因有很多。

Markdown 可用于一切。人们使用它来创建 [网站](https://www.markdown.cn/docs/intro/#websites)、[文档](https://www.markdown.cn/docs/intro/#documents)、[笔记](https://www.markdown.cn/docs/intro/#notes)、[书籍](https://www.markdown.cn/docs/intro/#books)、[演示文稿](https://www.markdown.cn/docs/intro/#presentations)、[电子邮件](https://www.markdown.cn/docs/intro/#email) 和 [技术文档](https://www.markdown.cn/docs/intro/#documentation)。
Markdown 是可移植的。包含 Markdown 格式文本的文件几乎可以使用任何应用程序打开。如果你决定不喜欢当前使用的 Markdown 应用程序，你可以将 Markdown 文件导入另一个 Markdown 应用程序。这与 Microsoft Word 等将内容锁定为专有文件格式的文字处理应用程序形成了鲜明的对比。
Markdown 与平台无关。你可以在运行任何操作系统的任何设备上创建 Markdown 格式的文本。
Markdown 具有未来性。即使你使用的应用程序在未来某个时间点停止工作，你仍然可以使用文本编辑应用程序阅读 Markdown 格式的文本。对于需要无限期保存的书籍、大学论文和其他里程碑式文档，这是一个重要的考虑因素。
Markdown 无处不在。像 [Reddit](https://www.markdown.cn/docs/tutorial-extras/tools#reddit) 和 GitHub 这样的网站支持 Markdown，并且许多桌面和基于 Web 的应用程序也支持它。

# 它是如何工作的？
Dillinger 使得用 Markdown 编写变得容易，因为它隐藏了幕后发生的事情，但值得探索该过程的一般工作原理。

当您使用 Markdown 书写时，文本会存储在具有 .md 或 .markdown 扩展名的纯文本文件中。但接下来呢？Markdown 格式的文件如何转换为 HTML 或可打印的文档？

简而言之，您需要一个能够处理 Markdown 文件的Markdown 应用程序。市面上有很多应用程序——从简单的脚本到类似于 Microsoft Word 的桌面应用程序，应有尽有。尽管它们在视觉上有所不同，但所有应用程序的作用都是相同的。它们都像 Dillinger 一样，将 Markdown 格式的文本转换为 HTML，以便在网络浏览器中显示。

Markdown 应用程序使用称为Markdown 处理器（通常也称为“解析器”或“实现”）的东西，将 Markdown 格式的文本提取出来并将其输出为 HTML 格式。在这一点上，您的文档可以在网络浏览器中查看，或与样式表结合使用并打印出来。您可以在下面看到此过程的可视化表示。

![image](https://github.com/user-attachments/assets/a207b818-cd5f-4c23-b89d-20e92d0891f0)

总而言之，这是一个由四部分组成的过程

使用文本编辑器或专门的 Markdown 应用程序创建 Markdown 文件。该文件应具有 .md 或 .markdown 扩展名。
在 Markdown 应用程序中打开 Markdown 文件。
使用 Markdown 应用程序将 Markdown 文件转换为 HTML 文档。
在网络浏览器中查看 HTML 文件，或使用 Markdown 应用程序将其转换为其他文件格式，例如 PDF。
从您的角度来看，此过程会根据您使用的应用程序而有所不同。例如，Dillinger 本质上将步骤 1-3 合并到一个无缝的界面中——您只需在左窗格中键入内容，渲染后的输出就会神奇地出现在右窗格中。但如果您使用其他工具，例如带有静态网站生成器的文本编辑器，您会发现此过程更加明显。
