---
title: Young 子群与置换模
---

群$S_n$对$\{1, \dots, n\}$按给定大小分成块的每一种方式都有一个置换表示。这些表示容易写出，它们的特征也容易计算。本节构建它们。

## Young 子群

设$\lambda = (\lambda_1, \dots, \lambda_k)$是$n$的一个分拆。把$\{1, \dots, n\}$切成连续整数的块
$$ R_1 = \{1, \dots, \lambda_1\}, \quad R_2 = \{\lambda_1 + 1, \dots, \lambda_1 + \lambda_2\}, \quad \dots, \quad R_k . $$

::: definition def:symr-young-subgroup (Young 子群)
**Young 子群** $S_\lambda$是$\sigma \in S_n$中满足$\sigma(R_i) = R_i$对$i = 1, \dots, k$成立的置换组成的子群。
:::

::: lean def:symr-young-subgroup
:::

$S_\lambda$中的置换由每个块的一个置换给出。因此$S_\lambda \cong S_{\lambda_1} \times \dots \times S_{\lambda_k}$，且$|S_\lambda| = \lambda_1! \cdots \lambda_k!$。例如，$S_{(n)} = S_n$，$S_{(1^n)} = 1$，$S_{(2, 2)} = \{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$。若$B_1, \dots, B_k$是把$\{1, \dots, n\}$切成块、且满足$|B_i| = \lambda_i$的任意一组块，取$s \in S_n$使$s(R_i) = B_i$。则所有$B_i$的稳定子是$sS_\lambda s^{-1}$。所以，块的顺序和其中元素的选取只会使$S_\lambda$相差一个共轭。

## 表形

$\lambda$的图的填法是把数字$1, \dots, n$放入各个方格，每格一个数。群$S_n$作用在填法上：$\sigma t$把填法$t$中的每个元素$a$换成$\sigma(a)$。

::: definition def:symr-tabloid (表形)
$\lambda$的两个填法称为行等价，如果其中一个填法的每一行与另一个填法的同一行含有相同的数字集合。形状为$\lambda$的**表形**是行等价填法构成的一个类。记$\{t\}$为填法$t$所在的表形。
:::

::: lean def:symr-tabloid
:::

所以表形是互不相交的集合组成的一个有序列表$(T_1, \dots, T_k)$，满足$|T_i| = \lambda_i$，并且并起来覆盖$\{1, \dots, n\}$：即一个填法的各行，行内不计顺序。我们画图时只在各行之间画横线。规则$\sigma\{t\} = \{\sigma t\}$是良定义的，因为$\sigma$把相等的行映到相等的行。形状为$\lambda$的表形个数是多项式系数
$$ \frac{n!}{\lambda_1!\, \lambda_2! \cdots \lambda_k!} , $$
因为$n!$个填法分成若干类，每类有$\lambda_1! \cdots \lambda_k!$个填法。@fig:symr-tabloids展示了形状为$(2, 2)$的$6$个表形。

::: figure fig:symr-tabloids {fig=a8-symr-tabloids width=0.95}
形状为$(2, 2)$的六个表形。每个表形由选取上一行的两个数确定，其余两个数构成下一行。上方为$\{1, 2\}$、下方为$\{3, 4\}$的表形被$S_{(2, 2)}$固定，它在$S_4$下的轨道就是全部六个表形。
:::

## 置换模

::: definition def:symr-permutation-module (Young 置换模)
**Young 置换模** $M^\lambda$是$S_n$在形状为$\lambda$的表形上的置换表示，定义在$\mathbb{C}$上（@def:rgal-permutation）。它的特征记作$\xi^\lambda$。
:::

::: lean def:symr-permutation-module
:::

对表形的作用是传递的，因为$S_n$在填法上是传递的。行依次为$R_1, \dots, R_k$的表形$\{t_0\}$的稳定子是$S_\lambda$。由@prop:indr-induced-perm，
$$ M^\lambda \cong \operatorname{Ind}_{S_\lambda}^{S_n} 1, \qquad \xi^\lambda = \operatorname{Ind}_{S_\lambda}^{S_n} 1, \qquad \dim M^\lambda = \frac{n!}{\lambda_1! \cdots \lambda_k!} . $$
由@def:indr-permutation-character，$\xi^\lambda(\sigma)$是$\sigma$固定的表形个数。表形$(T_1, \dots, T_k)$被固定，当且仅当对一切$i$都有$\sigma(T_i) = T_i$，即每个$T_i$都是$\sigma$的循环的并。所以$\xi^\lambda(\sigma)$是把$\sigma$的循环分配到$k$行的方法数，使得第$i$行中循环的总长度为$\lambda_i$。

有三种熟悉的情形。形状为$(n)$的表形只有一行，所以$M^{(n)}$是平凡表示。形状为$(n - 1, 1)$的表形由第二行的元素确定，所以$M^{(n - 1, 1)}$是置换表示$\mathbb{C}^n$，而$\xi^{(n - 1, 1)}$是不动点个数。形状为$(1^n)$的表形就是一个填法，所以$M^{(1^n)}$是正则表示。

取$\lambda = (2, 2)$，以及$S_4$中$1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$、$(1\ 2\ 3\ 4)$所在的共轭类。$(1\ 2)$的循环为$\{1, 2\}$、$\{3\}$和$\{4\}$。它们以每行长度$2$排成两行，共有$2$种方式，$\{1, 2\}$可在上行或下行。元素$(1\ 2)(3\ 4)$也给出$2$，循环类型$(3, 1)$和$(4)$给出$0$。所以
$$ \xi^{(2, 2)} = 6, 2, 2, 0, 0 . $$
根据@sec:ctab-opening中的表，$\langle \xi^{(2, 2)}, 1 \rangle = (6 + 12 + 6)/24 = 1$、$\langle \xi^{(2, 2)}, \chi_3 \rangle = (18 + 12 - 6)/24 = 1$、$\langle \xi^{(2, 2)}, \chi_2 \rangle = (12 + 12)/24 = 1$，另外两个内积为$0$。所以$\xi^{(2, 2)} = 1 + \chi_3 + \chi_2$，各次数之和为$6$。

::: algorithm alg:symr-young-character (Young 置换模的特征)
输入：$n$的两个分拆$\mu$和$\rho$。输出：在循环类型为$\rho$的置换处$\xi^\mu$的取值。

1. 把第$r$行的容量设为$\mu_r$。
2. 将长度为$\rho_1, \rho_2, \dots$的循环逐个放入有足够容量的行，考虑所有放置方式，并相应减少该行的容量。
3. 统计使每个循环都能放入某一行的方式数。
:::

```go file=examples/A8/symmetric/symmetric.go region=young-character
room := append([]int(nil), mu...)
var count func(i int) int64
count = func(i int) int64 {
    if i == len(rho) {
        return 1
    }
    var s int64
    for r := range room {
        if room[r] >= rho[i] {
            room[r] -= rho[i]
            s += count(i + 1)
            room[r] += rho[i]
        }
    }
    return s
}
return count(0)
```

总容量为$n$，即各循环长度之和，所以最后每行都被填满。包的测试对所有满足$n \le 6$的$\mu$和$\rho$，将该计数与置换固定的表形数进行比较。

::: check chk:symr-young-modules
1. 计算 $\dim M^{(3, 2)}$ 和 $\xi^{(3, 2)}$ 在 $(1\ 2)$ 处的值。
2. 证明当$n \ge 2$成立时，不可约特征$\chi$满足$\xi^{(n - 1, 1)} = 1 + \chi$。
3. 当$\sigma$有一个长度大于$\lambda_1$的循环时，为什么$\xi^\lambda(\sigma) = 0$？
:::
