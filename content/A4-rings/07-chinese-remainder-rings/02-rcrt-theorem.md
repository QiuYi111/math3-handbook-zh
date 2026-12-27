---
title: 定理
---

设$I_1, \dots, I_k$是交换环$R$的理想。每个商映射$R \to R/I_i$都是同态。把它们并排拼在一起，得到映射
$$ \varphi \colon R \to R/I_1 \times R/I_2 \times \dots \times R/I_k , \qquad r \mapsto (r + I_1, r + I_2, \dots, r + I_k) . $$ {#eq:rcrt-map}
目标环是这$k$个环的乘积，每个位置上的运算都与第一章中两个环的乘积相同。@sec:rcrt-products会详细研究它。映射$\varphi$是环同态，因为每个位置上的映射都是同态。元素$r$映到$0$，当且仅当$r$属于每个$I_i$。因此
$$ \ker \varphi = I_1 \cap I_2 \cap \dots \cap I_k . $$
由第一同构定理（@thm:rquo-first-isomorphism）可知，$R/(I_1 \cap \dots \cap I_k)$同构于$\varphi$的像。**环的中国剩余定理**说明了像何时是全部。

## 中国剩余定理

::: theorem thm:rcrt-crt (环的中国剩余定理)
设$I_1, \dots, I_k$是交换环$R$中两两互素的理想。那么@eq:rcrt-map的映射$\varphi$是满射，并且诱导出一个环同构。
$$ R / (I_1 I_2 \cdots I_k) \;\cong\; R/I_1 \times R/I_2 \times \dots \times R/I_k . $$
这里 $I_1 \cdots I_k = I_1 \cap \dots \cap I_k$。
:::

::: proof
固定$i$。由@lem:rcrt-coprime-product可知，$I_i$与其他理想的乘积$P_i = \prod_{j \neq i} I_j$互素。因此存在$a_i \in I_i$和$e_i \in P_i$，使得$a_i + e_i = 1$。于是
$$ e_i \equiv 1 \pmod{I_i}, \qquad e_i \equiv 0 \pmod{I_j} \text{ for } j \neq i , $$ {#eq:rcrt-ei}
因为$e_i = 1 - a_i$，且对$j \neq i$有$e_i$属于$P_i \subseteq I_j$。所以$\varphi(e_i)$的第$i$个分量是$1$，其余各分量都是$0$。

设$(r_1 + I_1, \dots, r_k + I_k)$是乘积中的任意元素。令
$$ r = r_1 e_1 + r_2 e_2 + \dots + r_k e_k . $$
模$I_i$时，除$r_i e_i$外每一项都是$0$，而$r_i e_i \equiv r_i$。所以$\varphi(r) = (r_1 + I_1, \dots, r_k + I_k)$，并且$\varphi$是满射。它的核是$I_1 \cap \dots \cap I_k$，由@prop:rcrt-product-inter可知这就是$I_1 \cdots I_k$。第一同构定理给出了这个同构。
:::

::: lean thm:rcrt-crt
:::

元素$e_i$完成了全部工作。它们在模$I = I_1 \cdots I_k$下的类满足
$$ e_i^2 = e_i, \qquad e_i e_j = 0 \text{ for } i \neq j, \qquad e_1 + e_2 + \dots + e_k = 1 $$ {#eq:rcrt-idempotents}
在$R/I$中。由@eq:rcrt-ei，每个等式模$I_j$都成立，所以模$I$也成立，因为$\varphi$在$R/I$上诱导了一个单射。因此$e_i$是$R/I$中的幂等元（@def:rng-idempotent）。在$\mathbb{Z}/15$中，它们是@fig:rcrt-opening中的数$10$和$6$。

元素$e_i$在模$I$下是唯一的，因为同构固定了它们的像。$R$中的元素$a_i$和$e_i$并不唯一，但任意选择都可以。

::: example ex:rcrt-x2-minus-1 (有理系数多项式环的商)
在$\mathbb{Q}[x]$中，理想$(x - 1)$和$(x + 1)$互素，因为
$$ \tfrac12 (x + 1) - \tfrac12 (x - 1) = 1 . $$
它们的乘积是$(x^2 - 1)$。在$1$和$-1$处取值，分别得到$\mathbb{Q}[x]/(x - 1) \cong \mathbb{Q}$和$\mathbb{Q}[x]/(x + 1) \cong \mathbb{Q}$（@prop:pring-factor-theorem）。因此定理给出
$$ \mathbb{Q}[x]/(x^2 - 1) \cong \mathbb{Q} \times \mathbb{Q}, \qquad f \mapsto (f(1), f(-1)) . $$
这些元素是$e_1 = \tfrac12 (x + 1)$，其值为$(1, 0)$；以及$e_2 = \tfrac12 (1 - x)$，其值为$(0, 1)$。$a + bx$的类映到$(a + b, a - b)$，而$(s, t)$来自$s e_1 + t e_2$。
:::

## 整数

当$R = \mathbb{Z}$时，该定理就是 F1 中的中国剩余定理，现在表述为环的同构。

::: corollary cor:rcrt-f1 (整数的中国剩余定理)
设$m_1, \dots, m_k$为两两互质的正整数，且设$M = m_1 m_2 \cdots m_k$。则
$$ \mathbb{Z}/M \cong \mathbb{Z}/m_1 \times \mathbb{Z}/m_2 \times \dots \times \mathbb{Z}/m_k $$
作为环的同构，由$x \mapsto (x \bmod m_1, \dots, x \bmod m_k)$给出。对任意整数$a_1, \dots, a_k$，同余方程组
$$ x \equiv a_1 \pmod{m_1}, \quad \dots, \quad x \equiv a_k \pmod{m_k} $$
有解，且任意两个解相差一个$M$的倍数。
:::

::: proof
由@ex:rcrt-coprime-z可知，理想$m_i \mathbb{Z}$两两互素，其乘积为$M\mathbb{Z}$。应用@thm:rcrt-crt。该方程组的一个解是$x$，满足$\varphi(x) = (a_1, \dots, a_k)$。因为$\varphi$是满射，所以解存在，且两个解之差是核$M\mathbb{Z}$中的元素。
:::

::: lean cor:rcrt-f1
:::

这包含 F1 的@thm:chinese-remainder和@cor:pc-crt-many。它也包含 A3 的群同构$\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$（@thm:sdp-crt），因为环同构保持加法。证明给出了一个方法。由于$M_i = M / m_i$与$m_i$互素，它在模$m_i$下有逆元$u_i$，且$e_i = u_i M_i$属于$M_i \mathbb{Z}$，即其他理想之积。

::: algorithm alg:rcrt-integers (由余数重建整数)
1. $M \gets m_1 m_2 \cdots m_k$, $x \gets 0$
2. 对于$i = 1, \dots, k$
3. | $M_i \gets M / m_i$
4. | $u_i \gets$通过扩展欧几里得算法求$M_i$模$m_i$的逆元
5. | 如果逆元不存在，就停止：这些模数不两两互素
6. | $e_i \gets u_i M_i$
7. | $x \gets x + a_i e_i$
8. 返回 $x \bmod M$
:::

包`crt`使用`math/big`进行运算，所以乘积绝不会溢出。模数$1$被跳过，因为每个整数在模$1$下都是$0$：

```go file=examples/A4/crt/crt.go region=integers
M := big.NewInt(1)
for _, mi := range m {
    M.Mul(M, mi)
}
x := new(big.Int)
for i, mi := range m {
    if mi.Cmp(one) == 0 {
        continue // modulo 1 every number is 0
    }
    Mi := new(big.Int).Quo(M, mi)        // the product of the other moduli
    u := new(big.Int).ModInverse(Mi, mi) // u Mi = 1 mod m_i
    if u == nil {
        return nil, ErrNotCoprime // gcd(Mi, m_i) > 1
    }
    e := u.Mul(u, Mi) // e_i: 1 mod m_i and 0 mod m_j for j != i
    x.Add(x, e.Mul(e, a[i]))
}
return x.Mod(x, M), nil
```

::: example ex:rcrt-sunzi (孙子问题)
求$x$，使得$x \equiv 2 \pmod 3$，$x \equiv 3 \pmod 5$，$x \equiv 2 \pmod 7$。这里$M = 105$。

- $M_1 = 35 \equiv 2 \pmod 3$，其逆元为$u_1 = 2$，所以$e_1 = 70$。
- $M_2 = 21 \equiv 1 \pmod 5$，所以$u_2 = 1$，且$e_2 = 21$。
- $M_3 = 15 \equiv 1 \pmod 7$，所以$u_3 = 1$，且$e_3 = 15$。

然后$x = 2 \cdot 70 + 3 \cdot 21 + 2 \cdot 15 = 233$，且$233 - 210 = 23$。数字$70$、$21$和$15$不依赖于余数$2$、$3$、$2$，因此它们能解所有模数为$3$、$5$和$7$的方程组。
:::

## 模必须两两互素

没有条件$I + J = R$时，该映射可能不是满射。@fig:rcrt-not-coprime展示了最小的情形，其中$R = \mathbb{Z}$且$I = J = 2\mathbb{Z}$。于是$IJ = 4\mathbb{Z}$，而$I \cap J = 2\mathbb{Z}$。

::: figure fig:rcrt-not-coprime {fig=a4-rcrt-not-coprime width=0.8}
映射$\mathbb{Z}/4 \to \mathbb{Z}/2 \times \mathbb{Z}/2$，$k \mapsto (k \bmod 2, k \bmod 2)$，是针对不互素的理想$I = J = 2\mathbb{Z}$。类$0$和$2$映射到$(0, 0)$，类$1$和$3$映射到$(1, 1)$。格子$(0, 1)$和$(1, 0)$什么也得不到。
:::

这个映射既不是单射也不是满射。换别的映射也无济于事：这两个环不同构。在$\mathbb{Z}/2 \times \mathbb{Z}/2$中，每个元素$y$都满足$y + y = 0$，而在$\mathbb{Z}/4$中，元素$1$满足$1 + 1 = 2 \neq 0$。@exr:rcrt-needs-coprime表明，映射$R/(I \cap J) \to R/I \times R/J$是满射，当且仅当$I + J = R$。

::: pitfall pit:rcrt-same-order (元素个数相等还不够)
环$\mathbb{Z}/4$和$\mathbb{Z}/2 \times \mathbb{Z}/2$各有四个元素，且它们不同构。该定理要求理想互素。对于整数，$\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$成立当且仅当$\gcd(m, n) = 1$。否则它们的加法群也不同，因为$\mathbb{Z}/mn$是循环群，而$\mathbb{Z}/m \times \mathbb{Z}/n$不是。
:::

::: check chk:rcrt-theorem
1. 求出模$4$和$9$的幂等元$e_1$和$e_2$，并解$x \equiv 3 \pmod 4$、$x \equiv 7 \pmod 9$。
2. 利用@ex:rcrt-x2-minus-1中的幂等元，求出次数不超过$1$、且满足$f(1) = 5$和$f(-1) = 1$的多项式$f$。
3. 证明$6 \cdot 10 \cdot 15 = 0$在$\mathbb{Z}/30$中成立，并用理想$2\mathbb{Z}$、$3\mathbb{Z}$和$5\mathbb{Z}$解释。
:::
