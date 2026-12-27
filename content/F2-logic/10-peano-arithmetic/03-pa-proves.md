---
title: 皮亚诺算术能证明什么
---

借助归纳纲领，F1 通过归纳证明的算术定律成为$\mathsf{PA}$的定理。我们在$\mathsf{PA}$的一个任意模型$\mathfrak{M}$中证明它们，并像在@sec:pa-axioms中一样使用完备性。要应用$\mathrm{I}_\varphi$，我们检查$\varphi(0)$以及从$\varphi(x)$到$\varphi(S(x))$的步骤（对参数的固定值）。当$\mathsf{PA}$导出公式$\varphi$的全称闭包时，我们记为$\mathsf{PA} \vdash \varphi$。

## 加法与乘法的法则

::: proposition prop:pa-add-commutative (皮亚诺算术中的运算律)
$\mathsf{PA}$证明了以下公式：

1. $0 + x = x$ 和 $S(x) + y = S(x + y)$；
2. $x + y = y + x$ 和 $(x + y) + z = x + (y + z)$；
3. $x + z = y + z \to x = y$;
4. $x \cdot y = y \cdot x$，$(x \cdot y) \cdot z = x \cdot (y \cdot z)$和$x \cdot (y + z) = x \cdot y + x \cdot z$。
:::

::: proof
我们证明第1和第2部分。@exr:pa-arith-laws要求证明第3和第4部分。

1. 设 $\varphi(x)$为 $0 + x = x$。则由 Q4 知 $\varphi(0)$成立，若 $0 + x = x$成立，则由 Q5 得 $0 + S(x) = S(0 + x) = S(x)$。因此 $\mathrm{I}_\varphi$推出 $\forall x \, \varphi(x)$。对于第二条定律，固定 $x$，对 $y$进行归纳，参数为 $x$。对于 $y = 0$，由 Q4 得 $S(x) + 0 = S(x) = S(x + 0)$。若 $S(x) + y = S(x + y)$成立，则由 Q5 两次得 $S(x) + S(y) = S(S(x) + y) = S(S(x + y)) = S(x + S(y))$。
2. 固定 $x$，并对 $y$ 进行归纳。对于 $y = 0$，由 Q4 和第一部分得 $x + 0 = x = 0 + x$。若 $x + y = y + x$，则由 Q5 和第一部分得 $x + S(y) = S(x + y) = S(y + x) = S(y) + x$。对于结合律，固定 $x$ 和 $y$，并对 $z$ 进行归纳。对于 $z = 0$，两边均等于 $x + y$。步骤为 $(x + y) + S(z) = S((x + y) + z) = S(x + (y + z)) = x + S(y + z) = x + (y + S(z))$，由 Q5 三次得到。
:::

交换律的证明是对公式$x + y = y + x$关于参数$x$使用归纳法。@prop:pa-q-not-commutative的模型满足$\mathsf{Q}$，但不满足这条归纳公理。

## 顺序

::: proposition prop:pa-order (皮亚诺算术中的顺序法则)
$\mathsf{PA}$证明了以下公式：

1. $\neg (x < x)$，和$(x < y \wedge y < z) \to x < z$；
2. $x < y \vee x = y \vee y < x$;
3. $x < S(y) \leftrightarrow x \leq y$;
4. $0 \leq x$;
5. $x < y \to x + z < y + z$，和 $(x < y \wedge z \neq 0) \to x \cdot z < y \cdot z$。
:::

::: proof
第3部分在@prop:pa-numerals中由$\mathsf{Q}$证得。第4部分由 Q3 推出，因为$0 + S(y) = S(y)$可由@prop:pa-add-commutative得出。

第1部分：由 Q8，$x < x$表示存在某个$z$使$x + S(z) = x$成立。我们对$x$归纳，证明$\forall z \, (x + S(z) \neq x)$。当$x = 0$时，由 Q1 得$0 + S(z) = S(z) \neq 0$。若$S(x) + S(z) = S(x)$，则由@prop:pa-add-commutative的第1部分得$S(x + S(z)) = S(x)$，从而由 Q2 得$x + S(z) = x$。对于传递性，若$x + S(u) = y$且$y + S(v) = z$，则$z = x + (S(u) + S(v)) = x + S(S(u) + v)$，从而$x < z$。

第2部分我们对$x$归纳，证明公式$\forall y \, (x < y \vee x = y \vee y < x)$。当$x = 0$时，由第4部分得$0 = y$或$0 < y$。假设对$x$成立，并设$y$已给定。若$y \leq x$，则由第3部分得$y < S(x)$。若$x < y$，则对某个$z$有$x + S(z) = y$。若$z = 0$，则$y = S(x)$。若$z = S(w)$，则$y = S(x + S(w)) = S(x) + S(w)$，从而$S(x) < y$。

第五部分是@exr:pa-arith-laws。
:::

在每个模型$\mathsf{PA}$中，关系$<$是一个具有最小元素$0$的线性序。由第3部分可知，没有元素严格位于$x$与$S(x)$之间，因此该序是*离散的*。

