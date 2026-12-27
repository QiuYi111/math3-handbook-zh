---
title: 狄利克雷级数
---

N5的ζ函数$\zeta(s) = \sum m^{-s}$在$s = 1$处有一个极点，留数为$1$。其前$m$项系数之和为$m$。我们证明这并非偶然：当系数之和约为$cm$时，该级数在$1$处有一个极点，留数为$c$。

## 半平面

::: definition def:dzet-dirichlet-series (狄利克雷级数)
**狄利克雷级数**是形如以下的级数：
$$ f(s) = \sum_{m=1}^{\infty} \frac{a_m}{m^s}, \qquad m^s = e^{s\log m} , $$
其中复系数为$a_m$，复变量为$s$。
:::

::: lean def:dzet-dirichlet-series
:::

我们用 $\operatorname{Re} s$ 表示 $s$ 的实部。$m^{-s}$ 的绝对值是 $m^{-\operatorname{Re} s}$。幂级数在某个圆盘内收敛。对于狄利克雷级数，圆盘变为半平面，若在某一点收敛，则在整个右侧半平面内收敛。

::: proposition prop:dzet-half-plane (半平面内的收敛性) {lean="none: convergence from bounds on the signed partial sums is not in Mathlib, whose test for L-series bounds the sums of the absolute values"}
设 $A(m) = a_1 + \dots + a_m$。

1. 假设存在实数$C$和$b \geq 0$，使得对所有$m \geq 1$都有$\lvert A(m) \rvert \leq Cm^b$。那么级数$\sum a_mm^{-s}$对所有满足$\operatorname{Re} s > b$的$s$收敛。该收敛在这个半平面的紧子集上一致，且其和在此处全纯。
2. 假设级数在某一点$s_0$收敛。那么它对所有满足$\operatorname{Re} s > \operatorname{Re} s_0$的$s$收敛，并在该半平面的紧子集上一致收敛。
:::

@exr:dzet-half-plane要求证明。证明用到分部求和和魏尔斯特拉斯定理（N5，@thm:cif-weierstrass）。

半平面可以是空集，例如$\sum m!\,m^{-s}$；也可以是整个平面，例如$\sum m^{-s}/m!$。收敛不必是绝对收敛。对于$a_m = (-1)^{m-1}$，和$A(m)$为$1$和$0$，因此$\sum (-1)^{m-1}m^{-s}$在$\operatorname{Re} s > 0$处收敛。它仅在$\operatorname{Re} s > 1$处绝对收敛。若所有$a_m$均为实数且$a_m \geq 0$，则在实点$s_0$处的收敛意味着$\operatorname{Re} s \geq s_0$的绝对收敛。

两个绝对收敛的级数可以相乘。由于$m^{-s}m'^{-s} = (mm')^{-s}$，我们得到
$$ \sum_{m=1}^{\infty}\frac{a_m}{m^s} \cdot \sum_{m=1}^{\infty}\frac{b_m}{m^s} = \sum_{m=1}^{\infty}\frac{c_m}{m^s}, \qquad c_m = \sum_{d \mid m} a_db_{m/d} . $$ {#eq:dzet-product}
所以@eq:dzet-gauss-coefficients表示$\sum a_mm^{-s}$是$\zeta(s)$与$\sum \chi_{-4}(m)m^{-s}$的乘积，适用于$\operatorname{Re} s > 1$。

## 从计数到极点

::: theorem thm:dzet-tauberian-easy (系数的平均值是留数) {lean="none: Mathlib has the limit only along the real axis, but not the holomorphic continuation"}
设$\sum a_mm^{-s}$为狄利克雷级数，并记$A(m) = a_1 + \dots + a_m$。假设存在复数$c$及实数$C$和$b$，满足$0 \leq b < 1$且
$$ \lvert A(m) - cm \rvert \leq Cm^b \qquad \text{for all } m \geq 1 . $$
那么该级数在$\operatorname{Re} s > 1$上收敛到全纯函数$f$，并且
$$ f(s) - \frac{c}{s - 1} $$
可延拓为半平面$\operatorname{Re} s > b$上的全纯函数。因此，当$c \neq 0$时，函数$f$在$s = 1$处有一个一阶极点，留数为$c$；当$c = 0$时，它在$s = 1$处全纯。
:::

::: proof
对$m \geq 1$有$\lvert A(m) \rvert \leq (\lvert c \rvert + C)m$，因为$m^b \leq m$。所以由@prop:dzet-half-plane的第一部分，级数在$\operatorname{Re} s > 1$上收敛。在这半平面内，$\zeta(s)$的级数也收敛，并且
$$ f(s) = c\,\zeta(s) + \sum_{m=1}^{\infty}\frac{a_m - c}{m^s} . $$ {#eq:dzet-split}
最后一个级数的前$m$项系数之和为$A(m) - cm$。根据@prop:dzet-half-plane的第一部分，该级数在$\operatorname{Re} s > b$处收敛，且其和在该点是全纯的。函数$\zeta(s) - \frac{1}{s-1}$可延拓为在$\operatorname{Re} s > 0$（N5，@thm:gz-zeta-continuation）上的全纯函数。由于$b \geq 0$，它在$\operatorname{Re} s > b$上也是全纯的。根据@eq:dzet-split，函数$f(s) - \frac{c}{s-1}$等于这个延拓的$c$倍加上最后一个级数。
:::

该界限必须以指数$b$、在低于$1$的情形下成立。从$A(m)/m \to c$得不到比$\operatorname{Re} s > 1$更大的半平面。反过来，从极点推出和式$A(m)$的结论更难。这类定理称为*Tauberian* 定理。

::: example ex:dzet-three-series (三个留数)
1. 对于$a_m = 1$我们有$c = 1$和$b = 0$。这是黎曼ζ函数。
2. 当$m$是平方时，令$a_m = 1$；否则令$0$。于是$A(m) = \lfloor\sqrt m\rfloor$，所以$c = 0$，且$b = \frac12$。该级数为$\zeta(2s)$，并在$s = \frac12$处有极点。所以定理中的半平面$\operatorname{Re} s > b$可以是最优的。
3. 设$a_m$为范数为$m$的$\mathbb{Z}[i]$的理想个数。由@sec:dzet-opening可知，该定理对$c = \pi/4$和$b = \frac12$成立。函数$f(s) = \zeta(s)\sum\chi_{-4}(m)m^{-s}$在$s = 1$处的留数为$\pi/4$。$\zeta(s)$的留数为$1$。因此，第二个因子在$s = 1$处的值为$\pi/4$，这又是莱布尼茨级数。
:::

第三个例子贯穿全章。几何学计算理想并给出留数。素数对同一函数作因式分解，并给出同一留数的另一种表达式。

::: check chk:dzet-series
1. 对于哪些实数$s$，$\sum \chi_{-4}(m)m^{-s}$收敛？对于哪些实数它绝对收敛？
2. 当$m$为偶数时，令$a_m = 2$；当$m$为奇数时，令$a_m = 0$。在@thm:dzet-tauberian-easy中求$c$和$b$，并用$\zeta(s)$写出$f(s)$。
3. 对所有$m$，令$b_m = 1$。$\sum b_mm^{-s}$与自身的乘积有哪些系数？
:::
