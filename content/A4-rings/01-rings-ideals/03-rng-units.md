---
title: 可逆元与零因子
---

在$\mathbb{Q}$中，我们可以除以每一个非零数。在$\mathbb{Z}$中，我们只能除以$1$和$-1$，而在$\mathbb{Z}/12$中，非零元素分为两类，正如开头的图形所示。本节命名了环中可能存在的元素类型。

## 可逆元

::: definition def:rng-unit (可逆元)
设$R$是一个环。$R$中的元素$a$称为**单位**，如果存在$R$中的元素$b$，使得$ab = ba = 1$成立。$R$的所有单位组成的集合记作$R^{\times}$。
:::

::: lean def:rng-unit
:::

若$b$和$b'$是这样的两个元素，则$b = b(ab') = (ba)b' = b'$。所以元素$b$是唯一的。我们称它为$a$的逆元，记作$a^{-1}$。

::: proposition prop:rng-units-group (可逆元构成一个群)
对每个环$R$，可逆元组成的集合$R^{\times}$在$R$的乘法下构成一个群。
:::

::: proof
恒等式$1$是一个单位，因为$1 \cdot 1 = 1$。如果$a$和$b$是单位，则$(ab)(b^{-1}a^{-1}) = a(bb^{-1})a^{-1} = aa^{-1} = 1$，同样地，$(b^{-1}a^{-1})(ab) = 1$也是如此。所以$ab$是一个单位。乘法在$R$中是结合的，因此在$R^{\times}$中也是结合的。最后，单位$a^{-1}$的逆元也是一个单位，其逆元为$a$。
:::

::: lean prop:rng-units-group
:::

我们称$R^{\times}$为$R$的单位群。当$R$是交换环时，这个群是阿贝尔群。

::: example ex:rng-unit-groups (单位群)
1. $\mathbb{Z}^{\times} = \{1, -1\}$，因为$ab = 1$中若要有整数$a$和$b$，就需要$|a| = |b| = 1$。
2. 对于一个域$F$，$F^{\times} = F \setminus \{0\}$。因此$\mathbb{Q}^{\times}$、$\mathbb{R}^{\times}$和$\mathbb{C}^{\times}$是A3的群。
3. 对于$n \geq 2$，$(\mathbb{Z}/n)^{\times}$是A3（@def:grp-units-mod-n）的群$U(n)$：与$n$互素的数的类。其阶为$\varphi(n)$，依据@prop:grp-units-group。
4. 对于域$F$，$M_n(F)^{\times}$就是一般线性群$\mathrm{GL}_n(F)$。若$AB = I$，则由@thm:det-product得$\det A \det B = 1$，所以$\det A \neq 0$。反过来，若矩阵满足$\det A \neq 0$，则根据 A1，它有逆矩阵。
5. 在$\mathbb{Z}[i]$中，可逆元是$1, -1, i, -i$，即图@fig:rng-gaussian-lattice中四个加了圆圈的点。@exr:rng-gaussian-units证明没有别的可逆元。
:::

## 零因子

::: definition def:rng-zero-divisor (零因子)
设$R$为一个环。元素$a$属于$R$是**零因子**，当且仅当$a \neq 0$，且存在一个元素$b \neq 0$，使得$ab = 0$或$ba = 0$。
:::

::: lean def:rng-zero-divisor
:::

由@sec:rng-examples中的乘积可以得到许多零因子。在$\mathbb{Z}/6$中，$2 \cdot 3 = 0$，所以$2$和$3$是零因子。在$M_2(\mathbb{R})$中，$E_{12}E_{12} = 0$。在$C[0, 1]$中，两个支集（函数不为零的范围）不相交的函数$f$和$g$是零因子。在$\mathbb{Z} \times \mathbb{Z}$中，$(1, 0)(0, 1) = (0, 0)$。环$\mathbb{Z}$、$\mathbb{Z}[i]$以及每个域都没有零因子。

可逆元绝不是零因子。事实上，设$a$是可逆元，且$ab = 0$。那么$b = a^{-1}ab = a^{-1}0 = 0$；$ba = 0$的情形也一样。所以可逆元和零因子是两组互不相交的非零元素。在$\mathbb{Z}$中它们并未覆盖全部非零元素：$2$既不是可逆元也不是零因子。在$\mathbb{Z}/n$中它们覆盖了全部非零元素。

::: proposition prop:rng-zn-unit-or-zero-divisor (Z/n 的可逆元与零因子)
设$n \geq 2$，$a$是$\mathbb{Z}/n$中的非零元素。若$\gcd(a, n) = 1$，则$a$是可逆元。若$\gcd(a, n) > 1$，则$a$是零因子。所以$\mathbb{Z}/n$中的每个非零元素要么是可逆元，要么是零因子，而且两者不能兼有。
:::