## 最小数原理

F1的良序原理指出：每一个非空自然数集合都有一个最小元素。在$\mathsf{PA}$中，这变成了一个模式，为每个公式对应一句。

::: proposition prop:pa-least-number (最小数原理)
对于每个公式$\varphi(x, \bar{y})$的$\mathcal{L}_A$，
$$ \mathsf{PA} \vdash \exists x \, \varphi(x, \bar{y}) \to \exists x \, \bigl( \varphi(x, \bar{y}) \wedge \forall z \, (z < x \to \neg \varphi(z, \bar{y})) \bigr) . $$
:::

::: proof
在$\mathsf{PA}$的模型$\mathfrak{M}$中固定$\bar{y}$的取值，并假设没有元素$x$在$\varphi$下是最小元素。设$\psi(x)$为$\forall z \, (z < x \to \neg \varphi(z))$，其参数为$\bar{y}$。则由@prop:pa-numerals的第3部分，$\psi(0)$成立。假设$\psi(x)$。若$z < S(x)$，则由@prop:pa-order的第3部分，$z < x$或$z = x$。在第一种情形，由$\psi(x)$得$\neg \varphi(z)$。在第二种情形，$\varphi(x)$会使$x$成为$\varphi$下的最小元素，故$\neg \varphi(x)$。因此$\psi(S(x))$成立，由$\mathrm{I}_\psi$得$\forall x \, \psi(x)$。现在每个$x$都满足$x < S(x)$和$\psi(S(x))$，故$\neg \varphi(x)$。因此$\neg \exists x \, \varphi(x)$。
:::

## 带余数的除法

::: proposition prop:pa-division (在PA中进行带余除法)
$\mathsf{PA} \vdash y \neq 0 \to \exists q \, \exists r \, (r < y \wedge x = y \cdot q + r)$，且数对 $q, r$是唯一的。特别地，$\mathsf{PA}$证明了每个 $x$要么是偶数，要么是奇数，但不会同时是两者：
$$ \mathsf{PA} \vdash \exists q \, (x = q + q \vee x = S(q + q)) . $$
:::

::: proof
固定$y \neq 0$，并对$x$进行归纳。当$x = 0$时，取$q = 0$和$r = 0$：由@prop:pa-order的第4部分得$0 < y$，且$y \cdot 0 + 0 = 0$。假设$x = y \cdot q + r$与$r < y$成立。由 Q5 得$S(x) = y \cdot q + S(r)$。由$r < y$得$S(r) \leq y$；否则由@prop:pa-order的第2部分得$y < S(r)$，进而由第3部分得$y \leq r$，与$r < y$矛盾，而由第1部分已排除此情形。若$S(r) < y$，则数对$q, S(r)$满足要求。若$S(r) = y$，由 Q7 和 Q4 得$S(x) = y \cdot q + y = y \cdot S(q) + 0$，且数对$S(q), 0$满足要求。

为证明唯一性，设$y \cdot q + r = y \cdot q' + r'$且$r, r' < y$，并假设$q < q'$，于是对某个$k$有$q' = q + S(k)$。则$y \cdot q' + r' = y \cdot q + y \cdot S(k) + r'$，且$y \cdot S(k) \geq y > r$。由@prop:pa-order的第5部分得$y \cdot q' + r' > y \cdot q + r$，矛盾。因此$q = q'$，再由@prop:pa-add-commutative的第3部分得$r = r'$。最后一个结论是情形$y = \bar{2}$，因为$\bar{2} \cdot q = q + q$。
:::

## 限定量词

某些公式可通过有限搜索验证。若$x$不出现在项$t$中，则写作
$$ \forall x < t \; \varphi \quad \text{for} \quad \forall x \, (x < t \to \varphi), \qquad \exists x < t \; \varphi \quad \text{for} \quad \exists x \, (x < t \wedge \varphi) . $$
这些都是*受限量词*。

::: definition def:pa-delta-zero (有界公式)
**有界公式**，又称$\Delta_0$公式，$\mathcal{L}_A$中的有界公式构成这样最小的公式集合：它包含所有原子公式，并在连接词以及有界量词$\forall x < t$和$\exists x < t$下封闭。
:::

::: lean def:pa-delta-zero
:::

公式$\exists z < S(y) \; (x \cdot z = y)$说明$x$整除$y$。公式
$$ \bar{1} < x \wedge \forall y < x \; \forall z < x \; \neg (y \cdot z = x) $$
表示$x$是质数。公式$\exists y \, (y + y = x)$不是有界的，但它在$\mathfrak{N}$中等价于有界公式$\exists y < S(x) \; (y + y = x)$。

::: proposition prop:pa-delta-zero-absolute (有界公式由 Q 决定)
设$\varphi(x_1, \dots, x_k)$为一个有界公式且$n_1, \dots, n_k \in \mathbb{N}$。若$\mathfrak{N} \models \varphi[n_1, \dots, n_k]$，则$\mathsf{Q} \vdash \varphi(\bar{n}_1, \dots, \bar{n}_k)$。否则$\mathsf{Q} \vdash \neg \varphi(\bar{n}_1, \dots, \bar{n}_k)$。
:::

