---
title: 提升幂等元
---

## 提升步骤

设 $N$ 是 $R$ 的双边理想，且 $a \in R$ 在 $R/N$ 中有幂等像，即 $a^2 - a \in N$。我们寻找一个幂等元 $e$ 满足 $e - a \in N$。在 $R = \mathbb{Z}/72$ 中取 $N = (6)$，元素 $a = 3$ 满足 $a^2 - a = 6 \in N$，但 $3$ 不是幂等元。该步骤
$$ a \mapsto b = 3a^2 - 2a^3 $$
像牛顿法一样：它使误差平方。记 $n = a^2 - a$ 和 $c = 1 - 2a$。则 $b - a = nc$，且 $c^2 = 1 + 4n$，所以
$$ b^2 - b = n + 2anc + n^2c^2 - nc = n(1 - c^2) + n^2c^2 = n^2(4n - 3) . $$
元素$a$、$n$、$b$和$c$是关于$a$的多项式，因此它们可交换，该计算在任意环中都成立。

::: theorem thm:jrad-lifting-idempotents (提升幂等元)
设$N$是$R$的双边幂零理想，且$a \in R$满足$n = a^2 - a \in N$。定义$a_0 = a$和$a_{i+1} = 3a_i^2 - 2a_i^3$。若$n^m = 0$且$2^k \geq m$，则$e = a_k$是幂等元，且$e - a \in N$。
:::

::: proof
我们用数学归纳法证明：$a_i - a \in N$，且$a_i^2 - a_i = n^{2^i} u_i$，其中 $u_i$ 是关于 $a$ 的整系数多项式。当 $i = 0$ 时，取 $u_0 = 1$。若对 $i$ 成立，令 $n_i = a_i^2 - a_i \in N$。上面的计算给出 $a_{i+1} - a_i = n_i(1 - 2a_i) \in N$，并且
$$ a_{i+1}^2 - a_{i+1} = n_i^2(4n_i - 3) = n^{2^{i+1}} u_i^2 (4n_i - 3) . $$
所以 $e = a_k$ 满足 $e - a \in N$ 和 $e^2 - e = n^{2^k} u_k = 0$。
:::

::: lean thm:jrad-lifting-idempotents
:::

在$\mathbb{Z}/72$中取$a = 3$，步骤为$3 \mapsto 45 \mapsto 9$（@fig:jrad-lifting）。误差$a_i^2 - a_i$依次为$6$、$36$和$0$，确实有$6^2 = 36$和$36^2 = 0$。幂等元$9$及其补元$1 - 9 = 64$把$\mathbb{Z}/72 \cong \mathbb{Z}/8 \times \mathbb{Z}/9$分成直和，因为$9 \equiv 1 \pmod 8$和$9 \equiv 0 \pmod 9$。它们分别是$\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$中幂等元$3$和$4$的提升。

::: figure fig:jrad-lifting {fig=a6-jrad-lifting width=0.8}
在圆周上标出$\mathbb{Z}/72$的$72$个元素，并标出类$3 + (6)$：共有十二个元素$3, 9, 15, \dots, 69$。步骤$a \mapsto 3a^2 - 2a^3$把$3$送到$45$，把$45$送到$9$，都在这个类内。误差$a^2 - a$依次为$6$、$36$和$0$，因此$9$是幂等元。
:::

::: algorithm alg:jrad-lift (提升一个幂等元) {lean="none: the proof needs the explicit iteration and its bound on the number of steps, which are not in Lean yet"}
输入：一个环 $R$，一个检验元素是否属于幂零理想 $N$ 的判别方法，一个满足 $a^2 - a \in N$ 的元素 $a$，以及步数上限 $s$。输出：一个满足 $e - a \in N$ 的幂等元 $e$。

1. 检查 $a^2 - a \in N$
2. 最多重复$s$次：若$a^2 = a$，则停止；否则将$a$替换为$3a^2 - 2a^3$，并检查新的$a$是否仍在旧类中，即在模$N$意义下不变
3. 检查 $a^2 = a$，并返回 $e = a$
:::

函数`Lift`（位于`examples/A6/radical`）适用于任何具备所需环运算的类型。测试在$\mathbb{Z}/72$、$\mathbb{Z}/100$以及$\mathbb{Z}/4$上的$2 \times 2$矩阵中运行它。

```go file=examples/A6/radical/radical.go region=lift
for range maxSteps {
    e2 := r.Mul(e, e)
    if r.Equal(e2, e) {
        break
    }
    e = r.Sub(r.Scale(3, e2), r.Scale(2, r.Mul(e2, e))) // 3e^2 - 2e^3
    if !inN(r.Sub(e, a)) {
        return e, errors.New("radical: a step left the class of a")
    }
}
```

