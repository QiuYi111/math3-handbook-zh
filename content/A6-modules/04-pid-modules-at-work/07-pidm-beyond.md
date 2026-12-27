---
title: 超越主理想域
---

## 结构定理终止之处

结构定理（@thm:snf-structure）有两个前提：环是主理想整环，且模是有限生成的。每个例子都基于一个想法：在整环中，两个非零元素的乘积不为零。

## 两个变量

设$k$为一个域，$R = k[x, y]$和$\mathfrak{m} = (x, y)$为常数项为$0$的多项式构成的理想。它是自由模$R$的一个有限生成子模，且无挠。在主理想整环上，这样的模是自由模（@thm:snf-submodule-free）。在$R$上则不是。

::: proposition prop:pidm-xy-not-free (理想 $(x, y)$) {lean="none: this library has not stated that the ideal is indecomposable and not free"}
设 $R = k[x, y]$ 和 $\mathfrak{m} = (x, y)$。

1. $\mathfrak{m}$中任意两个元素在$R$上线性相关，且$\mathfrak{m}$不是自由模。
2. $\mathfrak{m}$不可分解：如果$\mathfrak{m} = N_1 \oplus N_2$，则$N_1 = 0$或$N_2 = 0$。
3. $\mathfrak{m}$不是循环模的直和。
:::

::: proof
1. 对于$a, b \in \mathfrak{m}$，$b \cdot a - a \cdot b = 0$，且系数$(b, -a)$不能同时为$0$，除非$a = b = 0$。所以$\mathfrak{m}$的一个基至多有一个元素。该基非空，因为$\mathfrak{m} \neq 0$。若$\{c\}$是基，则$\mathfrak{m} = Rc$。于是$c$整除$x$和$y$，所以$c$是非零常数，而它不在$\mathfrak{m}$中。因此$\mathfrak{m}$不是自由模。

2. 设 $\mathfrak{m} = N_1 \oplus N_2$，且假设 $a \in N_1$ 和 $b \in N_2$ 均非零。乘积 $ab$ 等于 $b \cdot a \in N_1$，也等于 $a \cdot b \in N_2$，所以 $ab \in N_1 \cap N_2 = 0$。但 $R$ 是一个整环，因此 $ab \neq 0$。所以 $N_1 = 0$ 或 $N_2 = 0$。

3. 由第2部分，值等于$\mathfrak{m}$的循环模直和只有一个非零直和项，所以$\mathfrak{m}$将是循环模，$\mathfrak{m} = Rc$。第1部分已证明这不成立。
:::

证明只用到$R$是整环，且该理想不是主理想。所以整环中每个不是主理想的理想都不可分解，也不是自由模。$\mathbb{Z}[\sqrt{-5}]$中的理想$I = (2, 1 + \sqrt{-5})$就是一个例子，而@thm:proj-ideal-not-free证明了它是投射的。理想$\mathfrak{m}$甚至不是投射的（@exr:proj-not-projective-m）。@fig:pidm-xy说明为什么$\mathfrak{m}$的两个生成元$x$和$y$不能构成基。

::: figure fig:pidm-xy {fig=a6-pidm-xy width=0.8}
把单项式$x^iy^j$看成点$i, j \leq 4$。理想$(x, y)$包含所有这些单项式，唯独不含$1$。$x$的倍数填满列$i \geq 1$，$y$的倍数填满行$j \geq 1$，两块区域在$xy$的倍数处重叠。重叠部分就是关系$y \cdot x - x \cdot y = 0$，这也是两个生成元不能构成基的原因。
:::

## 不是有限生成的模

在$\mathbb{Z}$上，第二个前提很重要。有理数群没有挠元素，且不是自由群（@prop:modh-q-not-free）。上面第2部分的论证还说明：若$\mathbb{Q} = N_1 \oplus N_2$，其中$a = p/q \in N_1$和$b = r/s \in N_2$非零，则$qr \cdot a = pr = ps \cdot b$是$N_1 \cap N_2$中的非零元素。所以$\mathbb{Q}$不可分解，且它不是循环群，因此不是循环群的直和。

可数多个$\mathbb{Z}$的乘积$\mathbb{Z}^{\mathbb{N}}$是所有整数序列构成的群，其加法逐项进行。它没有挠元素，并包含只有有限多个非零项的序列构成的直和$\mathbb{Z}^{(\mathbb{N})}$；该直和是以$e_0, e_1, e_2, \dots$为基的自由群。乘积本身不是自由群。这里只陈述该结论，不作证明。

::: theorem thm:pidm-baer-specker (巴尔和斯佩克尔) {lean="none: the Baer-Specker theorem is not in Mathlib"}
1. 群$\mathbb{Z}^{\mathbb{N}}$不是自由阿贝尔群[@baer1937]。
2. $\mathbb{Z}^{\mathbb{N}}$的每个可数子群都是自由群[@specker1950]。
3. 每个同态$\mathbb{Z}^{\mathbb{N}} \to \mathbb{Z}$对以$N$个零开头的序列都为零，其中$N$是某个数。因此$\operatorname{Hom}(\mathbb{Z}^{\mathbb{N}}, \mathbb{Z}) \cong \mathbb{Z}^{(\mathbb{N})}$，这是通过限制到$e_n$得到的[@specker1950]。
:::

第3部分推出第1部分。如果$\mathbb{Z}^{\mathbb{N}}$有基$B$，那么$B$将是不可数的，因为$\mathbb{Z}^{\mathbb{N}}$不可数，而可数集上的自由阿贝尔群是可数的。由@thm:modh-free-universal，到$\mathbb{Z}$的同态与映射$B \to \mathbb{Z}$一一对应，而这样的映射有不可数多个。第3部分却说只有可数多个。

## Dedekind 整环

在主理想整环和$k[x, y]$之间，还有数域的整数环，例如$\mathbb{Z}[\sqrt{-5}]$。在那里，理想不必是主理想，但每个非零理想都是投射的；Steinitz定理（@thm:proj-steinitz）描述了有限生成的投射模。每个非零的这样的模都同构于$R^{n-1} \oplus J$，其中$J$是某个理想，$n \geq 1$是它的秩。理想$J$只在乘以分式域中非零元素的范围内有意义。在这样的环上，无挠的有限生成模是若干理想的直和，因此是投射的[@steinitz1911]。对有限生成模$M$及其挠子模$T$，商模$M/T$无挠，因此是投射的；于是序列$0 \to T \to M \to M/T \to 0$由@thm:proj-equivalent分裂。所以当$M \neq T$时$M \cong T \oplus R^{n-1} \oplus J$。结构定理经过一处改动后仍然成立：自由部分$R^n$变成$R^{n-1} \oplus J$，而$J$的类成为一个新的不变量。

::: check chk:pidm-beyond
1. 求$r, s \in k[x, y]$，使二者不全为$0$，且满足$r \cdot x^2 + s \cdot (xy + y^2) = 0$。
2. $\mathbb{Z}[x]$中的理想$(2, x)$是自由模吗？它不可分解吗？
3. 证明$\mathbb{Z}[\tfrac12] = \{ a/2^n : a \in \mathbb{Z}, \ n \geq 0 \}$不能表示为循环群的直和。
:::
