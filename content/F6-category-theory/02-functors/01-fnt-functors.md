---
title: 函子
---

群同态保持乘法和单位元。函子是这一思想在更高层次上的体现：一个保持复合和恒等映射的范畴映射。

## 定义

::: definition def:fnt-functor (函子)
设$\mathcal{C}$和$\mathcal{D}$为范畴。一个**函子**$F \colon \mathcal{C} \to \mathcal{D}$将

1. 每个对象$X$（属于$\mathcal{C}$）对应一个对象$F(X)$（属于$\mathcal{D}$），且
2. 对$\mathcal{C}$中的每一个态射$f \colon X \to Y$，对应$\mathcal{D}$中的一个态射$F(f) \colon F(X) \to F(Y)$。

使得对每个对象 $X$ 成立 $F(1_X) = 1_{F(X)}$，且当 $g \circ f$ 有定义时成立 $F(g \circ f) = F(g) \circ F(f)$。
:::

::: lean def:fnt-functor
:::

我们常将$FX$和$Ff$写作$F(X)$和$F(f)$。这两条法则说明，$F$将$\mathcal{C}$的每一个交换图映为$\mathcal{D}$的交换图。三角形$h = g \circ f$映为三角形$F(h) = F(g) \circ F(f)$。

总是存在两个函子。恒等函子$1_{\mathcal{C}}$将每个对象和每个态射映到自身。对于对象$D$（属于$\mathcal{D}$），以$D$为值的常值函子将每个对象映到$D$，将每个态射映到$1_D$。两个函子$F \colon \mathcal{C} \to \mathcal{D}$和$G \colon \mathcal{D} \to \mathcal{E}$有复合$G \circ F$，满足$(G \circ F)(X) = G(F(X))$和$(G \circ F)(f) = G(F(f))$。它是一个函子，因为$G(F(g \circ f)) = G(F(g) \circ F(f)) = G(F(g)) \circ G(F(f))$，同样的性质也对恒等成立。

## 遗忘函子与自由函子

::: example ex:fnt-forgetful (遗忘函子)
**遗忘函子**保留对象的部分结构，遗忘其余部分。

1. $U \colon \mathsf{Grp} \to \mathsf{Set}$将群映为其元素集合，将同态映为其对应的映射。恒等映射映为恒等映射，同态的复合对应其映射的复合。
2. $\mathsf{Ring} \to \mathsf{Ab}$将环$R$映射到阿贝尔群$(R, +)$，并忽略乘法结构。环同态保持加法，因此它是加法群的同态。
3. $\mathsf{Top} \to \mathsf{Set}$遗忘拓扑，$\mathsf{Vect}_K \to \mathsf{Ab}$遗忘标量。
4. $\mathsf{Ab} \to \mathsf{Grp}$遗忘乘积是可交换的这一事实。这个函子将每个对象和每个态射映到自身，如同子范畴的包含。
:::

另一个方向更难，因为必须构建结构。一个**自由函子**在集合上构建自由对象。

::: example ex:fnt-free (自由函子)
1. 自由群给出一个函子$F \colon \mathsf{Set} \to \mathsf{Grp}$。一个集合$S$映为$S$中约化词构成的群$F(S)$（A3 第 11 章）。一个映射$f \colon S \to T$映为同态$F(f) \colon F(S) \to F(T)$，它将每个字母$s$替换为$f(s)$并约化。由泛性质，$F(f)$是唯一一个在字母上与$f$一致的同态。函子法则由这一唯一性得出：$F(g) \circ F(f)$和$F(g \circ f)$在字母上都与$g \circ f$一致。
2. 自由向量空间给出$\mathsf{Set} \to \mathsf{Vect}_K$。一个集合$S$映为空间$K^{(S)}$，其中的函数$S \to K$在有限集外为零，基为$e_s$（$s \in S$）。一个映射$f$映为线性映射，满足$e_s \mapsto e_{f(s)}$。
3. 同样地，自由阿贝尔群$\mathbb{Z}^{(S)}$给出$\mathsf{Set} \to \mathsf{Ab}$。
:::

@fig:cat-opening图（a）中的自由群有两种箭头：集合之间的映射和同态。函子$F$和$U$连接了这两类箭头。第六章表明，它们是一对伴随函子。

## 前面书籍中的函子

::: example ex:fnt-functors (更多函子)
1. *阿贝尔化。* 将群$G$映到$G/G'$，即其最大的阿贝尔商（A3，@prop:hom-abelianization）。同态$f \colon G \to H$将交换子映为交换子，因此$f(G') \subseteq H'$，且$f$诱导出$\bar f \colon G/G' \to H/H'$，$gG' \mapsto f(g)H'$。这些法则成立，因为$\bar f$是在代表元上计算的。这是一个函子$\mathsf{Grp} \to \mathsf{Ab}$。
2. *路径连通分支。* 将空间$X$映为其路径连通分支的集合$\pi_0(X)$（G1，@def:tcon-path-component）。连续映射$f \colon X \to Y$将从$x$到$x'$的路径映为从$f(x)$到$f(x')$的路径。因此，它将每个路径连通分支映到一个路径连通分支，并给出一个映射$\pi_0(f) \colon \pi_0(X) \to \pi_0(Y)$。这是一个函子$\pi_0 \colon \mathsf{Top} \to \mathsf{Set}$。
3. *幂集。* 将集合$X$映为其幂集$\mathcal{P}(X)$，将映射$f \colon X \to Y$映为直接像$\mathcal{P}(f) \colon S \mapsto f(S)$。于是$\mathcal{P}(g \circ f)(S) = g(f(S))$，$\mathcal{P}(1_X)(S) = S$。这是协变幂集函子$\mathsf{Set} \to \mathsf{Set}$。
4. *幺半群与预序。* 设$M$和$N$为幺半群。函子$\mathsf{B}M \to \mathsf{B}N$将唯一对象映到唯一对象，将$M$的元素（即态射）映到$N$的元素。法则表明$F(1) = 1$和$F(ab) = F(a) F(b)$。因此，函子$\mathsf{B}M \to \mathsf{B}N$是幺半群同态。同样，两个预序所对应范畴之间的函子就是单调映射，如@fig:fnt-functor所示：若$x \le y$，就有箭头$x \to y$，因而有箭头$F(x) \to F(y)$。
:::

