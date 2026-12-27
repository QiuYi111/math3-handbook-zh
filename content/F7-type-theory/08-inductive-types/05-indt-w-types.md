---
title: W型
---

Martin-Löf 发现了一种能容纳其他类型的归纳类型[@martinlof1984]。它的值是良基树：每个节点带一个标签，标签说明从该节点伸出多少分支，以及这些分支如何被索引。

::: definition def:indt-w-type (W型)
设$A$是一个类型，且$B : A \to \mathrm{Type}$。**W型**$\mathrm{W}_{a : A}\,B\,a$是只有一个构造子的归纳类型：
$$ \mathrm{sup} : (a : A) \to (B\,a \to \mathrm{W}_{a : A}\,B\,a) \to \mathrm{W}_{a : A}\,B\,a. $$
一个值$\mathrm{sup}\,a\,f$是带有标签$a$的节点，并为每个$b : B\,a$配备一个子树$f\,b$。一个带有空$B\,a$的标签$a$构成一个叶节点。
:::

::: lean def:indt-w-type
:::

这里$(a : A) \to \dots$是 Lean 记号中表示@def:dept-pi的 Π 型$\Pi a{:}A.\dots$。$\mathrm{sup}$的参数类型为$B\,a \to \mathrm{W}$，是严格正的，结果是$\mathrm{W}$，所以@def:indt-recursor中的方法适用。令$\mathrm{W}$为$\mathrm{W}_{a : A}\,B\,a$，递归子及其 ι 规则为
$$ \begin{aligned} \mathrm{W.rec} : {} & \{\mathrm{motive} : \mathrm{W} \to \mathrm{Sort}\,u\} \\ &\to \big((a : A) \to (f : B\,a \to \mathrm{W}) \to ((b : B\,a) \to \mathrm{motive}\,(f\,b)) \to \mathrm{motive}\,(\mathrm{sup}\,a\,f)\big) \\ &\to (t : \mathrm{W}) \to \mathrm{motive}\,t, \end{aligned} $$
$$ \mathrm{W.rec}\,s\,(\mathrm{sup}\,a\,f) \to s\,a\,f\,(\lambda b.\,\mathrm{W.rec}\,s\,(f\,b)). $$
这是 Martin-Löf 的消去规则。在 Lean 中，对`β : α → Type`而言，类型是`WType β`，构造子是`WType.mk`，对应$\mathrm{sup}$。

## 数字与树

对于自然数，取两个标签：`zero`无分支，`succ`有一个分支。Mathlib 将它们表示为 `WType.Natα`，即 `WType.Natβ zero = Empty` 和 `WType.Natβ succ = Unit`。@fig:indt-w-tree绘制了 2 的树结构。

::: figure fig:indt-w-tree {fig=f7-indt-w-tree width=1.0}
两棵 W 树。左图是数 2，表示为$\mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathrm{sup}\,\mathrm{zero}\,e))$，其中$e$是从空类型出发的函数。右图是二叉树，根为$5$，左边是叶子，右边是节点$6$，标签在`Option Nat`中，分支由`Bool`索引。
:::

::: proposition prop:indt-nat-w (ℕ 作为 W 型)
设 $N = \mathrm{W}_{a : \mathrm{Nat}\alpha}\,\mathrm{Nat}\beta\,a$，并定义 $\mathit{to} : \mathbb{N} \to N$ 和 $\mathit{from} : N \to \mathbb{N}$ 如下：
$$ \begin{gathered} \mathit{to}\,0 = \mathrm{sup}\,\mathrm{zero}\,e, \quad \mathit{to}\,(n + 1) = \mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathit{to}\,n), \\ \mathit{from}\,(\mathrm{sup}\,\mathrm{zero}\,f) = 0, \quad \mathit{from}\,(\mathrm{sup}\,\mathrm{succ}\,f) = \mathit{from}\,(f\,()) + 1, \end{gathered} $$
以$e : \mathrm{Empty} \to N$表示空类型的函数。然后$\mathit{from}\,(\mathit{to}\,n) = n$对每一个$n$，且在函数扩展性下$\mathit{to}\,(\mathit{from}\,w) = w$对每一个$w$。
:::

::: proof
映射$\mathit{to}$是`Nat.rec`，而$\mathit{from}$是`W.rec`，并就标签进行情况分析，因此方程是ι步。对$n$进行归纳，得$\mathit{from}\,(\mathit{to}\,(n+1)) = \mathit{from}\,(\mathit{to}\,n) + 1 = n + 1$。

另一侧对$N$使用到命题的递归子。在$\mathrm{sup}\,\mathrm{zero}\,f$处得到$\mathit{to}\,0 = \mathrm{sup}\,\mathrm{zero}\,e$；由于两个从`Empty`出发的函数在每一点都相同，由函数外延性得$e = f$。在$\mathrm{sup}\,\mathrm{succ}\,f$处，对每个$b : \mathrm{Unit}$都有假设$\mathit{to}\,(\mathit{from}\,(f\,b)) = f\,b$。于是得$\mathit{to}\,(\mathit{from}\,(\mathrm{sup}\,\mathrm{succ}\,f)) = \mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathit{to}\,(\mathit{from}\,(f\,())))$，它的函数在唯一一点$()$处与$f$相同，所以由函数外延性它等于$f$。
:::

