---
title: 根的配对
---

整数公理看起来很薄弱。对于两个根，它仅留下七个角度。

## 七个角

设$\alpha, \beta \in \Phi$，它们之间的夹角为$\theta$。由角度的定义，$(\alpha, \beta)^2 = (\alpha, \alpha)(\beta, \beta)\cos^2\theta$。所以
$$ \langle\alpha, \beta\rangle\langle\beta, \alpha\rangle = \frac{4(\alpha, \beta)^2}{(\alpha, \alpha)(\beta, \beta)} = 4\cos^2\theta . $$ {#eq:rsys-four-cos}

::: proposition prop:rsys-pairs (两根的角度与长度)
设$\alpha$和$\beta$为某个根系的根，满足$\beta \neq \pm\alpha$和$(\alpha, \alpha) \leq (\beta, \beta)$。则$\langle\alpha, \beta\rangle\langle\beta, \alpha\rangle \in \{0, 1, 2, 3\}$，且这个数对对应表中的某一行。

| $\langle\alpha, \beta\rangle$ | $\langle\beta, \alpha\rangle$ | 角度 $\theta$ | $(\beta, \beta)/(\alpha, \alpha)$ |
| --- | --- | --- | --- |
| $0$ | $0$ | $90^\circ$ | 未确定 |
| $1$ | $1$ | $60^\circ$ | $1$ |
| $-1$ | $-1$ | $120^\circ$ | $1$ |
| $1$ | $2$ | $45^\circ$ | $2$ |
| $-1$ | $-2$ | $135^\circ$ | $2$ |
| $1$ | $3$ | $30^\circ$ | $3$ |
| $-1$ | $-3$ | $150^\circ$ | $3$ |
:::

::: proof
由（R4）知，@eq:rsys-four-cos中的两个因子均为整数。由（R2）知根不成比例，因此$\cos^2\theta < 1$。所以乘积是从$0$到$3$的整数。

先假设$(\alpha, \beta) = 0$。这时这两个整数分别是$0$和$\theta = 90^\circ$。这两个整数不能说明长度。

现在假设 $(\alpha, \beta) \neq 0$。那么这两个整数不是 $0$，且都具有 $(\alpha, \beta)$ 的符号。它们的商是
$$ \frac{\langle\beta, \alpha\rangle}{\langle\alpha, \beta\rangle} = \frac{(\beta, \beta)}{(\alpha, \alpha)} \geq 1 . $$ {#eq:rsys-length-ratio}
所以$\langle\alpha, \beta\rangle$是绝对值较小的那个因子。乘积为$p \in \{1, 2, 3\}$。这些数只能分解成$1 \cdot p$这一种正整数因式。因此$\langle\alpha, \beta\rangle = \pm1$和$\langle\beta, \alpha\rangle = \pm p$同号，比值为$p$。由$\cos\theta = \pm\tfrac12\sqrt p$可得：当符号为$+$时，夹角为$60^\circ$、$45^\circ$、$30^\circ$；当符号为$-$时，夹角为$120^\circ$、$135^\circ$、$150^\circ$。
:::

::: lean prop:rsys-pairs
:::

@fig:rsys-angles画出了七行。对于正交根，各种长度比要分别说明。在$A_1 \times A_1$中，长度比可以是任意正数。在$B_2$中，两个正交根的长度相等。现在看$\mathfrak{so}_7$的根系，其中根$\pm\varepsilon_i$和$\pm\varepsilon_i \pm \varepsilon_j$位于$\mathbb{R}^3$中（第7.9节中称为$B_3$）。在那里，根$\varepsilon_1$和$\varepsilon_2 + \varepsilon_3$互相正交，长度之比为$\sqrt2$。

::: figure fig:rsys-angles {fig=a9-rsys-angles width=1}
两个根的七种位置，其中$\alpha$的长度不超过$\beta$。每一对下方给出夹角，以及$\beta$与$\alpha$的长度之比。对于直角，这个比值不确定。
:::

## 和与差

::: corollary cor:rsys-difference (根的差与和)
设 $\alpha, \beta \in \Phi$ 与 $\beta \neq \pm\alpha$。

1. 如果 $(\alpha, \beta) > 0$，那么 $\alpha - \beta \in \Phi$。
2. 如果 $(\alpha, \beta) < 0$，那么 $\alpha + \beta \in \Phi$。
:::

::: proof
1. 正整数$\langle\alpha, \beta\rangle$与$\langle\beta, \alpha\rangle$的乘积不大于$3$，所以其中一个是$1$。如果$\langle\alpha, \beta\rangle = 1$，那么由（R3）知$s_\beta(\alpha) = \alpha - \beta$是根。如果$\langle\beta, \alpha\rangle = 1$，那么$s_\alpha(\beta) = \beta - \alpha$是根，它的相反数也是根。

2. 将第1部分应用于$\alpha$和$-\beta$。
:::

::: lean cor:rsys-difference
:::

第1部分的逆命题不成立。在$B_2$中，根$\varepsilon_1$和$\varepsilon_2$是正交的，且$\varepsilon_1 - \varepsilon_2$和$\varepsilon_1 + \varepsilon_2$都是根。

在第六章中，$\mathfrak{sl}_2$的表示表明根弦没有空隙。现在我们从公理出发得到这一点。

::: proposition prop:rsys-strings (根系中的根链)
设$\alpha, \beta \in \Phi$，且$\beta \neq \pm\alpha$。满足$\beta + i\alpha \in \Phi$的整数$i$，恰好是满足$-r \leq i \leq q$的整数，其中整数$r, q \geq 0$满足$r - q = \langle\beta, \alpha\rangle$。这条根链有$r + q + 1 \leq 4$个根。
:::

::: proof
没有向量$\beta + i\alpha$是$\alpha$的倍数。设$q$、 $-r$是满足$\beta + i\alpha \in \Phi$的$i$中的最大者和最小者。它们存在，因为$\Phi$是有限集；又因为$\beta$是根，所以$-r \leq 0 \leq q$。假设二者之间缺少某个数。那么存在整数$a < b$，满足$\beta + a\alpha$，使$\beta + b\alpha$在$\Phi$中，而$\beta + (a + 1)\alpha$和$\beta + (b - 1)\alpha$不在$\Phi$中。由@cor:rsys-difference知，$(\beta + a\alpha, \alpha) \geq 0$，且$(\beta + b\alpha, \alpha) \leq 0$。但$(\beta + b\alpha, \alpha) - (\beta + a\alpha, \alpha) = (b - a)(\alpha, \alpha) > 0$，矛盾。

反射$s_\alpha$把$\beta + i\alpha$变为$\beta - (\langle\beta, \alpha\rangle + i)\alpha$。它把这条根链映到自身，并颠倒顺序，所以把端点$i = q$映到端点$i = -r$。由此得到$\langle\beta, \alpha\rangle + q = r$。再看根的个数：设$\gamma = \beta - r\alpha$是根链的第一个根。$\gamma$的根链是同一个集合，起点为$\gamma$，所以$\langle\gamma, \alpha\rangle = 0 - (r + q)$。由@prop:rsys-pairs知，这个整数至少是$-3$。
:::

::: lean prop:rsys-strings
:::

值$3$出现在$G_2$中，而@fig:rtsp-g2-strings展示了一串四个根。

::: example ex:rsys-strings-only (从整数中读取根)
设$\alpha$和$\beta$为根，满足$\langle\alpha, \beta\rangle = -1$和$\langle\beta, \alpha\rangle = -2$。从表中可得$\theta = 135^\circ$，而$\beta$的长度是$\sqrt2$。在$\beta$沿$\alpha$方向的根链中，$r - q = -2$，$r + q \leq 3$。所以$(r, q)$等于$(0, 2)$，因为若$r = 1$，就需要$q = 3$。因此$\beta + \alpha$和$\beta + 2\alpha$是根，而$\beta - \alpha$不是。
:::

::: check chk:rsys-pairs
1. 两个根满足$\langle\alpha, \beta\rangle = 1$和$\langle\beta, \alpha\rangle = 3$。求$\pm\alpha$和$\pm\beta$以外的四个根。
2. 一个根系能否包含两个长度比为$\sqrt5$且夹角不同于$90^\circ$的根？
3. 设$\alpha$和$\beta$为根，对应$\alpha + \beta \in \Phi$和$\alpha - \beta \notin \Phi$。$(\alpha, \beta)$的符号是什么？
:::
