---
title: 安装
---

纸上的证明由读者检验。在这本书中，程序会检验证明。本节说明这个程序是什么，你需要安装什么，以及如何从零开始得到一个Lean能够接受的第一个文件。

::: definition def:ide-proof-assistant (证明助手) {lean="none: a proof assistant is the system itself, not an object inside it"}
一个**证明助手**是检查以形式语言书写的证明的计算机程序。每个定义、命题和证明都使用具有精确规则的语言编写。该程序会根据逻辑的规则，逐条检查每一步证明，直至最基础的公理。你在书写过程中，它会显示尚需证明的内容。
:::

该程序不会为你找出大多数证明。你需要提出思路，它会验证这些思路是否构成一个证明。

本书的证明助手是 Lean 4 [@demoura2021]。它也是一种编程语言，而大多数 Lean 的代码都是用 Lean 编写的。一个 Lean 文件可以包含定义、命题、证明和程序，Lean 会以相同的方式读取所有内容。第二章将说明证明与程序可以是同一类事物。

## 你安装的部分

Lean 由若干部分组成，每部分各司其职。@fig:ide-toolchain把它们画成层层叠放的层次，每一层都建立在下面一层之上。

- `elan`安装Lean的不同版本，并为每个项目选择合适的版本。你只需安装一次elan。它会同时保存多个版本。
- 工具链是Lean的一个版本。它包含检查文件的程序`lean`，以及构建包含多个文件的项目的程序`lake`。一个工具链有一个名称，例如`leanprover/lean4:v4.36.0`。
- Mathlib 是 Lean 的数学库 [@mathlib2020]。它不属于 Lean。每个使用它的项目都会得到一份自己的副本，所用版本由该项目指定。
- 你的项目是一个文件夹，里面有你自己写的文件，还有两个小文件，分别写明 Lean 和 Mathlib 的版本。

::: figure fig:ide-toolchain {fig=f4-ide-toolchain width=1.0}
一个 Lean 项目的四层结构。从下往上依次是：elan，负责安装和选择工具链；工具链，包含 Lean 和 Lake；Mathlib；以及你的项目。右侧的文件固定每一层的版本。这里用的是本书采用的版本。
:::

在这些组件之上是编辑器。Lean 最适合与 VS Code 及其“Lean 4”扩展配合使用。该扩展会在后台启动 Lean，每次你输入内容时将其发送给 Lean，并显示回复：代码下方的错误信息，以及在单独区域中显示的证明状态。

## 在你的电脑上安装

以下步骤遵循 Lean 项目的官方说明。开始前请查看 `lean-lang.org/install`中的变更内容。

1. 从`code.visualstudio.com`安装 VS Code。
2. 在 VS Code 中，打开“扩展”视图，搜索“Lean 4”，并安装发布者 `leanprover` 的扩展（其 ID 为 `leanprover.lean4`）。
3. 扩展会打开一个设置向导。按照向导操作。它会安装elan，elan再安装一个工具链。

如果你更愿意手动安装 elan，Linux 和 macOS 上的命令如下。在 Windows 上，安装说明的手动页面给出了适用于 PowerShell 的命令。

```text
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh
```

安装完成后，新开的终端能识别命令`elan`、`lean`和`lake`。可以用`lean --version`检查，它会显示默认工具链的版本。

## 一个使用 Mathlib 的项目

没有数学库的 Lean 认识自然数、列表和逻辑，但不知道实数、群或向量空间。要用这些，就需要 Mathlib，而 Mathlib 需要一个项目。官方创建项目的办法是：在项目要放的那个文件夹里运行下面的命令。

```text
lake +leanprover-community/mathlib4:lean-toolchain new my_project math
cd my_project
lake exe cache get
```

第一行向 elan 查询最新版 Mathlib 所用的工具链，并用这个工具链运行 Lake。单词`new`表示新建项目，`my_project`是项目名，`math`是依赖 Mathlib 的项目模板。然后 Lake 把 Mathlib 的源码下载到项目中。最后一行下载 Mathlib 的编译版，需要几 GB 磁盘空间。@sec:ide-project说明了项目里每个文件的作用，以及为什么值得下载编译版。

现在启动 VS Code，并通过“打开文件夹”功能打开文件夹 `my_project`。打开文件 `MyProject/Basic.lean`，删除其中的一行，然后输入下面这两行代码。

```lean
import Mathlib

#eval 2 + 2
```

右侧会打开一个面板，叫信息视图。把光标放到最后一行。等几秒后，信息视图会显示`4`。第一次会久一些，因为 Lean 要从磁盘加载整个 Mathlib。如果看到`4`，就说明一切正常。

::: pitfall pit:ide-open-folder (打开文件夹，不要打开文件)
如果你单独打开一个`.lean`文件，VS Code 就不知道它属于哪个项目。Lean 于是使用不含 Mathlib 的默认工具链，`import Mathlib`这一行就会报错。请始终打开项目的文件夹，也就是包含`lakefile.toml`的文件夹。在项目文件夹外新建文件时，也会出现同样的错误。
:::

## 网页编辑器

你可以无需安装就尝试使用 Lean。页面 `live.lean-lang.org`在服务器上运行 Lean 和 Mathlib，并在网页浏览器中显示编辑器和信息视图。将上述两行代码输入其中，把光标放在最后一行，你就会看到 `4`。

网页编辑器适合第一次试用，也适合本章的短小示例，以及向别人提问（@sec:ide-help）。但它有局限：服务器决定 Lean 和 Mathlib 的版本，而版本会变；文件只保存在浏览器里，不能建立包含多个文件的项目；文件较长时会很慢。可以先用它起步，到第二章再换到自己的电脑上。

::: check chk:ide-install
1. 这些命令分别使用了@fig:ide-toolchain的哪一层？`elan`、`lake build`、`lean --version`？
2. 你单独打开项目中的文件`Basic.lean`，发现`import Mathlib`被红色下划线标出。你应该怎么做？
3. 说出两件网页编辑器做不到、而在你的电脑上安装后能做到的事。
:::
