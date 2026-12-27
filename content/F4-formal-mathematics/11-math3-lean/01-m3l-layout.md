---
title: math3-lean 的结构
---

仓库`tamnd/math3-lean`是一个名为`Math3`的 Lake 包 [@math3lean2026]。本章使用本版书所固定的提交：标签 v0.2.8，搭配 Lean 和 Mathlib v4.36.0。

## 库

Lake 包把文件分成若干库。文件`lakefile.toml`列出这些库。下面是它的开头，包含 A1 的库和练习的库。

```toml
name = "Math3"
version = "0.2.0"
defaultTargets = ["Math3Core", "F1", "A1", "A2", "N1", "N2", "D1", "P1", "S1", "S11", "S23"]

[leanOptions]
autoImplicit = false
relaxedAutoImplicit = false

[[require]]
name = "mathlib"
git = "https://github.com/leanprover-community/mathlib4"
rev = "v4.36.0"

[[lean_lib]]
name = "A1"
roots = ["Math3.A1"]
globs = ["Math3.A1.*"]

[[lean_lib]]
name = "Exercises"
roots = ["Math3.Exercises"]
globs = ["Math3.Exercises.*"]
```

布局遵循几条规则。

- 每个含 Lean 代码的卷对应一个库，库名就是该卷的代码。其文件位于`Math3/<code>/`，每章一个文件，如`Math3/A1/Ch06LinearMaps.lean`。其声明位于命名空间`Math3.<code>`中，如`Math3.A1.Orthogonal`。
- 库`Math3Core`存放两个或更多卷都需要的内容，不包含任何单独一卷的数学内容。在当前固定版本中，它含有第11.2节的属性`book`。Core 只导入 Lean 和 Mathlib。
- 库`Exercises`存放本书的 Lean 练习，每个练习带有一个存放`sorry`的占位实现。库`Solutions`为每个练习存放一个解答。没有其他库导入这两个库。
- 库`Math3Test`存放检查，三个程序（`bookexport`、`checkaxioms`和`checkimports`）执行第11.3节的检查。

`autoImplicit = false`选项使Lean拒绝一个文件中未声明的变量。

## 各卷的依赖图

一个卷只能导入它需要的卷。文件`volumes.json`说明这些依赖。每个卷在字段`requires`中列出它的先修卷，与系列的路线图一致。

```json
{ "code": "A2", "title": "Advanced Linear Algebra", "level": "undergraduate", "year": 1, "requires": ["A1", "N1"] },
{ "code": "P1", "title": "Probability", "level": "undergraduate", "year": 1, "requires": ["N1", "D1"] },
```

P1 的文件可以导入 N1 和 D1 的模块，以及 N1 和 D1 所需的 F1 的模块，但不能导入 A1 的模块。@fig:m3l-libraries画出了固定版本下的这张图。它是第5.3节的导入图，只不过单位是卷而不是文件。

::: figure fig:m3l-libraries {fig=f4-m3l-libraries width=1.0}
固定版本下 math3-lean 的各库。箭头从一卷指向它在`volumes.json`中所依赖的每一卷。每个卷都导入 Core，Core 只导入 Lean 和 Mathlib。Exercises 导入各卷，Solutions 导入 Exercises。虚线框是本卷：它在`volumes.json`中的条目将要求 F1 和 A1，但在固定版本下它还没有库。
:::

::: check chk:m3l-layout
1. 你期望在哪个文件以及哪个命名空间中找到 N1 第 3 章定理的 Lean 形式？
2. N2 的文件可以导入 F1 的模块吗？用@fig:m3l-libraries判断。
3. 为何主库不导入`Exercises`？
:::
