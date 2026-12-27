---
title: 曲线上的离散对数
---

> 本节为节选，部分内容未收录。

T1 用素数$p$模的原根的幂构造了 Diffie–Hellman 密钥交换。其安全性依赖于离散对数：由$g$和$g^k$求$k$。任何有限循环群都给出同样的问题。本节使用有限域上椭圆曲线的点群，并采用加法记号。

## 问题

设$E$是$\mathbb{F}_q$上的椭圆曲线，且$G \in E(\mathbb{F}_q)$的阶为$n$。映射$k \mapsto kG$是从$\{0, 1, \dots, n - 1\}$到循环子群$\langle G \rangle$的双射。幂$g^k$变成倍点$kG$，积变成和。

::: definition def:eccr-dlp (椭圆曲线离散对数)
设$E$是有限域$\mathbb{F}_q$上的椭圆曲线，设$G \in E(\mathbb{F}_q)$是阶为$n$的点，且设$Q \in \langle G \rangle$。**椭圆曲线离散对数问题**是求满足$0 \leq k < n$和$Q = kG$的整数$k$。这个$k$是以$G$为底的$Q$的离散对数。
:::

正向映射很快：@sec:eccr-scalar用约$2 \log_2 k$次群运算算出$kG$。对于一般曲线，目前不知道任何能在关于$\log n$的多项式时间内将其求逆的方法。@sec:eccr-attacks介绍了现有的方法。

::: example ex:eccr-f101 ($\mathbb{F}_{101}$上的曲线)
取$\mathbb{F}_{101}$上的$E : y^2 = x^3 + x + 1$，以及$G = (8, 4)$；由于$8^3 + 8 + 1 = 521 \equiv 16 = 4^2$，它是一个点。对于$2G$，切线的斜率为$\lambda = (3 \cdot 8^2 + 1)/(2 \cdot 4) = 193/8 \equiv 92/8$。8 的逆元是 38，因为$8 \cdot 38 = 304 = 3 \cdot 101 + 1$。所以$\lambda = 92 \cdot 38 \equiv 62$，并且
$$ x(2G) = 62^2 - 2 \cdot 8 \equiv 91 , \qquad y(2G) = 62(8 - 91) - 4 \equiv 1 . $$
过$G$和$2G$的弦的斜率为$(1 - 4)/(91 - 8) = -3/83 \equiv 17$，并给出$3G = (89, 33)$。在$3G$处的切线的斜率为$29/66 \equiv 54$，并给出$6G = (11, 38)$。

点$G$的阶为 105。事实上，$105G = O$，而$35G$、$21G$和$15G$都不是$O$。所以 105 整除$\#E(\mathbb{F}_{101})$。哈塞界（@thm:ecff-hasse）给出$\#E(\mathbb{F}_{101}) \leq 102 + 2\sqrt{101} < 123$，所以$\#E(\mathbb{F}_{101}) = 105$且$G$生成该群。
:::

$G$的倍点会遍历全部 105 个点，其次序看起来是随机的（@fig:eccr-opening）。点$Q = (64, 66)$是$47G$，但坐标中没有任何信息表明这一点。

## 交换

T1 中的交换可以逐字沿用。

::: definition def:eccr-ecdh (椭圆曲线 Diffie–Hellman)
爱丽丝和鲍勃公开商定$\mathbb{F}_q$上的一条曲线$E$和一个阶为$n$的点$G$。爱丽丝选取满足$1 \leq a < n$的秘密整数$a$，并发送$A = aG$。鲍勃选取秘密$b$，并发送$B = bG$。爱丽丝计算$aB$，鲍勃计算$bA$。这就是**椭圆曲线 Diffie–Hellman** 交换，公共点$K = abG$是共享密钥。
:::

两个结果相等，因为根据阿贝尔群中倍点的规则，$aB = a(bG) = (ab)G = b(aG) = bA$。实际中，密钥是$K$的$x$坐标，并送入哈希函数。@fig:eccr-exchange展示了谁知道什么。

::: figure fig:eccr-exchange {fig=t4-eccr-exchange width=0.9}
在$\mathbb{F}_{101}$上、以$G = (8, 4)$为参数的$y^2 = x^3 + x + 1$上进行交换。爱丽丝保留$a = 6$并发送$A = (11, 38)$；鲍勃保留$b = 11$并发送$B = (93, 84)$。双方将收到的值乘以自己保留的秘密值，都得到$K = 66G = (32, 28)$。中间一行列出窃听者看到的内容：曲线、$G$、$A$和$B$。
:::

::: example ex:eccr-toy-exchange (手工交换)
在@ex:eccr-f101的曲线上，爱丽丝取$a = 6$并发送$A = 6G = (11, 38)$。鲍勃取$b = 11$并发送$B = 11G = (93, 84)$。爱丽丝沿$6 = 110_2$计算$6B$：

1. $2B$：斜率为$(3 \cdot 93^2 + 1)/(2 \cdot 84) \equiv 92/67 \equiv 92 \cdot 98 \equiv 27$，且$2B = (38, 88)$。
2. $3B = 2B + B$：斜率为$(84 - 88)/(93 - 38) \equiv 97/55 \equiv 97 \cdot 90 \equiv 44$，且$3B = (88, 35)$。
3. $6B = 2(3B)$：斜率为$(3 \cdot 88^2 + 1)/70 \equiv 3/70 \equiv 3 \cdot 13 = 39$，且$6B = (32, 28)$。

鲍勃计算$11A$，也得到$(32, 28)$。双方都求出了$66G$，并且都没有得知对方的秘密。
:::





包`examples/T4/ecc`中有一个该交换的玩具版本。它的群`Toy`是$\mathbb{F}_p$上的一条曲线，满足$p = 2^{61} - 1$，其群阶是接近$2^{61}$的素数$N$。每一方保留一个秘密$d$，公开$dG$，并取$d$乘以对方公钥所得的$x$坐标作为共享密钥。

```go file=examples/T4/ecc/toy.go region=ecdh
// Public is the public key dG of the secret d.
func (g Group) Public(d *big.Int) Point { return g.Mul(d, g.G) }

// Shared is the x-coordinate of dQ, the key that the owner of d shares
// with the owner of the public key Q. It is not secure in the toy group.
func (g Group) Shared(d *big.Int, Q Point) *big.Int { return g.Mul(d, Q).X }
```



::: pitfall
基点必须有大素数阶，或其阶中有一个大素因子。在@ex:eccr-f101的曲线上，点$(0, 1)$是$55G$，阶为$105/\gcd(55, 105) = 21$。基于$(0, 1)$的交换只有 21 个可能的密钥。
:::

::: check chk:eccr-dlp
1. 在$\mathbb{F}_{101}$上的$y^2 = x^3 + x + 1$中，用切线规则计算$2(0, 1)$。
2. 在交换中，伊芙能看到$E$、$G$、$a$、$b$、$A$、$B$、$K$中的哪些？
3. 鲍勃发送$B = (93, 84)$，爱丽丝的秘密是$a = 6$。如果伊芙得知了$b = 11$，她会怎样得到$K$？
:::
