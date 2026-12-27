---
title: 在Lean中的可达性
---

## Mathlib 中的有向图 {#sec:gra-lean-link link=F4}

本节把本章与 F4 联系起来，本书其余部分不依赖它。Mathlib 有一个结构`Digraph V`，表示顶点类型为`V`的有向图。它只有一个字段`Adj : V → V → Prop`，说明哪些点对是弧。可达性就是这个关系的自反传递闭包，即`Relation.ReflTransGen G.Adj`；长度至少为1的路径给出`Relation.TransGen G.Adj`。该列表定义了一个四个顶点的图，弧为$01, 12, 20, 23$。

```lean
def G : Digraph (Fin 4) where
  Adj u v := (u, v) ∈ [((0 : Fin 4), (1 : Fin 4)), (1, 2), (2, 0), (2, 3)]

instance : DecidableRel G.Adj := fun u v => by unfold G; infer_instance

example : Relation.ReflTransGen G.Adj 0 3 := by
  apply Relation.ReflTransGen.head (b := 1) (by decide)
  apply Relation.ReflTransGen.head (b := 2) (by decide)
  exact Relation.ReflTransGen.single (by decide)

example : Relation.TransGen G.Adj 0 0 :=
  .tail (.tail (.single (show G.Adj 0 1 by decide)) (show G.Adj 1 2 by decide))
    (show G.Adj 2 0 by decide)

example : ¬ G.Adj 3 0 := by decide

#check @Quiver.Path
-- @Quiver.Path : {V : Type u_2} → [Quiver V] → V → V → Type (max u_2 u_1)
```

第一个`example`逐步构建路径$0, 1, 2, 3$：`head`把一条弧加在路径前面，`single`是只含一条弧的路径。每条弧由`decide`检查，因为有限列表中的成员关系是可判定的。第二个`example`是环$0, 1, 2, 0$，用`tail`从后往前构建。Mathlib 还有`Quiver.Path`，这个类型的元素就是路径本身，而不仅仅是路径存在这件事。返回路径的程序，比如@alg:gra-bellman-ford的父指针所对应的程序，更符合这个类型。

## 相互可达性

$\leftrightarrow$在@sec:gra-strong中是等价关系，这个证明有三行，Lean 中的证明也只有三行。

```lean
def Mutual {V : Type*} (G : Digraph V) (u v : V) : Prop :=
  Relation.ReflTransGen G.Adj u v ∧ Relation.ReflTransGen G.Adj v u

theorem mutual_equivalence {V : Type*} (G : Digraph V) : Equivalence (Mutual G) where
  refl _ := ⟨.refl, .refl⟩
  symm h := ⟨h.2, h.1⟩
  trans h k := ⟨h.1.trans k.1, k.2.trans h.2⟩
```

字段`refl`在两个方向上都用长度为0的路径。字段`symm`交换这两条路径。字段`trans`用`ReflTransGen.trans`把两条路径接起来，先由$u$经$v$到$w$，再由$w$经$v$到$u$。`Mutual G`的等价类是@def:gra-strong-component的强连通分量。定义`Mutual`和这个定理都是新的。

## 不带方向的图

对于无向图，Mathlib 给出 D1 的事实`SimpleGraph`。

```lean
example {V : Type*} (H : SimpleGraph V) : Equivalence H.Reachable :=
  H.reachable_is_equivalence

example {V : Type*} (H : SimpleGraph V) (hc : H.Connected) (u v w : V) :
    H.dist u w ≤ H.dist u v + H.dist v w :=
  hc.dist_triangle

#check @SimpleGraph.dist
-- @SimpleGraph.dist : {V : Type u_1} → SimpleGraph V → V → V → ℕ
```

`SimpleGraph.Reachable`是可达性，它是等价关系，等价类就是连通分量。`SimpleGraph.dist`是最短路中的边数，也就是广度优先搜索找到的距离（@thm:bfs-distance），并且在连通图中满足三角不等式。Mathlib 没有定义在`Digraph`上的加权距离$\delta$，所以@thm:gra-bellman-ford和@thm:gra-floyd-warshall没有在 Lean 中陈述。

## 卡恩算法与线性扩展

Lean 中的程序也能进行计算。函数`kahn`重复@alg:gra-kahn的步骤：每次选第一个还没有被删除、且没有剩余顶点指向它的顶点。参数`fuel`限定了步数，所以 Lean 接受这种递归。

```lean
def kahn (n : ℕ) (arcs : List (ℕ × ℕ)) : List ℕ :=
  go n (List.range n) []
where
  go : ℕ → List ℕ → List ℕ → List ℕ
    | 0, _, out => out
    | fuel + 1, rest, out =>
      match rest.find? (fun v => arcs.all fun (u, w) => w != v || !rest.contains u) with
      | none => out
      | some v => go fuel (rest.erase v) (out ++ [v])

#eval kahn 6 [(0, 1), (0, 3), (1, 2), (3, 2), (3, 4), (2, 5), (4, 5)]
-- [0, 1, 3, 2, 4, 5]
#eval kahn 3 [(0, 1), (1, 2), (2, 1)]
-- [0]

example {α : Type*} (r : α → α → Prop) [IsPartialOrder α r] :
    ∃ s : α → α → Prop, IsLinearOrder α s ∧ r ≤ s :=
  extend_partialOrder r
```

在@fig:gra-kahn的图中，取$a, \dots, f$为$0, \dots, 5$，这个函数给出图中的顺序$a, b, d, c, e, f$。在第二个图中，环$1, 2, 1$使输出在0之后停住，正如@prop:gra-kahn所说。这个函数是新的，其正确性不在这里证明。这是对两个输入的计算。

无环图中的可达性是偏序，拓扑序是扩展它的全序。Mathlib 的定理`extend_partialOrder`说，每个偏序$r$都能扩展成全序$s$，其中$r \le s$表示扩展关系。对有限无环图来说，这就是@thm:gra-topological-sort存在性那一半。Mathlib 的证明用 Zorn 引理，对无限集也成立，但它不能计算出这个序。Mathlib 还有`LinearExtension α`，这是一个带有这种全序的类型。本章的界$O(n + m)$没有在 Lean 中陈述。
