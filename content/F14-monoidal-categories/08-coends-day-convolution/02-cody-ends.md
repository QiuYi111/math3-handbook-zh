---
title: 端与余端作为极限
---

盒子上的积分可以逐个变量计算。端和余端也有这样的规则吗？

## 定义与存在性

设$T \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$是一个函子。由@def:kan-coend，从$e$到$T$的楔是一族$w_c \colon e \to T(c, c)$，其中
$$ T(c, f) \circ w_c = T(f, c') \circ w_{c'} \colon e \to T(c, c') \qquad \text{for each } f \colon c \to c' . $$ {#eq:cody-wedge}
终点$\int_c T(c, c)$是万有楔：每个楔都恰好以一种方式经过它分解（@fig:cody-wedge）。余端$\int^c T(c, c)$是万有余楔。在$\mathcal{E}^{\mathrm{op}}$中取值的$T$的余端，是$T^{\mathrm{op}}$的端，所以关于端的每个陈述都有关于余端的对偶陈述。

::: figure fig:cody-wedge {fig=f14-cody-wedge width=0.8}
函数$T$的万有楔。内方格是端的条件（@eq:cody-wedge）。对于第二个楔$v$，恰有一条虚箭头$u$，使对所有对象$c$，三角形都可交换。
:::

::: proposition prop:cody-existence (作为等化子的端)
设$\mathcal{C}$是小范畴，且$\mathcal{E}$有积和等化子。那么每个$T \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$都有端，即两个态射的等化子：
$$ \prod_{c} T(c, c) \rightrightarrows \prod_{f \colon c \to c'} T(c, c') . $$ {#eq:cody-equalizer}
保持积和等化子的函子保持端。对偶地，若$\mathcal{E}$有和积和余等化子，则余端存在；保持余极限的函子也保持余端。
:::

::: proof
在$f$处，两个态射的分量是$T(c, f) \circ \operatorname{pr}_c$和$T(f, c') \circ \operatorname{pr}_{c'}$。从$e$出发的族$(w_c)$使它们相等，当且仅当@eq:cody-wedge成立。所以万有楔就是等化子（@def:lim-equalizer），保持积和这个等化子的函子也保持它。
:::

对于集合，像$S \times -$这样的左伴随保持合取（@prop:adj-exponential，@thm:adj-preserves-limits）。所以
$$ S \times \int^c T(c, c) \cong \int^c S \times T(c, c) . $$ {#eq:cody-product-rule}

## 映射入端的态射和从余端出发的态射

::: proposition prop:cody-hom (同态与端)
设$\mathcal{E}$是局部小的，设$T \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$是一个函子，$X$是$\mathcal{E}$中的一个对象。如果$T$的终点或余终点存在，则
$$ \mathcal{E} \Bigl( X, \int_c T(c, c) \Bigr) \cong \int_c \mathcal{E}(X, T(c, c)) , \qquad \mathcal{E} \Bigl( \int^c T(c, c), X \Bigr) \cong \int_c \mathcal{E}(T(c, c), X) , $$ {#eq:cody-hom}
这两个双射关于$X$都是自然的。
:::

::: proof
在$\mathsf{Set}$中，$(c', c) \mapsto \mathcal{E}(X, T(c', c))$的端是满足@eq:cody-wedge的族$(w_c)$的集合，所以它就是从$X$到$T$的楔的集合。由泛性质，$u \mapsto (w_c \circ u)_c$是$\mathcal{E}(X, \int_c T(c, c))$到这个集合的双射。所以即使$\mathcal{C}$是大范畴，这些族也构成一个集合。这个双射关于$X$是自然的。第二个命题是第一个命题在$\mathcal{E}^{\mathrm{op}}$中的情形。它的端里的函子是$(c', c) \mapsto \mathcal{E}(T(c, c'), X)$。
:::

## 参数与富比尼定理

::: theorem thm:cody-fubini (参数与富比尼定理)
1. 设$T \colon \mathcal{A}^{\mathrm{op}} \times \mathcal{A} \times \mathcal{D} \to \mathcal{E}$是函子，并设所有端$S(d) = \int_a T(a, a, d)$都存在，相应楔为$w^d$。那么使$S$成为函子$\mathcal{D} \to \mathcal{E}$，使每个$w_a^d \colon S(d) \to T(a, a, d)$关于$d$都是自然的，方式恰有一种。
2. 设$T \colon \mathcal{A}^{\mathrm{op}} \times \mathcal{A} \times \mathcal{B}^{\mathrm{op}} \times \mathcal{B} \to \mathcal{E}$是函子，并设对所有$b'$和$b$，$S(b', b) = \int_a T(a, a, b', b)$存在。那么
$$ \int_{(a, b)} T(a, a, b, b) \cong \int_b \int_a T(a, a, b, b) . $$ {#eq:cody-fubini}
这里左边的端是对$\mathcal{A} \times \mathcal{B}$取的。一侧存在当且仅当另一侧存在。
3. 如果对所有$a'$和$a$，$\int_b T(a', a, b, b)$也存在，那么
$$ \int_a \int_b T(a, a, b, b) \cong \int_b \int_a T(a, a, b, b) , $$ {#eq:cody-interchange}
一边存在当且仅当另一边存在。

余端的对偶命题也成立。
:::

::: proof
第一部分。设$k \colon d \to d'$。族$T(a, a, k) \circ w_a^d$是从$S(d)$到$T(-, -, d')$的楔形，因为$T(a, f, d') \circ T(a, a, k) = T(a, a', k) \circ T(a, f, d)$，且对第一个变量同样成立。所以存在唯一的$S(k)$，使得
$$ w_a^{d'} \circ S(k) = T(a, a, k) \circ w_a^d \qquad \text{for all } a . $$ {#eq:cody-parameter}
这是$w_a$的自然性。$S(d)$的恒等式满足$k = 1_d$的方程，而$S(k') \circ S(k)$满足$k' \circ k$的方程。因此，唯一性表明$S$是一个函子。

*第二部分.* 由第一部分，$S$是$\mathcal{B}^{\mathrm{op}} \times \mathcal{B}$上的函子。我们用$w_a^{b', b} \colon S(b', b) \to T(a, a, b', b)$表示它的楔。我们证明，对每个对象$e$，规则
$$ v_{a, b} = w_a^{b, b} \circ u_b $$ {#eq:cody-fubini-rule}
是从$\mathcal{B}$上的楔$u_b \colon e \to S(b, b)$到$\mathcal{A} \times \mathcal{B}$上的楔$v_{a, b} \colon e \to T(a, a, b, b)$的双射。这条规则与由态射$e' \to e$的复合可交换，所以它把万有楔映为万有楔。

设$v$是$\mathcal{A} \times \mathcal{B}$上的楔。对于固定的$b$，态射$(f, 1_b)$表明$(v_{a, b})_a$是$\mathcal{A}$上的楔。因此，存在唯一的$u_b$满足@eq:cody-fubini-rule。我们证明$u$是$\mathcal{B}$上的楔。对于$g \colon b \to b'$，由@eq:cody-parameter得，
$$ w_a^{b, b'} \circ S(b, g) \circ u_b = T(a, a, b, g) \circ w_a^{b, b} \circ u_b = T(a, a, b, g) \circ v_{a, b} , $$
并且同样有$w_a^{b, b'} \circ S(g, b') \circ u_{b'} = T(a, a, g, b') \circ v_{a, b'}$。由$v$对$(1_a, g)$的楔条件，两个右端相等。映入端$S(b, b')$的态射由它与所有$w_a^{b, b'}$的复合唯一确定。所以$S(b, g) \circ u_b = S(g, b') \circ u_{b'}$。

反过来，设$u$是$\mathcal{B}$上的楔，并由@eq:cody-fubini-rule定义$v$。同样的计算从右往左读，就得到$v$对$(1_a, g)$的楔条件。$(f, 1_b)$的条件成立，因为$w^{b, b}$是楔。对于$f \colon a \to a'$和$g \colon b \to b'$，我们把两者结合起来：
$$ \begin{aligned} T(a, f, b, g) \circ v_{a, b} &= T(a, f, b, b') \circ T(a, a, b, g) \circ v_{a, b} = T(a, f, b, b') \circ T(a, a, g, b') \circ v_{a, b'} \\ &= T(a, a', g, b') \circ T(a, f, b', b') \circ v_{a, b'} = T(a, a', g, b') \circ T(f, a', b', b') \circ v_{a', b'} . \end{aligned} $$
最后一项是$T(f, a', g, b') \circ v_{a', b'}$。所以$v$是$\mathcal{A} \times \mathcal{B}$上的楔。

*第三部分.* 两边都等于$\int_{(a, b)} T(a, a, b, b)$，由第二部分对$T$以及对$T$（变量互换）可得。
:::

这里的范畴$\mathcal{A}$和$\mathcal{B}$可以是大范畴。

::: check chk:cody-ends
1. 设$\mathcal{C}$只有恒等态射。$\int_c T(c, c)$和$\int^c T(c, c)$是什么？
2. 把@eq:cody-equalizer作用于$\mathcal{C} = \mathsf{B}G$和$\mathcal{E} = \mathsf{Set}$，写出结果，并把端描述为一个集合。
3. 在@thm:cody-fubini的第二部分中，证明在哪里用到了$S(b, b')$也是$b \neq b'$的端？
:::
