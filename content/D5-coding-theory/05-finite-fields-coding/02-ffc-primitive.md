---
title: 本原多项式与对数
---

在@ex:ffc-bytes中的两个域里，字节$\texttt{02}$都是$x$所在的类。它在二维码所用的域中有255个幂，在AES的域中却只有51个。

## 本原多项式

::: definition def:ffc-primitive-polynomial (有限域上的本原多项式)
一个有限域上的**本原多项式**$\mathbb{F}_q$，次数为$m \ge 1$，是$\mathbb{F}_q$上群$\mathbb{F}_{q^m}^\times$的生成元的最小多项式。
:::

::: lean def:ffc-primitive-polynomial
:::

这样的多项式$f$是首一不可约的，且$f(0) \ne 0$。它的次数是$m$，因为生成元$g$的幂占满$\mathbb{F}_{q^m}^\times$。$x$在$\mathbb{F}_q[x]/(f)$中的类是一个生成元，因为$x \mapsto g$给出它与$\mathbb{F}_{q^m}$的同构。（在A4中，“本原”指内容为1，是另一个概念。）

::: theorem thm:ffc-primitive-count (本原多项式的个数)
$\mathbb{F}_q$上次数为$m$的本原多项式有$\varphi(q^m - 1)/m$个。
:::

::: proof
设$g$是生成元。由@eq:ffc-minpoly可知，其最小多项式的根是它的$m$个互不相同的共轭元$g^{q^i}$。由于$\gcd(q^i, q^m - 1) = 1$，它们都是生成元。所以$\varphi(q^m - 1)$个生成元分成每类$m$个共轭元，每个次数为$m$的本原多项式对应一类。
:::

::: lean thm:ffc-primitive-count
:::

对于 $q = 2$ 和 $m = 1$，唯一的本原多项式是 $x + 1$。对于字节，是 $\varphi(255) = 2 \cdot 4 \cdot 16 = 128$，因此在 $\mathbb{F}_2$ 上度为 8 的 30 个不可约多项式中，有 16 个是本原的（@fig:ffc-primitive）。

::: figure fig:ffc-primitive {fig=d5-ffc-primitive width=1}
在$\mathbb{F}_2$上，次数为$m$的不可约多项式（空心）和本原多项式（实心）的个数，采用对数刻度。当$m = 2, 3, 5, 7$时两者相等，此时$2^m - 1$是素数。当$m = 11$时分别为 186 和 176，因为$2^{11} - 1 = 23 \cdot 89$。
:::

::: proposition prop:ffc-primitive-test (判断本原多项式的方法)
设$f \in \mathbb{F}_q[x]$是次数为$m \ge 1$的首一多项式，并设$N = q^m - 1$。那么$f$是本原多项式，当且仅当

1. $x^N \equiv 1 \pmod f$，以及
2. 对整除$N$的每个素数$\ell$，均有$x^{N/\ell} \not\equiv 1 \pmod f$。
:::

::: proof
如果$f$是本原的，那么$x$在$\mathbb{F}_q[x]/(f)$中的类是一个生成元，阶为$N$，且两个条件都成立。

反过来，设条件成立，且 $R = \mathbb{F}_q[x]/(f)$。$x$的类是 $R$的一个单位，其阶整除 $N$，但不整除任何 $N/\ell$。因此，其阶为 $N$，且 $1, x, \dots, x^{N-1}$是 $N$个不同的单位。由于 $R$有 $q^m = N + 1$个元素，故 $R$的每一个非零元素都是单位。所以 $R$是一个有 $q^m$个元素的域，$f$是不可约的，且 $f$是生成元 $x$的最小多项式。
:::

::: lean prop:ffc-primitive-test
:::

该测试并不假设$f$是不可约的。它证明了这一点。当$f(0) = 0$成立时，条件1失效，因为此时$x$不是模$f$的单位。

::: algorithm alg:ffc-primitive-test (怎样判断多项式是否本原？)
1. 输入：次数为$m \ge 1$的首一多项式$f \in \mathbb{F}_q[x]$，以及整除$N = q^m - 1$的素数
2. 如果 $f(0) = 0$：返回 false
3. 如果 $x^N \bmod f \ne 1$：返回 false
4. 对于每个整除$N$的素数$\ell$：
5. | 若$x^{N/\ell} \bmod f = 1$，返回 false
6. 返回 true
:::

重复平方法求每个幂，只需至多$2 \log_2 N$次模$f$乘法。

::: example ex:ffc-aes-qr (两个用于字节的多项式)
这里 $N = 255 = 3 \cdot 5 \cdot 17$，因此测试考察 $x^{85}$、$x^{51}$ 和 $x^{15}$。模 $x^8 + x^4 + x^3 + x + 1$ 时，程序找到 $x^{51} = 1$。所以这个多项式不是本原的，且 $x$ 的阶为 51，因为 $x^3$ 和 $x^{17}$ 不等于 1。二维码的多项式通过了测试，所以它是本原的。
:::

## 对数表

设$g$是$\mathbb{F}_q^\times$的一个生成元。对于$a \ne 0$，离散对数$\operatorname{ind}_g(a)$是指数$k$，满足$g^k = a$和$0 \le k < q - 1$（@def:ffld-generator）。则$ab = g^{\operatorname{ind}_g(a) + \operatorname{ind}_g(b)}$对非零元素$a$和$b$成立。元素0没有对数，因此是单独情况。

