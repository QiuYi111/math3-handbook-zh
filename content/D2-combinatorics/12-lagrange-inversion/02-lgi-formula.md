---
title: 拉格朗日反演公式
---

本节给出拉格朗日公式中$T$及其幂的系数，并用形式洛朗级数证明它。证明简短，但未能说明为何会出现因子$1/n$。在@sec:lgi-plane-trees中的树的证明解释了这一点。

::: theorem thm:lgi-lagrange-inversion (拉格朗日反演公式) {lean="none: needs residues of formal Laurent series, not in Mathlib"}
设$\phi$为一个形式幂级数，设$T$为满足$T = x \, \phi(T)$且具有$T(0) = 0$的解。则对$n \ge 1$，
$$ [x^n] \, T = \frac{1}{n} [w^{n-1}] \, \phi(w)^n . $$ {#eq:lgi-lagrange}
:::

该方程从已知级数$\phi$的系数中给出$T$的每一项系数。这便是**拉格朗日反演公式**。$T$的幂次也有类似的形式。

::: theorem thm:lgi-lagrange-powers (幂的拉格朗日反演) {lean="none: rests on Lagrange inversion"}
设$\phi$和$T$与@thm:lgi-lagrange-inversion中的相同，则对$k \ge 1$和$n \ge 1$，
$$ [x^n] \, T^k = \frac{k}{n} [w^{n-k}] \, \phi(w)^n . $$ {#eq:lgi-powers}
对于$n < k$两边都为0。
:::

情形$k = 1$是@thm:lgi-lagrange-inversion。在证明之前，先看两个例子。

::: example ex:lgi-catalan-motzkin (卡塔兰数和莫茨金数)
对于平面树，$\phi(w) = 1/(1 - w)$。由 D1 的@eq:gf-negative-powers，$(1 - w)^{-n}$中$w^m$的系数是$\binom{m + n - 1}{n - 1}$。所以
$$ [x^n] \, P = \frac{1}{n} \binom{2n - 2}{n - 1} = C_{n-1} , \qquad [x^n] \, P^k = \frac{k}{n} \binom{2n - k - 1}{n - 1} . $$
有$n$个节点的平面树由$C_{n-1}$计数，正如第1章用树的轮廓所得出的。第二个公式计数了由$k$棵平面树组成的序列，这些树总共有$n$个节点。

每个节点最多有两个孩子的平面树满足$\phi(w) = 1 + w + w^2$。第7章说明，这类树由莫茨金数计数：有$M_{n-1}$棵这样的树有$n$个节点。所以
$$ M_{n-1} = \frac{1}{n} [w^{n-1}] \, (1 + w + w^2)^n . $$
对于$n = 4$，$(1 + w + w^2)^4$的系数是$1, 4, 10, 16, 19, \dots$，并且$16/4 = 4 = M_3$。
:::

## 形式洛朗级数

$w$上的[形式洛朗级数]{.idx}是级数$F = \sum_{n \ge -m} a_n w^n$，其中只有有限多个负次数的项。加法和乘法像幂级数一样定义，乘积的每个系数仍然是有限和。洛朗级数$F \ne 0$有一个最低次数$m$，且$a_m \ne 0$。于是$F = w^m U(w)$，其中$U$是幂级数，且$U(0) \ne 0$，而$F$的逆是$w^{-m} U(w)^{-1}$。导数$F' = \sum n a_n w^{n-1}$满足和与积的求导法则，和幂级数一样。

系数$[w^{-1}] F$是$F$的[形式留数]{.idx}。它有两个性质，证明靠它们完成。

::: proposition prop:lgi-residue (两个留数) {lean="none: needs the derivative of formal Laurent series, not in Mathlib"}
1. 对每个形式洛朗级数$F$，有$[w^{-1}] \, F' = 0$。
2. 若$F = w^m U(w)$，其中$m$是整数，$U$是幂级数，且$U(0) \ne 0$，则$[w^{-1}] \, F'/F = m$。
:::

::: proof
1. $F'$中$w^{-1}$项来自$F$的$a_0 w^0$项，其系数是$0 \cdot a_0 = 0$。
2. 由乘积法则，$F' = m w^{m-1} U + w^m U'$，所以$F'/F = m/w + U'/U$。由于$U(0) \ne 0$，商$U'/U$是幂级数，没有$w^{-1}$项。
:::

## 留数法的证明

::: proof
我们证明@thm:lgi-lagrange-powers。先假设$\phi_0 \ne 0$。那么$\psi(w) = w/\phi(w)$是幂级数，且$\psi(0) = 0$，系数$1/\phi_0 \ne 0$是$w$的系数。由于$T = x \, \phi(T)$意味着$\psi(T) = x$，所以级数$T$是$\psi$的复合逆。由@thm:lgi-unique-solution，它也是另一边的逆：$T(\psi(w)) = w$。

写$T^k = \sum_m a_m x^m$，放$x = \psi(w)$。然后
$$ w^k = \sum_{m \ge k} a_m \, \psi(w)^m . $$
用乘积法则求导，再除以 $\psi^n$：
$$ \frac{k \, w^{k-1}}{\psi(w)^n} = \sum_{m \ge k} m \, a_m \, \psi^{m-n-1} \psi' . $$
当$m \ne n$时，项$\psi^{m-n-1} \psi'$是$\psi^{m-n}/(m - n)$的导数，所以由@prop:lgi-residue它的留数为 0。当$m = n$时，该项是$\psi'/\psi$，留数为 1，因为$\psi = w \cdot (1/\phi)$。$m$对应的项没有低于$w^{m-n-1}$的项，所以和中每个系数都是有限和，我们可以逐项取留数。因此
$$ n \, a_n = [w^{-1}] \, k \, w^{k-1} \psi(w)^{-n} = k \, [w^{-1}] \, w^{k-1-n} \phi(w)^n = k \, [w^{n-k}] \, \phi(w)^n . $$

若$\phi_0 = 0$，则$T = 0$，且@eq:lgi-powers的左边为0。级数$\phi^n$中没有低于$w^n$的项，因此右边也为0。
:::

证明把系数求成一个留数：
$$ [x^n] \, T^k = \frac{k}{n} [w^{-1}] \, \frac{w^{k-1}}{\psi(w)^n} . $$ {#eq:lgi-residue-form}
这种形式只需要级数$\psi$，当给出级数$\psi$而要求它的逆时，这是最自然的形式。N5 复分析把$[w^{-1}]$看作绕 0 的围道积分，这时同样的计算就是积分中的变量替换$x = \psi(w)$。

::: example ex:lgi-inverse-series (级数的逆)
设$\psi(w) = w - w^3$，设$G$为其复合逆。由@eq:lgi-residue-form与$k = 1$，
$$ [x^n] \, G = \frac{1}{n} [w^{-1}] \, w^{-n} (1 - w^2)^{-n} = \frac{1}{n} [w^{n-1}] \, (1 - w^2)^{-n} . $$
当$n$为偶数时它为 0。当$n = 2j + 1$时它是$\frac{1}{2j + 1}\binom{3j}{j}$，所以$G = x + x^3 + 3x^5 + 12x^7 + \dots$。这些就是下一节的三叉树。
:::

## 算法

@eq:lgi-powers需要幂$\phi^m$，其中$m < N$，才能求出前$N$个系数。每个幂都是由前一个幂乘一次级数得到的。

::: algorithm alg:lgi-lagrange (拉格朗日反演)
1. 输入：$\phi_0, \dots, \phi_{N-1}$和一个整数$k \ge 1$
2. $p \leftarrow 1$，该级数 $\phi^0$
3. 对于$m = 1, 2, \dots, N - 1$：
4. | $p \leftarrow p \, \phi$，在$w^{N-1}$后截断
5. | 若$m \ge k$：$t_m \leftarrow \frac{k}{m} \, p_{m-k}$
6. 返回$t_k, \dots, t_{N-1}$，即$T^k$的系数
:::

循环做$N - 1$次级数乘法，每次长度为$N$，所以需要$O(N^3)$次数值运算。迭代做$N$次复合，每次有$N$个乘积，所以需要$O(N^4)$。Go 函数`Powers`用精确有理数实现这个算法，而`Coeffs`是$k = 1$的情形。`examples/D2/lagrange`的测试对六个级数$\phi$把结果与@prop:lgi-iteration的迭代比较，并检验到$x^{15}$为止的$T = x \, \phi(T)$。

```go file=examples/D2/lagrange/lagrange.go region=formula
p := series.One(n) // p = phi^m, known modulo w^n
for m := 1; m < n; m++ {
    p = series.Mul(p, ph)
    if m >= k {
        t[m].Mul(p[m-k], big.NewRat(int64(k), int64(m)))
    }
}
```

::: check chk:lgi-formula
1. 对$T = x \, (1 + T)^2$用@eq:lgi-lagrange求$[x^n] \, T$，并与@chk:lgi-equations比较。
2. 用@eq:lgi-powers求平面树的$[x^5] \, P^2$，并通过平方$x + x^2 + 2x^3 + 5x^4$来检验它。
3. 求 $[w^{-1}] \, (1 + w)^5/w^3$ 和 $[w^{-1}] \, \bigl((1 + w)^5\bigr)'$。
:::
