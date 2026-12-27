---
title: 导入与导入图
---

一个Lean文件只有在导入声明它的文件后才能使用该声明，可以直接导入，也可以通过其他文件间接导入。前几章中的第`import Mathlib`行导入了文件`Mathlib.lean`，而该文件又导入了库中全部8712个文件。

## 文件头

A1 中线性映射的秩-零度定理是`LinearMap.finrank_range_add_finrank_ker`，位于文件`Mathlib/LinearAlgebra/FiniteDimensional/Lemmas.lean`的第173行。该文件以以下几行开头。

```text
/-
Copyright (c) 2019 Chris Hughes. All rights reserved.
Released under Apache 2.0 license as described in the file LICENSE.
Authors: Chris Hughes
-/
module

public import Mathlib.LinearAlgebra.Dimension.DivisionRing
public import Mathlib.LinearAlgebra.Dimension.FreeAndStrongRankCondition
public import Mathlib.LinearAlgebra.FiniteDimensional.Basic
public import Mathlib.Tactic.IntervalCases

/-!
# Finite-dimensional vector spaces

This file contains some further development of finite-dimensional vector spaces, their dimensions,
and linear maps on such spaces.

Definitions are in `Mathlib/LinearAlgebra/FiniteDimensional/Defs.lean`
and results that require fewer imports are in `Mathlib/LinearAlgebra/FiniteDimensional/Basic.lean`.
-/

@[expose] public section

assert_not_exists Monoid.exponent Module.IsTorsion
```

每个 Mathlib 文件都具有这种形式。注释给出版权、许可和作者信息。`module`表示该文件使用了 Lean 的模块系统：其声明默认私有，除非标记为公开；`public section`标记其后的所有权声明。属性`@[expose]`还允许其他文件展开这些定义。`public import`将已导入的声明传递给导入本文件的每个文件，而普通的`import`则把这些声明保留在本文件中。以`/-!`开头的注释用于说明该模块，网页上的文档页面正是根据这类注释生成的。

最后一行是一个测试。如果命令`assert_not_exists`所指名的声明在作用域内，该命令就会失败。这里表示该文件不得依赖幺半群的指数或挠模。其他地方若有改动增加了这类导入，这一行就会失败，修改者便会知道导入该文件的成本增加了。

## 导入图

::: definition def:mlib-import-graph (导入图) {lean="none: a graph made from the headers of the files, not a declaration"}
库的**导入图**是一个有向图：每个文件是一个顶点，当文件$a$导入文件$b$时，有一条边$a \to b$。Lean 会拒绝造成环的导入，所以该图没有环。若一个文件不导入库中的任何文件，则其*深度*为$0$；否则，其深度等于它所导入文件的最大深度加一。
:::

来自库外的导入（例如 Lean 自身的文件）不是顶点。一个文件可以使用它能沿图中路径到达的文件中的声明。由于该图没有环，深度有定义，而且意义直接。

::: proposition prop:mlib-depth (深度是最长路径的长度) {lean="none: a fact about finite graphs, used here for files"}
在一个有限的无环有向图中，顶点$a$的深度是从$a$出发的路径的最大长度。对每条边$a \to b$，$a$的深度大于$b$的深度。
:::

::: proof
无环图中的路径不会重复经过同一个顶点，所以从$a$出发的路径的边数少于图的顶点数，并且从$a$出发的最长路径存在。设$\ell(a)$为它的长度。对$\ell(a)$进行归纳。若$\ell(a) = 0$，则$a$没有出边，其深度为$0$。否则，每条边$a \to b$后接一条从$b$出发的最长路径，就构成一条从$a$出发的路径，所以$\ell(b) + 1 \le \ell(a)$。从$a$出发的最长路径以某条边$a \to b$开始，然后沿一条从$b$出发的路径延伸，所以对这个$b$有$\ell(a) \le \ell(b) + 1$。因此，$\ell(a)$是各条边$a \to b$对应的值$\ell(b) + 1$中的最大值，并且每条这样的边上的$b$都满足$\ell(b) < \ell(a)$。由归纳假设，$\ell(b)$是$b$的深度，所以由定义，$\ell(a)$是$a$的深度。第二个结论就是不等式$\ell(b) + 1 \le \ell(a)$。
:::

深度会影响构建。只有在其导入的所有文件都编译完成后，一个文件才能被编译。因此，只要有足够的核心，深度为$d$的文件就会在深度更小的文件编译完成后同时编译。最大深度是必须依次编译的最长文件链的长度。

## 统计导入图

程序`examples/F4/mathlibstats`读取一份 Mathlib 的检出副本，并计算导入图。它的函数`Imports`读取每个文件的开头：跳过注释以及`module`、`public`和`meta`这几个词，遇到第一行不是导入的行就停止。

::: algorithm alg:mlib-count (导入图中的深度)
1. 给定一个库的文件，每个文件都带有它的导入
2. 对每个深度未知的文件$a$，访问$a$
3. 访问$a$：把$a$标记为忙碌，并令$d \leftarrow 0$
4. | 对$a$的每个属于本库文件的导入$b$
5. | | 若$b$的深度未知且$b$忙碌，就停止：导入中有环
6. | | 若$b$的深度未知，访问$b$
7. | | 令$d \leftarrow \max(d, \operatorname{depth}(b) + 1)$
8. | 令$\operatorname{depth}(a) \leftarrow d$
:::

每个文件访问一次，每个导入查看一次，所以时间与文件数加导入数成正比。在 Go 中：