::: proof
若$\gcd(a, n) = 1$，则由贝祖定理（@thm:bezout）存在整数$s$和$t$使$sa + tn = 1$，于是$\mathbb{Z}/n$中$sa = 1$，且$a$是可逆元。若$d = \gcd(a, n) > 1$，令$b = n/d$。则$0 < b < n$，所以$\mathbb{Z}/n$中$b \neq 0$。但$ab = (a/d)n$是$n$的倍数，故$\mathbb{Z}/n$中$ab = 0$，且$a$是零因子。如上所述，可逆元不是零因子。
:::

::: lean prop:rng-zn-unit-or-zero-divisor
:::

所以$\mathbb{Z}/n$中有$\varphi(n)$个可逆元和$n - 1 - \varphi(n)$个零因子。@fig:rng-units-zn对每个$n$（直到$30$）画出这两类元素。质数行没有零因子：对于质数$p$，$\mathbb{Z}/p$中的每个非零元素都是可逆元，$\mathbb{Z}/p$就是 A1 中的域$\mathbb{F}_p$。在$n$行中，第$a$列是零因子，当且仅当$a$与$n$有公共质因数。所以$n$的每个质因数$p$标出了第$p, 2p, 3p, \dots$列。

::: figure fig:rng-units-zn {fig=a4-rng-units-zn width=0.8}
$\mathbb{Z}/n$的元素按$n = 2, 3, \dots, 30$排列，每行一个$n$，其中元素$a$位于第$a$列。单位用浅色，零因子用深色，$0$列用第三种颜色。素数$n = 2, 3, 5, \dots, 29$对应的行不含零因子。
:::

## 将 Z/n 的元素分类

@prop:rng-zn-unit-or-zero-divisor的证明给出的内容不止于答案。配套分卷（@thm:euclid-algorithm）中的扩展欧几里得算法会求出$s$，满足$sa + tn = \gcd(a, n)$；当最大公约数为$1$时，$s$就是$a$的逆元。借助这种方法，程序可以给$\mathbb{Z}/n$的所有元素分类，也包括下一小节中的幂零元和幂等元。

::: algorithm alg:rng-classify (Z/n 的元素按类型)
1. 对每一个 $a = 0, 1, \dots, n - 1$
2. | 用扩展欧几里得算法求出$g = \gcd(a, n)$和$s, t$，使其满足$sa + tn = g$
3. | 若$g = 1$，则标记$a$为一个具有逆元$s \bmod n$的单位
4. | 若对某个$b$（其中$0 < b < n$）有$ab = 0$，且$a \neq 0$，则把$a$标记为零因子
5. | 若 $a^n = 0$，则标记 $a$为幂零元素
6. | 若 $a^2 = a$，则标记 $a$为幂等元素
7. 返回标记结果
:::

程序包`zn`把$\mathbb{Z}/n$中的一个元素写成$0, 1, \dots, n - 1$中的`int`。逆元由扩展欧几里得算法求出：

```go file=examples/A4/zn/zn.go region=inverse
g, s, _ := ExtGCD(r.Norm(a), r.N) // s*a + t*n = g
if g != 1 {
    return 0, false // a is not a unit
}
return r.Norm(s), true // s*a = 1 - t*n = 1 in Z/n
```

元素的循环遵循算法的步骤：

```go file=examples/A4/zn/zn.go region=classify
for a := 0; a < r.N; a++ {
    k := Kind{Elem: a}
    k.Inverse, k.Unit = r.Inverse(a)
    for b := 1; b < r.N && a != 0; b++ {
        if r.Mul(a, b) == 0 {
            k.ZeroDivisor = true // a b = 0 with a, b nonzero
            break
        }
    }
    k.Nilpotent = r.Pow(a, r.N) == 0 // a^m = 0 for some m <= n
    k.Idempotent = r.Mul(a, a) == a
    out[a] = k
}
```

第4步要检验所有$b$，对每个$a$要花$n$次乘法，所以整个循环约需$n^2$次乘法。由@prop:rng-zn-unit-or-zero-divisor可知，检验“$a \neq 0$且$g > 1$”与只求一次最大公约数结果相同。程序保留了较慢的检验，它的测试会检查两种做法在所有$n \leq 100$上结果一致。第5步只需计算幂$a^n$：若$a^m = 0$对某个$m$成立，则由@exr:rng-nilpotents-zn可知，对某个$m \leq n$有$a^m = 0$。用反复平方法计算幂$a^n$，约需$\log_2 n$次乘法。

例如，在$\mathbb{Z}/26$中，算法对$a = 7$求得$s = -11$，因为$-11 \cdot 7 + 3 \cdot 26 = 1$。所以$7^{-1} = -11 = 15$，而且确实$7 \cdot 15 = 105 = 4 \cdot 26 + 1$。

