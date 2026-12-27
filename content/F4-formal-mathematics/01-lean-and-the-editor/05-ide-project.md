---
title: 第一个项目
---

在@sec:ide-install中，命令`lake new my_project math`创建了一个文件夹，里面有一些文件。本节说明每个文件的作用，Lake 如何构建项目，以及项目为什么要写明 Lean 和 Mathlib 的确切版本。

## 一个项目的文件

@fig:ide-project-tree展示了下载 Mathlib 之后 Lake 生成的项目。其中三个文件由你编辑。其余文件由 Lake 编写，或者只有在你更改版本时才需要改动。

::: figure fig:ide-project-tree {fig=f4-ide-project-tree width=1.0}
一个新建的 Lake 项目在包含 Mathlib 时的文件夹和文件。你需要编辑的三个文件用方框标出。文件`lake-manifest.json`和文件夹`.lake`是 Lake 下载 Mathlib 时提供的；不要编辑它们。
:::

文件`lean-toolchain`只有一行，是工具链的名称。当你打开这个文件夹时，elan 读取这一行，并启动那个版本的 Lean。如果该版本还没有安装，elan 会安装它。

```text
leanprover/lean4:v4.36.0
```

文件`lakefile.toml`告诉 Lake 这个项目是什么。下面是命令用 Lean`v4.36.0`写出的文件的最后两部分。它们上面的部分给出了项目名称和 Lean 的选项。

```text
[[require]]
name = "mathlib"
scope = "leanprover-community"
rev = "v4.36.0"

[[lean_lib]]
name = "MyProject"
```

`require`部分说明项目需要 Mathlib，来自账户`leanprover-community`，版本为`v4.36.0`。Mathlib 为每个版本的 Lean 都有一个对应名称的标签，模板选择了名称与工具链相同的那个标签。`lean_lib`部分指定了一个库`MyProject`，它的文件是`MyProject.lean`和文件夹`MyProject`中的文件。

文件`lake-manifest.json`由 Lake 编写。它记录项目所需的每个包中 Lake 下载的确切提交：包括 Mathlib 以及 Mathlib 需要的其他包。标签表示一个版本，而清单确切地说明那是哪份源码。如果你用 git 管理项目，也把清单放在 git 里。这样，下载你项目的其他人就能得到与你完全相同的版本。

## 导入文件的文件

库`MyProject`从文件`MyProject.lean`开始。起初它只有一行：`import MyProject.Basic`。一个新的文件，比如`MyProject/Odd.lean`，需要在里面单独加一行`import MyProject.Odd`。导入语句中的点对应文件夹结构：`MyProject.Odd`就是文件`MyProject/Odd.lean`。

一个文件可以用同样的方式导入项目中的另一个文件。如果`MyProject/Odd.lean`以`import MyProject.Basic`开头，那么它可以使用`Basic.lean`定义的每个名称。导入不能循环：如果`Odd`导入`Basic`，那么`Basic`就不能导入`Odd`。

命令`lake build`在项目文件夹中执行，会构建这个库。它按每个文件都在其导入的文件之后的顺序，检查库中的每个文件。它把每个文件的结果保存在文件夹`.lake/build`中，并打印发现的每个错误和警告。一次没有报错的`lake build`就是整个项目正确的检验。编辑器只检查你打开的文件。

## Mathlib 的缓存

你每次写`import Mathlib`时，Lean 不会读取 Mathlib 的源代码。它读取编译后的文件，每个 Lean 文件对应一个`.olean`文件，这些文件以 Lean 能快速加载的形式保存了定义和证明。每个`.olean`文件只在 Lean 检查其源文件时生成一次。@fig:ide-cache展示了这对 Mathlib 意味着什么。

::: figure fig:ide-cache {fig=f4-ide-cache width=1.0}
按比例绘制的 Mathlib 源文件和编译后文件，版本与本书相同。8712 个源文件共有 2 368 060 行，大小为 118 MB。8712 个编译后的文件占用 5.9 GB。命令`lake exe cache get`会下载编译后的文件，这样你的计算机就不必自己生成它们。
:::

要生成编译后的文件，Lean 必须检查 Mathlib 的每一个证明，这在单台计算机上要花很长时间。Mathlib 项目在自己的服务器上为每个版本检查一次，并把编译后的文件放到网上。命令`lake exe cache get`会下载清单中那个确切提交对应的文件。所以每次更改 Mathlib 版本后都要运行它。如果`lake build`开始编译 Mathlib 的文件，请按 Ctrl+C 停止它，并先运行`lake exe cache get`。

## 为什么版本很重要

数学库每天都在变化。新定理不断加入，旧名称在库结构优化时会被更改。一个在某版本数学库中成立的证明，可能在下一个版本中失效。

::: example ex:ide-renamed (一个改了名的名称)
向量空间的基（A1，第四章）在本书所用的 Mathlib 中叫作`Module.Basis`。旧版本叫它`Basis`。在本书所用的版本中，旧名称已经无法识别。

```lean
#check @Module.Basis
```

```text
#check @Basis
```

```text
Unknown identifier `Basis`
```

一份为旧版 Mathlib 编写的文件在这里会报“未知标识符”错误，尽管它的数学内容仍然正确。Mathlib 在改动后常常会保留旧名称一段时间，作为已弃用的别名，并给出警告，指明新名称。之后再移除旧名称。
:::

因此，每个项目都会标明自己使用的版本，本书也是如此。本书所有代码片段都已用 Lean `v4.36.0` 和 Mathlib `v4.36.0`（2026 年 11 月 16 日的提交 `fc4f59e5`）核对过。如果你使用这个版本，所有代码片段都能按印刷内容正常运行。如果使用更新的版本，大多数代码片段仍能运行，其余的则需要改用新名称或增加一个步骤。

要把项目升级到新版本，要有意地一次完成。把`lakefile.toml`中的版本标签和`lean-toolchain`中的工具链改为新版本。然后运行`lake update`（它会下载新的 Mathlib 并生成新的清单文件），再运行`lake exe cache get`。最后运行`lake build`，从第一个错误开始，逐个修复。

::: check chk:ide-project
1. 要使用更新的 Mathlib，你需要修改哪个文件？Lake 随后会修改哪个文件？
2. 你添加了文件 `MyProject/Sets/Basic.lean`。它的 import 语句怎么写？
3. 一位朋友下载了你的项目并运行`lake build`，结果 Lake 开始编译成千上万个文件。你的朋友忘了什么？
:::
