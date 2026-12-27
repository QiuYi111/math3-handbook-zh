---
title: 杯积
---

杯积将两个余链相乘。帽积让一个余链作用于一个链，并降低其维数。与基本类的帽积是对偶定理中的映射。

## 定义

如同第10.2节所述，对于一个奇异单纯形$\sigma \colon \Delta^n \to X$，我们将其前$p$面记为$\sigma | [v_0, \ldots, v_p]$，其后$(n - p)$面记为$\sigma | [v_p, \ldots, v_n]$。

::: definition def:pdual-cap (交积) {lean="none: the definition uses singular cochains, which Mathlib does not have"}
设 $\varphi \in C^p(X; R)$，设 $\sigma$ 是一个奇异 $n$-单纯形，且满足 $n \ge p$。$\varphi$ 与 $\sigma$ 的**帽积**是链
$$ \varphi \frown \sigma = \varphi(\sigma | [v_0, \ldots, v_p]) \, \sigma | [v_p, \ldots, v_n] \in C_{n-p}(X; R) . $$ {#eq:pdual-cap}
它线性地扩展为一个映射 $C^p(X; R) \times C_n(X; R) \to C_{n-p}(X; R)$。
:::

余链读取前面的面，后面的面则是剩余部分（@fig:pdual-cap）。对于$p = 0$，余链是点上的函数，且$\varphi \frown \sigma = \varphi(\sigma(v_0)) \, \sigma$。对于$p = n$，结果是最后一个顶点的倍数，而增广映射$\varepsilon \colon C_0(X; R) \to R$（即系数之和）给出
$$ \varepsilon(\varphi \frown \sigma) = \varphi(\sigma) . $$ {#eq:pdual-cap-top}

::: figure fig:pdual-cap {fig=g5-pdual-cap width=0.8}
一个$1$-余链$\varphi$与一个$2$-单纯形$\sigma$的帽积。余链往往读取前面的边，即$[v_0, v_1]$。结果是后面的边$[v_1, v_2]$，系数为$\varphi(\sigma | [v_0, v_1])$。
:::

## 边界公式

::: proposition prop:pdual-cap-boundary (帽积的边界) {lean="none: the statement uses the cap product, which this library has not defined yet"}
对于$\varphi \in C^p(X; R)$和$\sigma \in C_n(X; R)$，
$$ \partial (\varphi \frown \sigma) = (-1)^p \left( \varphi \frown \partial \sigma - \delta \varphi \frown \sigma \right) . $$ {#eq:pdual-cap-boundary}
:::

::: proof
只需取一个单纯形 $\sigma$。记 $[i, \ldots, j]$为 $\sigma | [v_i, \ldots, v_j]$，顶点被省略的用帽子表示。单纯形 $\sigma$去掉 $v_i$后的面具有前 $p$-面 $[0, \ldots, \hat{i}, \ldots, p+1]$，当且仅当 $i \le p$；具有 $[0, \ldots, p]$，当且仅当 $i > p$。所以
$$ \varphi \frown \partial \sigma = \sum_{i=0}^{p} (-1)^i \varphi([0, \ldots, \hat{i}, \ldots, p+1]) \, [p+1, \ldots, n] + \sum_{i=p+1}^{n} (-1)^i \varphi([0, \ldots, p]) \, [p, \ldots, \hat{i}, \ldots, n] . $$
另外，$\delta \varphi \frown \sigma = \sum_{i=0}^{p+1} (-1)^i \varphi([0, \ldots, \hat{i}, \ldots, p+1]) \, [p+1, \ldots, n]$。作差后，满足$i \le p$的项都相互抵消。在$- \delta \varphi \frown \sigma$中，项$(-1)^p \varphi([0, \ldots, p]) \, [p+1, \ldots, n]$是$i = p + 1$，它正是第二个和式中缺失的项$i = p$。所以
$$ \varphi \frown \partial \sigma - \delta \varphi \frown \sigma = \sum_{i=p}^{n} (-1)^i \varphi([0, \ldots, p]) \, [p, \ldots, \hat{i}, \ldots, n] = (-1)^p \, \partial(\varphi \frown \sigma) . $$
:::

设$\varphi$是一个余闭链。若$\sigma$是循环，则由@eq:pdual-cap-boundary可知$\varphi \frown \sigma$也是循环。若$\sigma = \partial \tau$，则$\varphi \frown \sigma = (-1)^p \partial(\varphi \frown \tau)$是边缘。若$\sigma$是循环，且$\psi$是一个$(p-1)$-余链，则$\delta \psi \frown \sigma = (-1)^p \partial(\psi \frown \sigma)$是边缘。因此，链类的帽积是良定义的：
$$ H^p(X; R) \times H_n(X; R) \to H_{n-p}(X; R) , \qquad [\varphi] \frown [\sigma] = [\varphi \frown \sigma] . $$
它在$R$上是双线性的。

有两种相对形式。若 $\sigma$ 位于 $A \subseteq X$ 中，则 $\varphi \frown \sigma$ 也是如此。于是上积映射传递到 $C_\bullet(X, A)$，并给出 $H^p(X; R) \times H_n(X, A; R) \to H_{n-p}(X, A; R)$。若 $\varphi$ 在 $A$ 的链上为零，则对 $A$ 中的 $\sigma$ 有 $\varphi \frown \sigma = 0$，因为 $\sigma$ 的前面位于 $A$ 中。这给出
$$ H^p(X, A; R) \times H_n(X, A; R) \to H_{n-p}(X; R) . $$ {#eq:pdual-cap-relative}
第二种形式是对偶性所使用的形式，其中$A = M \setminus K$表示紧集$K$。

## 自然性与杯积

::: proposition prop:pdual-cap-cup (自然性与杯积) {lean="none: the statement uses the cap product, which this library has not defined yet"}
设$f \colon X \to Y$是一个映射，$\varphi \in C^p(Y; R)$，$\psi \in C^q(X; R)$，$\sigma \in C_n(X; R)$。

1. *自然性。*$f_\sharp(f^\sharp \varphi \frown \sigma) = \varphi \frown f_\sharp \sigma$。因此对同调类有$f_*(f^* a \frown x) = a \frown f_* x$，而两种相对形式下的对之间的映射也都满足同样的结论。
2. *求值。*对于$\varphi \in C^p(X; R)$和$\psi \in C^{n-p}(X; R)$，$\psi(\varphi \frown \sigma) = (\varphi \smile \psi)(\sigma)$。对于链类，$\langle b, a \frown x \rangle = \langle a \smile b, x \rangle$，其中$\langle b, y \rangle$是$b$在$y$上的值。
3. *乘积。*对于$\varphi \in C^p(X; R)$和$\psi \in C^q(X; R)$，$(\varphi \smile \psi) \frown \sigma = \psi \frown (\varphi \frown \sigma)$，以及$1 \frown \sigma = \sigma$。
:::

::: proof
1. 对于单纯形$\sigma$，$(f \circ \sigma) | [v_0, \ldots, v_p] = f \circ (\sigma | [v_0, \ldots, v_p])$，背面同样如此。因此两边都是$\varphi(f \circ \sigma | [v_0, \ldots, v_p]) \, f \circ \sigma | [v_p, \ldots, v_n]$。
2. 两边都等于$\varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_n])$，由@eq:pdual-cap和@eq:cup-cup得。
3. 两边都是$\varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_{p+q}]) \, \sigma | [v_{p+q}, \ldots, v_n]$。对于单位，余链$1$在顶点$v_0$处的值为$1$。
:::