一组完备的幂等元也可以提升。幂等元$e_1, \dots, e_r$当$e_i e_j = 0$（其中$i \neq j$）时称为正交的；当$e_1 + \dots + e_r = 1$时称为完备的。

::: proposition prop:jrad-lift-orthogonal (提升正交幂等元)
设$N$是$R$的双边幂零理想，$\bar e_1, \dots, \bar e_r$是$\bar R = R/N$的完备正交幂等元。则$R$中存在完备正交幂等元$e_1, \dots, e_r$，其像为$\bar e_i$。
:::

::: proof
对 $r$ 归纳。当 $r = 1$ 时，$\bar e_1 = 1$，取 $e_1 = 1$。当 $r \geq 2$ 时，由@thm:jrad-lifting-idempotents将 $\bar e_1$ 提升为幂等元 $e_1$，并令 $f = 1 - e_1$。环 $S = fRf$ 的单位元是 $f$，其元素 $y$ 满足 $e_1 y = y e_1 = 0$。映射 $S \to \bar f \bar R \bar f$ 是满射，核为 $S \cap N = fNf$，它是 $S$ 的幂零理想。元素 $\bar e_2, \dots, \bar e_r$ 在 $\bar f \bar R \bar f$ 中，因为 $\bar f = 1 - \bar e_1$ 且 $\bar e_1\bar e_i = \bar e_i\bar e_1 = 0$。它们是完备的正交幂等元，其和为 $\bar f$。由归纳假设，它们提升为 $S$ 的完备正交幂等元 $e_2, \dots, e_r$，其和为 $f$。于是 $e_1, \dots, e_r$ 两两正交，其和为 $e_1 + f = 1$。
:::

::: lean prop:jrad-lift-orthogonal
:::

## 主不可分解模

若$e$是$R$的幂等元，且$e = f + f'$，其中$f, f' \neq 0$是正交幂等元，则$Re = Rf \oplus Rf'$。这里$Rf \subseteq Re$，因为$f = fe$；同理$Rf' \subseteq Re$。又对$x \in Re$有$x = xe = xf + xf'$，由$y = rf = sf'$可得$y = yf = sf'f = 0$。反之，设$Re = A \oplus B$，其中$A, B \neq 0$，并写成$e = f + f'$，其中$f \in A$，$f' \in B$。对$x \in A$有$x = xe = xf + xf'$，其中$xf \in A$，$xf' \in B$，所以$xf = x$且$xf' = 0$。取$x = f$可得$f^2 = f$和$ff' = 0$。由于对每个$x \in A$都有$xf = x$，且$A \neq 0$，故还有$f \neq 0$。对$B$同理。所以$f$和$f'$是非零的正交幂等元。

::: definition def:jrad-principal-indecomposable (主不可分解模)
一个幂等元$e \neq 0$称为**原始幂等元**，当它不能表示为两个非零正交幂等元之和，即当$Re$不可分解时。对于左阿廷环$R$，一个**主不可分解模**是左模$Re$，其中$e$是一个原始幂等元。
:::

::: lean def:jrad-principal-indecomposable
:::

设$R$是左阿廷环且满足$J = J(R)$。将半单环$\bar R = R/J$写成简单左理想$\bar R = \bar R \bar e_1 \oplus \dots \oplus \bar R \bar e_r$的直和，具有完全正交幂等元$\bar e_i$。由@prop:jrad-lift-orthogonal可知，它们可提升到$e_1, \dots, e_r$，且$R = Re_1 \oplus \dots \oplus Re_r$成立。对于幂等元$e$，映射$Re \to \bar R \bar e$是满射，其核为$Re \cap J = Je$，因为$x = xe$对所有$x \in Re$成立。因此$Re/Je \cong \bar R \bar e$成立。该商环是$Re$的顶端。

::: proposition prop:jrad-pim-simple (主不可分解模与单模) {lean="none: the proof needs the lifting of idempotents and projective covers in several steps, a long argument that is not in Lean yet"}
设$R$是左阿廷环且满足$J = J(R)$。

1. 如果$e$是原始幂等元，则$Re/Je$是单模。
2. 对于原始幂等元$e$和$f$，$Re \cong Rf$当且仅当$Re/Je \cong Rf/Jf$。
3. 每一个单模都是某个$Re_i/Je_i$，其中$e_i$取上述的幂等元。

所以$P \mapsto P/JP$建立了主不可分解模到单模的同构类之间的一一对应。
:::