::: proof
设$\mathfrak{M} \models \mathsf{Q}$。我们对$\varphi$归纳，证明$\mathfrak{M} \models \varphi(\bar{n}_1, \dots, \bar{n}_k)$当且仅当$\mathfrak{N} \models \varphi[n_1, \dots, n_k]$。再由完备性得结论。设$t$是变量取自$x_1, \dots, x_k$的项，并设$m$是它在$\mathfrak{N}$中当变量取$n_1, \dots, n_k$时的值。由@prop:pa-numerals的第1部分以及对$t$的归纳，得$\mathsf{Q} \vdash t(\bar{n}_1, \dots, \bar{n}_k) = \bar{m}$。因此原子公式$t = u$或$t < u$比较的是$\mathfrak{M}$中的两个数，而@prop:pa-numerals的第2和第4部分表明$\mathfrak{M}$与$\mathfrak{N}$给出相同结果。连接词的情形是直接的。

设$\varphi$为$\forall x < t \; \psi$，且设$m$为上述的$t$的值。根据@prop:pa-numerals的第3部分，$\mathfrak{M}$中位于$\bar{m}$之下的元素恰好是$\bar{0}, \dots, \overline{m - 1}$的取值。因此，$\mathfrak{M} \models \varphi(\bar{n}_1, \dots, \bar{n}_k)$当且仅当对每个$j < m$都有$\mathfrak{M} \models \psi(\bar{j}, \bar{n}_1, \dots, \bar{n}_k)$。由归纳假设，这等价于对每个$j < m$有$\mathfrak{N} \models \psi[j, n_1, \dots, n_k]$，即等价于$\mathfrak{N} \models \varphi[n_1, \dots, n_k]$。情形$\exists x < t \; \psi$的情况则改为“存在$j < m$”。
:::

一个带有$\varphi$有界的公式$\exists x \, \varphi$称为$\Sigma_1$公式。若一个$\Sigma_1$句$\exists x \, \varphi(x)$在$\mathfrak{N}$中为真，则$\mathfrak{N} \models \varphi[n]$存在某个$n$。因此$\mathsf{Q} \vdash \varphi(\bar{n})$由@prop:pa-delta-zero-absolute得出，且$\mathsf{Q} \vdash \exists x \, \varphi(x)$。每一个真实的$\Sigma_1$句都是$\mathsf{Q}$的定理。第11章利用了这一事实。

该证明给出一个算法。每个有界量词只涉及有限多个数，因此只需逐个试这些数，就能确定其真值。

::: algorithm alg:pa-delta-zero (一个有界公式的真实性)
输入：一个有界公式$\varphi$，以及其自由变量的取值。输出：在这些取值下，$\mathfrak{N} \models \varphi$是否成立。

1. 若$\varphi$是原子公式，计算其中两个项在$\mathbb{N}$中的值并进行比较
2. 若$\varphi$是$\neg \varphi_1$或$(\varphi_1 \circ \varphi_2)$，分别判定各部分再组合结果
3. 如果$\varphi$是$\forall x < t \; \psi$或$\exists x < t \; \psi$，计算$t$的值$m$，并依次根据$x = 0, 1, \dots, m - 1$判断$\psi$；遇到第一个决定答案的$x$即停止。
:::

兰兰在例子/F2/arith中定义的函数`Sat`实现了该算法。其第3步内容为：

```go file=examples/F2/arith/delta0.go region=bounded
t, body, ok := bound(f)
if !ok {
    return false, fmt.Errorf("arith: the quantifier %s%s is not bounded", map[fol.Kind]string{fol.All: "∀", fol.Ex: "∃"}[f.Kind], f.Var)
}
n := Value(t, s) // the bound, computed before x changes
old, had := s[f.Var]
defer func() {
    if had {
        s[f.Var] = old
    } else {
        delete(s, f.Var)
    }
}()
for a := uint64(0); a < n; a++ {
    s[f.Var] = a
    v, err := Sat(body, s)
    if err != nil {
        return false, err
    }
    if v == (f.Kind == fol.Ex) { // a witness for ∃, or a counterexample for ∀
        return v, nil
    }
}
return f.Kind == fol.All, nil
```

测验将`Sat`与直接计算结果进行对比，检验“偶数”、“质数”和“完全平方数”的公式，以及一个包含四个嵌套有界量词的公式。含有无界量词的公式被拒绝，因为一般情况下无法通过有限搜索来判定其真值。

::: check chk:pa-proves
1. 哪一个归纳公理证明了$0 + x = x$在@prop:pa-add-commutative的第一部分？请写出它的公式及其参数。
2. 写一个有界公式，表示“$x$是$2$的幂”，即$x$除$1$以外的每个因数都是偶数，并且$x \neq 0$。
3. $\forall x \, \exists y < S(x) \; (x = y + y \vee x = S(y + y))$是有界公式吗？它在$\mathfrak{N}$中为真吗？$\mathsf{PA}$能证明它吗？
:::