::: lean prop:indt-nat-w
:::

Mathlib 中的映射表示为 `WType.ofNat` 和 `WType.toNat`，等价关系表示为 `WType.equivNat`。列表是一种带有标签 `Option α` 的树，其中 `none` 无分支，`some a` 对尾部有单一分支。二叉树具有相同的标签，在 `some a` 处有两个分支，由 `Bool` 索引。

```lean
example : WType.toNat (WType.ofNat 3) = 3 := rfl
#check WType.equivNat   -- WType.equivNat : WType WType.Natβ ≃ ℕ

def TreeB (α : Type) : Option α → Type
  | none => Empty
  | some _ => Bool
abbrev WTree (α : Type) := WType (TreeB α)
def WTree.leaf {α : Type} : WTree α := ⟨none, Empty.elim⟩
def WTree.node {α : Type} (l : WTree α) (a : α) (r : WTree α) : WTree α :=
  ⟨some a, fun b : Bool => cond b r l⟩
theorem leaf_eq {α : Type} (f : TreeB α none → WTree α) : (⟨none, f⟩ : WTree α) = WTree.leaf := by
  congr
  funext e
  exact e.elim
#print axioms leaf_eq   -- 'leaf_eq' depends on axioms: [Quot.sound]
```

定理`leaf_eq`说只有一个叶子，其证明用到`Quot.sound`，即 Lean 用来证明`funext`的公理。

## 初始代数

当动机不依赖于树时，W 型的递归子是一个折叠。它把“由标签和各分支的值构造值”的方法变成一个作用于所有树的函数，且这是唯一满足折叠方程的函数。下面，$\Sigma_{a : A}\,X$是@def:dept-sigma中的 Σ 型$\Sigma a{:}A.X$，其配对写作$\langle a, r \rangle$。

::: theorem thm:indt-w-initial (W型是初始的)
设$C$为一种类型且$c : (\Sigma_{a : A}\,(B\,a \to C)) \to C$。则$h = \mathrm{W.rec}\,(\lambda a\,f\,r.\,c\,\langle a, r \rangle) : \mathrm{W} \to C$满足
$$ h\,(\mathrm{sup}\,a\,f) = c\,\langle a, h \circ f \rangle $$
对所有$a$和$f$成立，且是定义等式。在函数外延性下，任何满足同一方程的$k : \mathrm{W} \to C$在每棵树上都等于$h$。
:::

::: proof
由 ι-规则，$h\,(\mathrm{sup}\,a\,f) \to c\,\langle a, \lambda b.\,h\,(f\,b) \rangle$，以及 $\lambda b.\,h\,(f\,b)$是 $h \circ f$。对于唯一性，通过关于 $t$ 的归纳法证明 $k\,t = h\,t$。在 $\mathrm{sup}\,a\,f$ 处，假设给出对每个 $b : B\,a$ 的 $k\,(f\,b) = h\,(f\,b)$，因此由函数扩展性得 $k \circ f = h \circ f$，并
$$ k\,(\mathrm{sup}\,a\,f) = c\,\langle a, k \circ f \rangle = c\,\langle a, h \circ f \rangle = h\,(\mathrm{sup}\,a\,f). $$
:::

::: lean thm:indt-w-initial
:::

所以$\mathrm{sup}$使得$\mathrm{W}$成为函子$X \mapsto \Sigma_{a : A}\,(B\,a \to X)$的初始代数。Lean将$h$视为`WType.elim C c`，而`WType.equivSigma`给出$\mathrm{W} \simeq \Sigma_{a : A}\,(B\,a \to \mathrm{W})$，其中$\mathrm{sup}$是其逆。

## 哪些类型是 W 型？

取一个没有索引的声明，其中每个递归参数的类型为$(\vec{y} : \vec{B}) \to T\,\vec{p}$，且没有参数类型用到递归参数。标签是构造子$c_j$，并带上其非递归参数的值；该标签处的分支是递归参数$l$，并带上其$\vec{y}$的值，当$r = 0$时为$\mathrm{Unit}$。

W 型的递归子给出$T$上的折叠，其 ι 规则按定义成立，但归纳原理需要函数外延性；有了它，所有树$\mathrm{sup}\,\mathrm{zero}\,f$都等于编码的零。再加上函数外延性，这种编码就是等价，如@prop:indt-nat-w所示。带参数的族需要带索引的 W 型，每个索引处都有标签。因此，Lean、Coq 和 Agda 把归纳声明作为基本构造，而把`WType`保留为众多归纳类型之一。

::: check chk:indt-w
1. 哪些标签以及哪些类型的分支使`α`的列表成为W型？
2. 哪棵树是`WType.ofNat 0`？
:::
