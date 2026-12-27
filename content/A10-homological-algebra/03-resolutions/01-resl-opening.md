---
title: 一个模，三个环
---

## 生成元、关系等

**在$\mathbb{Z}$上。** 群$\mathbb{Z}/2$有一个生成元，它的关系是$2$的倍数。没有其他关系，所以我们得到正合序列
$$ 0 \to \mathbb{Z} \xrightarrow{\ 2\ } \mathbb{Z} \to \mathbb{Z}/2 \to 0 . $$ {#eq:resl-over-z}

**在$\mathbb{Z}/4$上。** 生成元的关系是$\{0, 2\}$，生成元为$2$。$2$的关系仍是$\{0, 2\}$，因为$2 \cdot 2 = 0$。这个步骤会永远循环：
$$ \cdots \to \mathbb{Z}/4 \xrightarrow{\ 2\ } \mathbb{Z}/4 \xrightarrow{\ 2\ } \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0 . $$ {#eq:resl-over-z4}

**在$R = \mathbb{Z}[C_2]$上。** 设$g$是有两个元素的群$C_2$的生成元。环$R$的元素是$u + vg$，其中$u, v \in \mathbb{Z}$，且$g^2 = 1$。它作用在$\mathbb{Z}/2$上，$g$作为恒等映射。生成元的关系是满足$u + v$为偶数的$u + vg$，它们有两个生成元$2$和$1 - g$。对于$n \geq 1$，我们取$P_0 = R$和$P_n = R^2$，其中
$$ d_1(a, b) = 2a + (1 - g)b, \qquad d_n(a, b) = \bigl(-(1 \mp g)a,\ 2a + (1 \pm g)b\bigr) \quad (n \geq 2) . $$ {#eq:resl-over-zc2}
当$n$为偶数时取上面的符号，当$n$为奇数时取下面的符号。则$d_1d_2 = 0$且$d_{n}d_{n+1} = 0$，因为$(1 - g)(1 + g) = 1 - g^2 = 0$。

::: proposition prop:resl-three-rings (第三行正合) {lean="none: the proof is long and is left to a later pass"}
序列$\cdots \to P_2 \to P_1 \to P_0 \to \mathbb{Z}/2 \to 0$连同映射@eq:resl-over-zc2正合。
:::

::: proof
在$R$上乘以$1 - g$的核是$(1 + g)R$，乘以$1 + g$的核是$(1 - g)R$。两者都由$(1 \mp g)(u + vg) = (u \mp v) \mp (u \mp v)g$推出。设$\varepsilon\colon R \to \mathbb{Z}$是满足$\varepsilon(g) = 1$的环映射，它的核也是$(1 - g)R$。$2$和$1 - g$的像生成由满足$u + v$为偶数的$u + vg$构成的理想，所以序列在$P_0$处正合。

设 $2a + (1 - g)b = 0$。则 $2\varepsilon(a) = 0$，所以 $a = -(1 - g)a'$对某个 $a'$成立。因此 $(1 - g)(b - 2a') = 0$且 $b - 2a' = (1 + g)b'$。所以 $(a, b) = d_2(a', b')$。

设$n \geq 2$和$d_n(a, b) = 0$。则$(1 \mp g)a = 0$，所以$a = -(1 \pm g)a'$，且$(1 \pm g)(b - 2a') = 0$。所以$b - 2a' = (1 \mp g)b'$，且$(a, b) = d_{n+1}(a', b')$。
:::

## 另一个人的做法

第二人描述由两个生成元给出的$\mathbb{Z}/2$在$\mathbb{Z}$上的映射，两个生成元都等于$1$。映射$\mathbb{Z}^2 \to \mathbb{Z}/2$在模$2$下为$(u, v) \mapsto u + v$。它的核的基是$(1, 1), (1, -1)$，所以这一描述为
$$ 0 \to \mathbb{Z}^2 \xrightarrow{\ \left(\begin{smallmatrix} 1 & 1 \\ 1 & -1 \end{smallmatrix}\right)\ } \mathbb{Z}^2 \to \mathbb{Z}/2 \to 0 . $$ {#eq:resl-second-person}
秩和映射都与@eq:resl-over-z的秩和映射不同。但如果去掉$\mathbb{Z}/2$，并把两个复形都与$\mathbb{Z}/2$作张量积，那么第一个映射在$\mathbb{Z}/2$上变为$0$，第二个映射则成为$(\mathbb{Z}/2)^2$上秩为$1$的矩阵。于是两个复形在这两个次数处具有相同的上同调$\mathbb{Z}/2$。把$- \otimes \mathbb{Z}/2$换成任何一个加法函子，结论同样成立，因为两个复形是同伦等价的（@sec:resl-comparison）。由此还可推知，不能用有限行替换@fig:resl-three-rings的第二行和第三行（@ex:resl-infinite）。

::: check chk:resl-opening
1. 把不含$\mathbb{Z}/2$项的@eq:resl-over-z4，与$\mathbb{Z}/2$在$\mathbb{Z}/4$上作张量积。上同调是什么？
2. 验证$d_2d_3 = 0$在@eq:resl-over-zc2中的正确性。
3. 现在第二人取三个生成元，都等于$1$。秩是多少？
:::