::: proof
1. 由@thm:jrad-nakayama知$Re/Je \neq 0$，因为$Re \neq 0$是有限生成的。$\bar R$的左理想$\bar R \bar e \cong Re/Je$是半单的。若它不是单模，则$\bar R \bar e = A \oplus B$且$A, B \neq 0$，其中$\bar e = \bar f + \bar f'$是正交幂等元。这些元素属于$\bar e \bar R \bar e$，因为$\bar e \bar f = (\bar f + \bar f')\bar f = \bar f$且$\bar f \bar e = \bar f$。环$eRe$有单位元$e$，且$eRe \to \bar e \bar R \bar e$是满射，其核$eJe$是幂零的。由@prop:jrad-lift-orthogonal得$e = f + f'$，其中$f, f' \in eRe$是非零正交幂等元。这与原始性矛盾。

2. 同构$Re \cong Rf$把$JRe = Je$映到$Jf$上。反之，令$\varphi : Re \to Rf/Jf$为$Re \to Re/Je$与该同构的复合。因$Re$是投射模（它是$R$的直和项），$\varphi$可提升为$\psi : Re \to Rf$。于是$\psi(Re) + Jf = Rf$，故由@thm:jrad-nakayama知$\psi$是满射。因$Rf$是投射模，$\psi$分裂，从而$Re \cong Rf \oplus \ker \psi$。因$Re$不可分解且$Rf \neq 0$，故$\ker \psi = 0$。

3. 由$\bar e_i$的选择，$Re_i/Je_i \cong \bar R\bar e_i$是单模。所以每个$e_i$都是原始幂等元。若$e_i = f + f'$中有非零正交幂等元，则$Re_i/Je_i \cong Rf/Jf \oplus Rf'/Jf'$；由@thm:jrad-nakayama知两个直和项均非零，这与单性矛盾。现设$S$是单模。由$S = \sum_i e_i S$，存在$i$和$s \in S$使$e_i s \neq 0$。映射$Re_i \to S$，$x \mapsto xs$，不是$0$，故是满射。其核含$Je_i$，因为$JS = 0$，而$Re_i/Je_i$是单模。所以核为$Je_i$，且$S \cong Re_i/Je_i$。
:::

## 两个例子

**三角环$T_2(k)$。** 幂等元$E_{11}$和$E_{22}$是原始的，因为$T_2(k)E_{jj}$是第$j$列，而各列是不可分解的，见下文计算。因此$T_2(k)$有两个主不可分解模（@fig:jrad-pims）：

- $P_1 = T_2(k) E_{11} = kE_{11}$，维数为$1$。它是单模，且$P_1 \cong S_1$。
- $P_2 = T_2(k) E_{22} = kE_{12} + kE_{22}$，维数为$2$。其根$JP_2 = kE_{12}$同构于$S_1$，其顶$P_2/JP_2$为$S_2$。子模$kE_{12}$是除$0$和$P_2$外唯一的子模，所以$P_2$不可分解。

$\bar e_1$的提升不唯一：每个$E_{11} + bE_{12}$都是$T_2(k)$中的幂等元，其像为$\bar e_1$。提升这一步在$T_3(k)$中确实起作用：$a = E_{11} + E_{23}$满足$a^2 = E_{11}$，所以$a^2 - a = -E_{23} \in J$，一步即得$3E_{11} - 2E_{11} = E_{11}$。

::: figure fig:jrad-pims {fig=a6-jrad-pims width=0.8}
$T_2(k)$的两个主不可分解模。左图：$P_1 = kE_{11}$即第一列，是单模。右图：$P_2$即第二列，其顶为$S_2$，由$E_{22}$的像张成，位于其根$kE_{12} \cong S_1$之上。箭头表示左乘$E_{12}$，它把$E_{22}$送到$E_{12}$。
:::

**群代数$\mathbb{F}_p[C_p]$。** 它是局部环，且$R/J \cong \mathbb{F}_p$。局部环中的幂等元$e$只能是$0$或$1$：因为它们的和为$1$，故$e$与$1 - e$之一是可逆元，于是$e(1 - e) = 0$。所以$1$是唯一的原始幂等元，$R$是唯一的主不可分解模。它的顶是唯一的单模$\mathbb{F}_p$，其根各级都是$\mathbb{F}_p$的$p$个副本，与@fig:jrad-loewy中的$\mathbb{F}_2[C_4]$情形相同。

::: check chk:jrad-idempotents
1. 将 $\mathbb{Z}/6$ 中的幂等元 $3$ 提升到 $\mathbb{Z}/36$。
2. $a = E_{11} + E_{12}$是$T_2(k)$的幂等元吗？$T_2(k) a = T_2(k) E_{11}$呢？$T_2(k) a \cong T_2(k) E_{11}$呢？
3. 求$\mathbb{Z}/72$的主不可分解模及其顶。
:::