::: algorithm alg:ffc-tables (乘法表)
1. 一个包含$q$个元素的域及其生成元$g$
2. $a \leftarrow 1$
3. 对于$k = 0, \dots, q - 2$：
4. | $\mathrm{exp}[k] \leftarrow a$, $\mathrm{exp}[k + q - 1] \leftarrow a$, $\mathrm{log}[a] \leftarrow k$
5. | $a \leftarrow a g$
6. $a$与$b$的乘积是$0$，若$a = 0$或$b = 0$，否则为$\mathrm{exp}[\mathrm{log}[a] + \mathrm{log}[b]]$
:::

::: lean alg:ffc-tables
:::

```go file=examples/D5/gf/gf.go region=tables
f.log[0] = -1 // 0 has no logarithm
a := 1
for k := range n {
    f.exp[k], f.exp[k+n] = a, a // twice, so that a sum of two logarithms needs no reduction
    f.log[a] = k
    a = f.slowMul(a, g)
}
```

建立这些表格，只需进行$q - 1$次较慢的乘法。此后，一次乘法只需一次整数加法和三次查表。

## 对数的和

若元素以其对数形式存储，则只需再增加一个表格即可得到和。

::: definition def:ffc-zech (Zech对数)
设$g$是$\mathbb{F}_q^\times$的一个生成元，设$i$是模$q - 1$的剩余且满足$g^i \ne -1$。**泽赫对数**$Z(i)$是模$q - 1$的剩余且满足$g^{Z(i)} = 1 + g^i$。
:::

::: lean def:ffc-zech
:::

恰好一个剩余元没有泽赫对数。当 $q$ 为奇数时，是 $(q - 1)/2$，因为 $-1$ 是阶为 2 的元素；当 $q$ 为偶数时，是 $0$，因为 $-1 = 1$。对于 $g^j \ne -g^i$ 我们得到
$$ g^i + g^j = g^i (1 + g^{j-i}) = g^{i + Z(j - i)} . $$ {#eq:ffc-zech-sum}

::: example ex:ffc-zech (8 元素域的 Zech 对数)
令$g^3 = g + 1$代入$\mathbb{F}_8$。则$Z(1), \dots, Z(6)$为$3, 6, 1, 5, 4, 2$。例如$1 + g^2 = g^6$，因此$Z(2) = 6$且$Z(6) = 2$。由@eq:ffc-zech-sum得$g^2 + g^6 = g^{2 + Z(4)} = g^7 = 1$。
:::

## 具有最长周期的移位寄存器

A5 定义了多项式在$\mathbb{F}_2$上的寄存器。在$\mathbb{F}_q$上，$f = x^m + f_{m-1} x^{m-1} + \dots + f_0$的寄存器有$m$个单元，每个单元包含$\mathbb{F}_q$中的元素。如同@def:ffld-lfsr所述，一个状态$(s_0, \dots, s_{m-1})$是$s_0 + s_1 x + \dots + s_{m-1} x^{m-1}$对$f$的同余类。一步将其乘以$x$。因此，新单元$0$是$-f_0 s_{m-1}$，新单元$i \ge 1$是$s_{i-1} - f_i s_{m-1}$。一个状态的周期是最小的步数（至少为1），使其回到原状。@fig:ffc-lfsr展示了一个寄存器及其最长循环。

::: theorem thm:ffc-lfsr-primitive (周期最长的寄存器) {lean="none: needs the order of a polynomial as the period of every state of its register; the proof is long"}
设$f \in \mathbb{F}_q[x]$是次数为$m \ge 1$的首一多项式，且$f(0) \ne 0$。下列命题等价：

1. $f$是本原的；
2. 寄存器中每一个非零状态的周期为$q^m - 1$；
3. 寄存器的某个非零状态的周期为$q^m - 1$。
:::

::: proof
设$R = \mathbb{F}_q[x]/(f)$和$N = q^m - 1$。若$f$是本原的，则$R$是域，且$x$的阶为$N$。对于$s \ne 0$，方程$x^k s = s$等价于$x^k = 1$，因此周期为$N$。由第2条可推出第3条。

设$s \ne 0$的周期为$N$。由于$f(0) \ne 0$，$x$的类是一个单位，因此状态$x^k s$均非零。对于$0 \le k < N$，它们互不相同。所以它们都是$R$中的$N$个非零元素，其中一个是$1$。因此$s$是一个单位，且$x^k s = s$成立当且仅当$x^k = 1$。所以$x$的阶为$N$，且$f$由@prop:ffc-primitive-test可知是本原的。
:::

::: figure fig:ffc-lfsr {fig=d5-ffc-lfsr width=1}
$x^4 + x + 1$的寄存器及其15个非零状态的循环，记为$s_0 s_1 s_2 s_3$。从$1000$出发，经过$k$步后得到的状态是$\alpha^k$。
:::

每一步读取一个单元，或读取各单元的固定线性组合。由于在$R$中$x^m = -f_{m-1} x^{m-1} - \dots - f_0$，值序列$u_0, u_1, \dots$满足
$$ u_{t+m} = -f_{m-1} u_{t+m-1} - \dots - f_1 u_{t+1} - f_0 u_t \qquad (t \ge 0) . $$ {#eq:ffc-recurrence}
所以属于递推关系的是$f$本身，而不是它的反多项式。第8章用反多项式$x^m f(1/x)$表示递推关系，@exr:ffc-reciprocal比较了两者。

::: check chk:ffc-primitive
1. $\mathbb{F}_2$上有多少个4次本原多项式？哪一个4次不可约多项式不是本原的？
2. 在$\mathbb{F}_9$中，$Z(i)$对哪个剩余类$i$没有定义？
3. $\mathbb{F}_2$上的多项式$x^2 + 1$满足$f(0) \ne 0$。它的三个非零状态的周期分别是多少？
:::
