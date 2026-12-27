---
title: 六个指数
---

哪些实数$t$能使$2^t$、$3^t$、$5^t$都是整数？正整数和$0$具有这一性质。还有其他数吗？三个条件中少一个都不够：当$t = \log_23$时，数$2^t = 3$是整数。格尔丰德–施奈德定理无法回答这个问题，因为它只涉及代数数$t$。

::: theorem thm:dgsc-six (六指数定理的表述) {lean="none: not in Mathlib"}
设$x_1, x_2$是在$\mathbb{Q}$上线性无关的复数，$y_1, y_2, y_3$是在$\mathbb{Q}$上线性无关的复数。那么六个数$e^{x_iy_j}$中至少有一个是超越数。
:::

**六指数定理**在 Siegel 时代就已为人所知。Lang [@lang1966] 和 Ramachandra [@ramachandra1968] 发表了证明。我们在以后的任何证明中都不使用这个定理。所用的方法是@sec:dgsc-proof中的方法：构造一个有很多零点的辅助函数，并取它的第一个非零点。@exr:dgsc-six-proof引导读者走完整个证明。

::: proposition prop:dgsc-three-primes (三个幂) {lean="none: it rests on a stated theorem"}
由六指数定理：若$t$是实数，且$2^t$、$3^t$、$5^t$是整数，则$t$是整数。
:::

::: proof
假设$t$是无理数。那么$x_1 = 1$和$x_2 = t$在$\mathbb{Q}$上线性无关。数$y_j = \log2, \log3, \log5$在$\mathbb{Q}$上线性无关，因为$2^a3^b5^c = 1$在整数$a, b, c$下给出$a = b = c = 0$。六个数$e^{x_iy_j}$是$2, 3, 5, 2^t, 3^t, 5^t$。它们都是整数，与@thm:dgsc-six矛盾。

所以$t = p/q$是最简形式，且$q \geq 1$。整数$N = 2^t$满足$N^q = 2^p$。因此$N = 2^j$，且$jq = p$，所以$q$整除$p$。故得$q = 1$。
:::

@fig:dgsc-exponentials以一个两行三列的表格形式显示这些数字。

::: figure fig:dgsc-exponentials {fig=t8-dgsc-exponentials width=0.75}
六个数$e^{x_iy_j}$对应$x = (1, t)$和$y = (\log2, \log3, \log5)$。根据定理，如果$t$是无理数，则这六个数不可能全是代数数。虚线框内包含下述猜想中的四个数。
:::

## 四个指数

两个幂次够用吗？证明需要形状$2 \times 3$：零点个数必须超过函数的增长速度；而对于形状$2 \times 2$，两者相等。

::: remark rem:dgsc-four (关于四个指数的猜想)
这个猜想说：如果$x_1, x_2$在$\mathbb{Q}$上线性无关，且$y_1, y_2$在$\mathbb{Q}$上线性无关，那么四个数$e^{x_iy_j}$中至少有一个是超越数。由此可得，如果$2^t$和$3^t$是整数，则$t$是整数。阿劳格鲁和厄尔多斯于1944年研究过两个素数的情形[@alaoglu1944]。
:::

截至2026年12月24日的情况如下。在我们所知的同行评审文献中，这个猜想仍是开放问题。它可由舒恩猜想的结论（@rem:dlwt-schanuel）推出。一份2026年12月9日的预印本声称证明了舒恩猜想和四指数猜想[@openai2026j]。该预印本附有Lean证明，对该Lean证明的独立检查也已通过[@sutherland2026schanuel]。当天我们没有找到经同行评审的文献。因此，我们仍将该命题视为猜想，本书中没有任何证明依赖它。

::: check chk:dgsc-six
1. 用该定理证明$2^\pi$、$3^\pi$和$5^\pi$并非全部是代数数。
2. 设 $t = \log_23$，因此 $2^t = 3$。该定理对 $3^t$ 和 $5^t$ 说了什么？
3. 为何$y_j$必须线性无关？检验$x = (1, \log_23)$和$y = (\log2, 2\log2, 3\log2)$。
:::
