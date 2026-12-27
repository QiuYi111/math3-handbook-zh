---
title: $-1$模$5^n$的平方根
---

没有整数的平方等于$-1$，但模$5$时有两个：$2^2 = 4 \equiv -1$和$3^2 = 9 \equiv -1$。模$25$时会发生什么？一个解$x$是$2$或$3$模$5$。代入$x = 2 + 5s$，然后
$$ x^2 + 1 = 5 + 20s + 25s^2 \equiv 5(1 + 4s) \pmod{25} , $$
所以 $1 + 4s \equiv 0 \pmod 5$，而 $s = 1$给出 $x = 7$。同样地，$7 + 25s$在模 $125$下解出 $s = 2$，而 $57 + 125s$在模 $625$下解出 $s = 1$。我们得到
$$ 2^2 + 1 = 5 , \qquad 7^2 + 1 = 2 \cdot 5^2 , \qquad 57^2 + 1 = 26 \cdot 5^3 , \qquad 182^2 + 1 = 53 \cdot 5^4 . $$ {#eq:acmp-four-squares}

每一步中，$s$模$5$只有一个选择，因为关于$s$的方程是线性的，系数为$2x \not\equiv 0 \pmod 5$。因此，模$5$的剩余类$2$从@fig:acmp-opening中残差树的一条路径出发。剩余类$3$从另一条路径$3, 18, 68, 443, \dots$出发，它是第一条路径的相反数。

## 用单个对象代替一个序列

整数$2, 7, 57, 182$是解的近似值。没有哪个整数是精确解，但整个剩余类序列可以充当一个解。取所有形如
$$ (x_1, x_2, x_3, \dots) , \qquad x_n \in \mathbb{Z}/5^n , \qquad x_{n+1} \equiv x_n \pmod{5^n} , $$ {#eq:acmp-compatible}
并逐项相加、逐项相乘的序列。这得到5进整数环$\mathbb{Z}_5$，它是A5用于伽罗瓦群的环$\mathbb{Z}/5^n$的逆极限（@def:igal-inverse-limit）。整数$a$对应其剩余类组成的常值序列。序列$i = (2, 7, 57, 182, \dots)$在$\mathbb{Z}_5$中满足$i^2 = -1$。

同样的构造也适用于多项式。在$k[x]$中，元素$1 - x$没有逆元，但
$$ (1 - x)(1 + x + x^2 + \dots + x^{n-1}) = 1 - x^n $$
模$x^n$为$1$。这些和组成的相容序列就是$k[[x]]$中的幂级数$1 + x + x^2 + \cdots$。理想$(x)$取代了$(5)$的地位。

本章对任意环$A$、任意理想$I$和任意模$M$做同样的事。@sec:acmp-topology把"模$I$的高次幂接近"变成一个拓扑，@sec:acmp-completion补上缺失的极限。对诺特环，这一构造性质良好。@sec:acmp-artin-rees的Artin-Rees引理表明完备化保持正合列（@sec:acmp-exact），以及哪些元素会在过程中丢失（@sec:acmp-krull-intersection）。完备化仍是诺特环（@sec:acmp-noetherian）。@sec:acmp-hensel用牛顿法提升根，正如我们这里手工所做。@fig:acmp-map展示这些结果之间的依赖关系。

::: figure fig:acmp-map {fig=a7-acmp-map width=0.85}
本章的步骤。Artin-Rees引理（对诺特环上有限生成模）给出正合性，并得到克鲁尔交集定理。
:::

::: check chk:acmp-opening
1. 继续路径：用$(182 + 625s)^2 + 1 \equiv 0 \pmod{5^5}$求$s$。
2. 证明$x^2 \equiv -1 \pmod 4$无解。对于$p = 2$，哪一步提升失败？
3. 是否存在元素$\mathbb{Z}_5$，它的平方等于$5$？考虑模$25$的情况。
:::