## 函子保持什么

一个函子会保持所有复合之间的等式。第一章中由这样的等式定义的每一个概念也会被保留。

::: proposition prop:fnt-preserves-iso (函子保持同构)
设$F \colon \mathcal{C} \to \mathcal{D}$是一个函子。若$f \colon X \to Y$是$\mathcal{C}$的同构，则$F(f)$是$\mathcal{D}$的同构，且$F(f)^{-1} = F(f^{-1})$。因此$X \cong Y$蕴含$F(X) \cong F(Y)$。
:::

::: proof
$F(f^{-1}) \circ F(f) = F(f^{-1} \circ f) = F(1_X) = 1_{F(X)}$，同样地 $F(f) \circ F(f^{-1}) = 1_{F(Y)}$。
:::

::: lean prop:fnt-preserves-iso
:::

这个命题是检验两个对象是否同构的快捷方法。空间$\mathbb{R}$和$\mathbb{R} \setminus \{0\}$不是同胚的，因为$\pi_0$将它们分别映为有$1$个和$2$个元素的集合。群$S_3$和$\mathbb{Z}/6$不同构，因为阿贝尔化将它们分别映为$\mathbb{Z}/2$和$\mathbb{Z}/6$。本章末尾的 Lean 练习在 Mathlib 中证明了这个命题。

同样的证明表明，函子保持分裂单射和分裂满射。它不保持所有的单射。在范畴$\mathsf{2}$中，箭头$u \colon 0 \to 1$是单射，因为预序中的每个箭头都是单射。设$F \colon \mathsf{2} \to \mathsf{Set}$将$0$映到$\{a, b\}$，将$1$映到$\{c\}$，并将$u$映到常值映射。这是一个函子，而$F(u)$不是单射，因此它不是$\mathsf{Set}$中的单射。

## 检查一个函子

对于有限范畴，这些法则是有限的检验。包`functors`将函子存为两个列表：每个对象的像和每个态射的像，即`fincat`的表格中的数字。

::: algorithm alg:fnt-check (一个有限范畴的映射是否是函子？)
1. 对于$\mathcal{C}$中的每个态射$f \colon x \to y$
2. | 如果$F(f)$不从$F(x)$到$F(y)$，返回“no”
3. 对于$\mathcal{C}$中的每一个对象$x$
4. | 若 $F(1_x) \neq 1_{F(x)}$，返回 "no"
5. 对每一对满足$g \circ f$有定义的$g, f$
6. | 若 $F(g \circ f) \neq F(g) \circ F(f)$，返回 "no"
7. 返回 "a functor"
:::

::: lean alg:fnt-check
:::

```go file=examples/F6/functors/functors.go region=fcheck
for f := range C.Src {
    if D.Src[F.Mor[f]] != F.Ob[C.Src[f]] || D.Tgt[F.Mor[f]] != F.Ob[C.Tgt[f]] {
        return fmt.Errorf("F(%s) does not go from F(source) to F(target)", C.Name(f))
    }
}
for x := 0; x < C.Objects; x++ {
    if F.Mor[C.Id[x]] != D.Id[F.Ob[x]] {
        return fmt.Errorf("F does not send the identity of %d to an identity", x)
    }
}
for g := range C.Src {
    for f := range C.Src {
        if gf := C.Comp[g][f]; gf != fincat.None && F.Mor[gf] != D.Comp[F.Mor[g]][F.Mor[f]] {
            return fmt.Errorf("F(%s ∘ %s) is not F(%s) ∘ F(%s)", C.Name(g), C.Name(f), C.Name(g), C.Name(f))
        }
    }
}
```

测试`TestMonotoneMapIsAFunctor`构造出@fig:fnt-functor的函子并对其检验。测试`TestBrokenFunctor`将平行对映到自身，将对象$1$的恒等态射映到$0$的恒等态射，并看到检验失败。该态射不是从$F(1)$到$F(1)$。对于有$m$个态射的范畴，该检验约需$m^2$步。

::: check chk:fnt-functors
1. 阿贝尔化函子对将置换映到其符号的同态$S_3 \to \{\pm 1\}$做了什么？
2. 设$F \colon \mathsf{B}(\mathbb{Z}, +) \to \mathsf{B}(\mathbb{Z}, +)$将$n$映到$3n$。$F$是函子吗？$n \mapsto n + 1$是函子吗？
3. 用$\pi_0$证明圆周和八字形与两个不相交圆周之并不同胚。
:::
