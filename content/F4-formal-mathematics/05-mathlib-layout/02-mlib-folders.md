---
title: 文件夹
---

Mathlib 的每个文件是一个模块，模块名就是文件路径，用点分隔：文件`Mathlib/LinearAlgebra/Matrix/ToLin.lean`是模块`Mathlib.LinearAlgebra.Matrix.ToLin`。这些文件分布在 33 个顶层文件夹中。本节介绍其中较大的文件夹。较小的文件夹中有一个叫`Basic`，有 52 个文件。根据它的 README，它包含所有领域都会用到、且几乎不需要导入的对象，例如非空、有限和可数类型，基本逻辑，以及实数、复数及其代数和序。

## 顶层文件夹

表格列出按文件数排名的前十二个顶层文件夹，行数按锁定版本统计。这些数据是第 5.3 节的程序统计的。

| 文件夹 | 文件 | 行数 | 内容 |
| ------------------ | -----: | -------: | ------------------------------------------------------------ |
| `Algebra` | 1400 | 337 163 | 群、环、域、模、有序代数、和与积 |
| `CategoryTheory` | 1140 | 278 033 | 范畴、函子、极限、阿贝尔范畴 |
| `Analysis` | 817 | 256 242 | 赋范空间、导数、特殊函数、内积空间 |
| `RingTheory` | 735 | 193 835 | 理想、环上的多项式、局部化、Noetherian环 |
| `Topology` | 707 | 201 318 | 拓扑空间、度量空间、紧致性、连续性 |
| `Data` | 663 | 143 584 | 数、列表、有限集、矩阵、多项式 |
| `Tactic` | 420 | 84 922 | Mathlib 的策略，例如`ring`、`linarith`和`positivity` |
| `LinearAlgebra` | 391 | 115 088 | 张成、基、维数、矩阵作为映射、特征值 |
| `MeasureTheory` | 342 | 124 287 | 测度、积分、$L^p$空间 |
| `Order` | 335 | 101 344 | 偏序、格、滤子 |
| `NumberTheory` | 254 | 79 557 | 素数、同余、算术函数、$p$进数 |
| `Combinatorics` | 192 | 60 298 | 图，有限集合族，加性组合数学 |

`Data`包含基本类型：`Data/Nat`表示自然数，`Data/List`表示列表，`Data/Matrix`表示条目数组形式的矩阵。一个结构的理论放在它所属学科的文件夹里。矩阵的定义在`Data/Matrix`，行列式在`LinearAlgebra/Matrix/Determinant`。`Tactic`存放程序而不是定理：第 7 章的每个策略在那里都有文件。

F1 的内容分布在几个文件夹中。初等逻辑在`Basic/Logic`和`Logic`，集合在`Data/Set`，数系在`Data/Nat`、`Data/Int`、`Data/Rat`和`Basic/Real`。双射在`Logic/Equiv`，关系和序在`Order`，基数在`SetTheory/Cardinal`，同余在`Data/ZMod`和`NumberTheory`。A1 的内容主要在两个地方，如@fig:mlib-a1-map所示。代数在`LinearAlgebra`，关于长度和角度的章节在`Analysis/InnerProductSpace`，因为 Mathlib 把内积看作分析的一部分。数组形式的矩阵在`Data/Matrix`，线性微分方程在`Analysis/ODE`。

::: figure fig:mlib-a1-map {fig=f4-mlib-a1-map width=0.8}
左侧是 A1 的章节，连接到存放其内容的 Mathlib 文件夹。有六章用到`LinearAlgebra/Matrix`中的文件。关于向量的章节以及从正交性到 SVD 的章节归入`Analysis/InnerProductSpace`（彩色线）。Mathlib 没有主成分分析的文件夹。
:::

## 名字的模

在 Lean 中，环境知道每个声明属于哪个模块。这个函数会查它：

```lean
open Lean in
/-- The module that declares the constant `n`. -/
def F4.moduleOf (n : Name) : CoreM Name := do
  let env ← getEnv
  let some i := env.getModuleIdxFor? n | throwError "{n} is not imported"
  return env.header.moduleNames[i.toNat]!

#eval F4.moduleOf ``Nat.Prime
#eval F4.moduleOf ``Module.finrank
#eval F4.moduleOf ``LinearMap.ker
#eval F4.moduleOf ``LinearMap.finrank_range_add_finrank_ker
#eval F4.moduleOf ``Real
#eval F4.moduleOf ``Real.pi
#eval F4.moduleOf ``Nat.succ_le_iff
#eval F4.moduleOf ``Function.Injective
```

```text
`Mathlib.Data.Nat.Prime.Defs
`Mathlib.LinearAlgebra.Dimension.Finrank
`Mathlib.Algebra.Module.Submodule.Ker
`Mathlib.LinearAlgebra.FiniteDimensional.Lemmas
`Mathlib.Basic.Real.Basic
`Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic
`Init.Data.Nat.Basic
`Init.Data.Function
```

``` ``Nat.Prime ``` makes a name and checks that a declaration of that name exists. The output shows three things. First, the rank-nullity theorem in the form of A1 is in `FiniteDimensional/Lemmas`, a file of further results, not in a file called rank nullity. Second, the type `Real` is in `Basic/Real`, but the number $\pi$ is defined in the folder of special functions, since Mathlib defines it from the cosine. Third, some names come from Lean itself, in modules that start with `Init`：Lean 自带一个小型的自然数和函数库，Mathlib 基于它构建。

模块名常常以`Defs`、`Basic`或`Lemmas`结尾。文件`Defs`包含定义，引理和导入都很少。文件`Basic`包含第一批结论。文件夹中的其他文件包含理论内容。这种划分使定义可以低成本地导入，第 5.3 节有说明。

::: check chk:mlib-folders
1. 你预期在哪个顶层文件夹里能找到连续函数的定义？导数的定义？质数的定义？
2. `#eval F4.moduleOf ``nat.prime`会做什么（名字小写），它何时会失败？
3. 为什么矩阵的行列式不在文件夹`Data/Matrix`中？
:::