## 幂零元与幂等元

::: definition def:rng-nilpotent (零因子元素)
环$R$中的元素$a$称为**幂零元**，如果存在整数$m \geq 1$使$a^m = 0$。
:::

::: lean def:rng-nilpotent
:::

::: definition def:rng-idempotent (幂等元素)
设环$R$中的元素$e$满足$e^2 = e$，则称该元素为**幂等元**。
:::

::: lean def:rng-idempotent
:::

元素$0$是幂零元，$0$和$1$在任何一个环中都是幂等元。非零的幂零元$a$是零因子：若$m$是使$a^m = 0$成立的最小指数，则$m \geq 2$，且$a \cdot a^{m-1} = 0$满足$a^{m-1} \neq 0$。不同于$0$和$1$的幂等元$e$也是零因子，因为$e(1 - e) = e - e^2 = 0$，而且$1 - e \neq 0$。

在$M_2(\mathbb{R})$中，矩阵$E_{12}$是幂零的，A1 中的每个严格上三角矩阵也是幂零的。A2 研究了幂零算子，其矩阵是$M_n(F)$中的幂零元素。对角矩阵$E_{11}$是幂等的，A1 中的每个投影也是幂等的。在集合的子集环中，每个元素都是幂等元。

::: example ex:rng-nilpotent-zn (Z/n 的幂零元与幂等元)
在$\mathbb{Z}/12$中，幂零元是$0$和$6$。确实，$6^2 = 36 = 0$。反之，若$12$整除$a^m$，则由欧几里得引理（@thm:euclid-lemma），$2$和$3$都整除$a$，所以$6$整除$a$。幂等元是$0, 1, 4, 9$，因为$4^2 = 16 = 4$，$9^2 = 81 = 9$。一般地，$a$在$\mathbb{Z}/n$中是幂零元，当且仅当$n$的每个素因子都整除$a$。@fig:rng-nilpotent展示了$\mathbb{Z}/12$、$\mathbb{Z}/36$和$\mathbb{Z}/72$，其中的幂零元是$6$的倍数。它们的幂零元个数分别是$2$、$6$和$12$，每个环都有$4$个幂等元。
:::

::: figure fig:rng-nilpotent {fig=a4-rng-nilpotent width=1.0}
$\mathbb{Z}/n$中的幂零元与幂等元，每行排十二个元素。左：$\mathbb{Z}/12$。中：$\mathbb{Z}/36$。右：$\mathbb{Z}/72$。幂零元用深色，它们都是$6$的倍数，排成两列。幂等元用圆圈标出：$0, 1, 4, 9$在$\mathbb{Z}/12$中，$0, 1, 9, 28$在$\mathbb{Z}/36$中，$0, 1, 9, 64$在$\mathbb{Z}/72$中。
:::

## 域与除环

域是满足$1 \neq 0$的交换环，其中每个非零元素都是单位。这是用环的语言表述的 A1 中的定义（@def:field）。放宽交换性后，就得到更大的一类。

::: definition def:rng-division-ring (除环)
**除环**是满足$1 \neq 0$的环，其中每个非零元素都是单位。
:::

::: lean def:rng-division-ring
:::

域是交换的除环。除环没有零因子，因为它的非零元素都是单位。四元数$\mathbb{H}$是除环而不是域，这一点由@eq:rng-quaternion-norm可知。有些书把除环称为斜域。

每个有限域$\mathbb{F}_p$都是交换的，每个有限除环也都是交换的。这就是 1905 年的韦德伯恩定理，@exr:rng-wedderburn用 A3 的类方程证明了它。因此，像$\mathbb{H}$这样不交换的除环必定是无限的。

::: check chk:rng-units
1. 列出 $\mathbb{Z}/15$ 的单位及其逆元，并列出它的零因子。
2. 用扩展欧几里得算法求$5$在$\mathbb{Z}/17$中的逆元。
3. 求$\mathbb{Z}/8$及$\mathbb{Z}/10$中的幂零元素和幂等元素。
4. $(1, 1)$是$\mathbb{Z} \times \mathbb{Z}$的单位吗？$(2, 1)$是吗？$(2, 0)$是零因子吗？
:::

## 数论中的模 n 整数 {#sec:rng-units-link link=T1}

数论分卷很早就把$\mathbb{Z}/n$当作一个环来研究，就在它的第一章（@def:zn-ring）。它分两部分证明了@prop:rng-zn-unit-or-zero-divisor的二分性：模 n 的单位是与$n$互素的类（@prop:zn-unit-iff-coprime），而模 n 的零因子是其他非零类（@prop:zn-zero-divisor-gcd）。该分卷随后用单位群证明费马定理和欧拉定理。在这里，同样的事实是环中一般规律的首个例子。