```go file=examples/F4/mathlibstats/mathlibstats.go region=depth
// Depths gives each file its depth in the import graph: 0 for a file that
// imports no file of the library, and otherwise one more than the largest
// depth of the files that it imports. Imports from outside the library,
// such as Lean itself, do not count.
func Depths(files map[string]*File) (map[string]int, error) {
    depth := map[string]int{}
    busy := map[string]bool{}
    var visit func(m string) (int, error)
    visit = func(m string) (int, error) {
        if d, ok := depth[m]; ok {
            return d, nil
        }
        if busy[m] {
            return 0, fmt.Errorf("import cycle through %s", m)
        }
        busy[m] = true
        d := 0
        for _, im := range files[m].Imports {
            if _, ok := files[im]; !ok {
                continue
            }
            e, err := visit(im)
            if err != nil {
                return 0, err
            }
            d = max(d, e+1)
        }
        depth[m] = d
        return d, nil
    }
    for m := range files {
        if _, err := visit(m); err != nil {
            return nil, err
        }
    }
    return depth, nil
}
```

程序的测试在一个小型库`tiny`上检查它，这个库有四个文件，导入关系呈菱形：`Logic.Basic`在底部，`Order.Basic`和`Algebra.Group`在它上方，`Algebra.Order`在最上方，导入这两者。深度分别为0、1、1和2。最上面的文件深度是2，不是3，因为两条路径共用底部的文件。

测试`TestMathlib`在固定版本的检出副本上运行相同的代码。它得到以下计数，其中只有当两个文件都在库中时，才算一次导入：

```text
files 8712, lines 2368060, imports 23893
mean depth 77.7, deepest Mathlib.NumberTheory.ModularForms.DimensionFormulas.LevelOne at 178
depth of Mathlib.LinearAlgebra.FiniteDimensional.Lemmas 85, files it needs 1394
```

平均每个文件从库中导入不到三次，但链条很长。@fig:mlib-import-depth显示了每个深度的文件数。深度6以下有41个文件，属于`Tactic`、`Lean`和`Util`，大多是检查工具。深度6处是`Mathlib.Init`，它导入了这些检查工具，因此它上面的每个文件也都包含它们。只导入`Mathlib.Init`的193个文件中，有109个是策略，这造成了深度7处的峰值。库的一半文件位于深度54到98之间。

::: figure fig:mlib-import-depth {fig=f4-mlib-import-depth width=0.9}
固定版本下，Mathlib 在各导入图深度上的文件数量。虚线表示平均深度，为77.7。彩色条标出秩-零度定理所在的文件，深度为85。最深的文件深度为178。
:::

@fig:mlib-imports-slice展示了秩-零度定理所在文件下面最前面的两个层级。四个导入通向另外十二个文件，从环上模的维数到对有界数进行分情况讨论的策略。

::: figure fig:mlib-imports-slice {fig=f4-mlib-imports-slice width=0.85}
文件`FiniteDimensional.Lemmas`、它的四个导入，以及这些导入所导入的十二个文件。名称中省略了前缀`Mathlib.LinearAlgebra.`。在这些层级以下，该文件总共需要1394个文件。
:::

## 导入一个文件要付出什么代价

导入一个文件，就是加载该文件以及它下面每个文件的已编译形式。导入较少的文件启动更快。本文这个文件只导入了包含该定理的那一个文件：

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

#check LinearMap.finrank_range_add_finrank_ker
```

```text
LinearMap.finrank_range_add_finrank_ker.{u, v, v'} {K : Type u} {V : Type v} [Ring K] [HasRankNullity.{v, u} K]
  [StrongRankCondition K] [AddCommGroup V] [Module K V] {V₂ : Type v'} [AddCommGroup V₂] [Module K V₂]
  [Module.Finite K V] (f : V →ₗ[K] V₂) : Module.finrank K ↥f.range + Module.finrank K ↥f.ker = Module.finrank K V
```

这个命题比 A1 中的更一般。标量构成一个环`K`，并对其模有两个条件，而域同时满足这两个条件，所以它涵盖了 A1 中的每个向量空间。在本书的服务器上，当其他任务带来高负载时，检查该文件耗时14到17秒，占用2.2 GB内存。在`import Mathlib`之后运行相同的`#check`，耗时29到41秒，占用6.6 GB内存。

范围窄的导入有风险：名称必须出现在你导入的文件中。文件`Dimension.RankNullity`的名字看起来没错，但它位于深度82，并且没有导入`FiniteDimensional.Lemmas`：

```text
import Mathlib.LinearAlgebra.Dimension.RankNullity

#check LinearMap.finrank_range_add_finrank_ker
#check Real.pi
```

```text
error: Unknown constant `LinearMap.finrank_range_add_finrank_ker`
error: Unknown identifier `Real.pi`
```

对于你自己的项目，`import Mathlib`是简单的选择，本书也用它。Mathlib 本身必须采用范围窄的导入，因为改动一个文件意味着图谱中它上面的每个文件都要重新编译。在8712个文件中，有7933个直接或通过其他文件导入`Mathlib.Order.Basic`，有1673个导入秩-零度定理所在的文件。改动`Order.Basic`会让几乎整个库重新编译。这就是 Mathlib 要有已编译文件的缓存、并由`lake exe cache get`下载这些缓存的原因，也是审阅者会询问低层文件中每个新导入的原因。

::: check chk:mlib-imports
1. 如果文件`Mathlib.Algebra.Group`也导入`Mathlib.Order.Basic`，求`tiny`中四个文件的深度。
2. 如果两个文件互相导入，为什么无法计算一个文件的深度？
3. 文件`Mathlib.Order.Basic`上方有7933个文件。改动一个没有任何其他文件导入的文件后，哪些文件必须重新编译？
:::