第3部分使$H_\bullet(X; R)$成为环$H^\bullet(X; R)$上的右模，运算为$x \cdot a = a \frown x$，因为此时$(x \cdot a) \cdot b = x \cdot (a \smile b)$。第2部分将在第11.6节把对偶性化为关于杯积的陈述。

本书把余链放在左边，让它读取前面的面，见[@hatcher2002，第3.3节]。有些书则让余链读取后面的面。此时第2部分写成$\langle \alpha \smile \beta, \mu \rangle = \langle \alpha, \beta \frown \mu \rangle$，内容相同。

## 环面

取环面$T$的 Delta 复形，其中@prop:cup-torus，并取$[T] = [\sigma - \tau]$。其前边和后边分别为$\sigma$的$a$与$b$，以及$\tau$的$b$与$a$。对于$\alpha$的上闭链$a^* + c^*$，
$$ (a^* + c^*) \frown \sigma = 1 \cdot b , \qquad (a^* + c^*) \frown \tau = 0 \cdot a , $$
所以$\alpha \frown [T] = [b]$。同样地，$\beta \frown [T] = - [a]$，其中$\beta = [b^* + c^*]$。$a^* + c^*$计算与@fig:cup-torus-delta中的竖直曲线$A'$的交叉数；把它与$[T]$作帽积，就得到该曲线的类，因为$A'$与$b$平行。对于$H^2(T)$的生成元$\gamma = [\sigma^*]$，$\sigma^* \frown (\sigma - \tau)$是顶点$v$，因此$\gamma \frown [T]$是一个点的类。对所有次数，$a \mapsto a \frown [T]$都是同构$H^k(T) \to H_{2-k}(T)$。

::: check chk:pdual-cap
1. 计算 $\varphi \frown \sigma$，对于一个 $2$-余链 $\varphi$ 和 $3$-单纯形 $\sigma = [v_0, v_1, v_2, v_3]$。
2. 设 $\varphi$ 是一个 $0$-余链，$\sigma = [v_0, v_1]$ 是一个 $1$-单纯形。计算 @eq:pdual-cap-boundary 两边的值，并验证它们相等。
3. 在环面上，用@prop:pdual-cap-cup的第3部分和@eq:cup-torus两种方法求$(\alpha \smile \beta) \frown [T]$。
:::
