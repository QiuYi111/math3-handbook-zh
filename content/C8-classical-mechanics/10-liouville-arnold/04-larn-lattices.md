---
title: 离散子群与环面
---

我们保持流形$Y$，场$X_i$，作用量$g^\tau$和点$x_0$在@sec:larn-action中的位置。两个向量$\tau$和$\sigma$在轨道映射$\Theta$下的像相同，当且仅当$\tau - \sigma$将$x_0$映射到自身。因此一切取决于集合
$$ \Gamma = \{\tau \in \mathbb{R}^n \mid g^\tau(x_0) = x_0\} . $$ {#eq:larn-stabilizer}

::: lemma lem:larn-stabilizer-discrete (稳定子是离散的)
$\Gamma$是$\mathbb{R}^n$的一个闭子群，它不依赖于点$x_0 \in Y$。它是离散的：以$0$为中心的一个球内，除了$0$之外不含$\Gamma$的任何元素。
:::

::: proof
首先，$0 \in \Gamma$。对于$\tau, \sigma \in \Gamma$，我们有$g^{\tau - \sigma}(x_0) = g^{-\sigma}(g^\tau(x_0)) = g^{-\sigma}(x_0) = x_0$。所以$\Gamma$是一个子群。它是闭的，因为它是连续映射$\Theta$下一点的逆像。设$y = g^\sigma(x_0)$为另一点；由@lem:larn-open-orbit可知每个点都具有这种形式。若$\tau \in \Gamma$，则$g^\tau(y) = g^\sigma(g^\tau(x_0)) = y$。由对称性，$x_0$和$y$的稳定子相等。最后，$\Theta$在以$0$为中心的某个球上是单射的，因为它是局部微分同胚。该球内没有$\tau \ne 0$满足$\Theta(\tau) = \Theta(0) = x_0$。
:::

::: lean lem:larn-stabilizer-discrete
:::

## $\mathbb{R}^n$的所有离散子群

::: proposition prop:larn-discrete-subgroups (离散子群)
设$\Gamma$是$\mathbb{R}^n$的一个离散子群。则存在线性无关的向量$v_1, \dots, v_d \in \Gamma$，满足$0 \le d \le n$。
$$ \Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_d . $$ {#eq:larn-lattice}
:::

::: lean prop:larn-discrete-subgroups
:::

我们称$v_1, \dots, v_d$为$\Gamma$的一个基。对于$d = 0$，这意味着$\Gamma = \{0\}$。如果$d = n$，那么$\Gamma$是$\mathbb{R}^n$中的一个格点。

::: proof
首先，有界集只包含$\Gamma$的有限多个元素。否则，某个由不同元素组成的无限序列就会收敛，而该序列各项之差会是$\Gamma \setminus \{0\}$的元素，且可以任意小。

我们对$n$进行归纳。对于$n = 0$，无需证明；对于$\Gamma = \{0\}$，我们取$d = 0$。否则，设$v_1$为$\Gamma \setminus \{0\}$中最短的向量，由第一步知它存在。于是$\Gamma \cap \mathbb{R}v_1 = \mathbb{Z}v_1$：若$cv_1 \in \Gamma$，就从中减去$mv_1$的某个整数倍$m$，使$\lvert c - m\rvert \le \frac12$。所得向量比$v_1$短，所以它是$0$。

设$\pi$是$\mathbb{R}^n$到补空间$v_1^\perp$上的正交投影，该补空间的维数为$n - 1$。我们断言群$\pi(\Gamma)$是离散的。设$w = \pi(\gamma) \ne 0$满足$\gamma \in \Gamma$。则$\gamma = w + cv_1$，减去$v_1$的一个倍数后得到$\lvert c\rvert \le \frac12$。仍有$\gamma \ne 0$属于$\Gamma$，所以
$$ \lvert v_1\rvert^2 \le \lvert\gamma\rvert^2 = \lvert w\rvert^2 + c^2\lvert v_1\rvert^2 \le \lvert w\rvert^2 + \tfrac14\lvert v_1\rvert^2 . $$ {#eq:larn-projection}
因此$\lvert w\rvert \ge \frac{\sqrt3}2\lvert v_1\rvert$对所有$w \ne 0$∈$\pi(\Gamma)$成立。这证明了该断言。

由归纳假设，$\pi(\Gamma)$有基$w_2, \dots, w_d$。选取$v_j \in \Gamma$满足$\pi(v_j) = w_j$。向量$v_1, \dots, v_d$线性无关，因为$w_2, \dots, w_d$线性无关且$\pi(v_1) = 0$。设$\gamma \in \Gamma$，则$\pi(\gamma) = \sum_{j \ge 2}m_jw_j$，其中$m_j$为整数。所以$\gamma - \sum_{j \ge 2}m_jv_j$属于$\Gamma \cap \mathbb{R}v_1 = \mathbb{Z}v_1$。
:::

投影这一步是证明的核心。沿一个不包含群中任何元素的方向投影离散群，其结果可能不再离散。对于$\Gamma = \mathbb{Z}^2$，沿$(\sqrt2, -1)$投影到第一轴得到$m_1 + m_2\sqrt2$，这些数在$\mathbb{R}$中稠密。这是由@prop:vff-kronecker得出的。

当$n = 1$时，该命题说明：$\mathbb{R}$的离散子群是$\mathbb{Z}v$。$\mathbb{R}$的其他每个子群都是稠密的。你在@exr:larn-lean中用Lean证明这一点。

两个晶格的基$v$和$v'$通过$v_j = \sum_iA_{ij}v'_i$关联，由一个整数矩阵$A$联系，该矩阵的逆也是一个整数矩阵。这些矩阵组成的群是$\mathrm{GL}_n(\mathbb{Z})$。它们是行列式为$\pm1$（@fig:larn-lattice）的整数矩阵。

::: figure fig:larn-lattice {fig=c8-larn-lattice width=0.95}
(a) $\mathbb{R}^2$中的一个晶格，基为$v_1 = (2, 0.4)$、$v_2 = (0.6, 1.6)$，以及$v_1$、$v_1 + v_2$。两个基本平行四边形面积相同，都是$2.96$。(b) 把基本平行四边形对边粘合得到的环面。边变成两条闭曲线。
:::

## 这个流形是环面与平面的乘积。

设 $T^d = (\mathbb{R}/2\pi\mathbb{Z})^d$，角度 $\varphi_1, \dots, \varphi_d$ 模 $2\pi$。

::: theorem thm:larn-tori (具有n个可交换场的流形)
设$Y$是维数为$n$的连通流形，其上有完备的可交换向量场$X_1, \dots, X_n$，且每点处它们线性无关。设$v_1, \dots, v_d$是$\Gamma$的基，并用$v_{d + 1}, \dots, v_n$把它扩充为$\mathbb{R}^n$的基。则
$$ \Psi(\varphi, y) = g^{\tau(\varphi, y)}(x_0) , \qquad \tau(\varphi, y) = \sum_{j \le d}\frac{\varphi_j}{2\pi}v_j + \sum_{j > d}y_jv_j , $$ {#eq:larn-psi}
是$T^d \times \mathbb{R}^{n - d}$到$Y$的良定义微分同胚。在坐标$(\varphi, y)$下，每个$X_i$的分量都是常数。$Y$紧致当且仅当$d = n$，此时$Y$与$T^n$微分同胚。
:::

::: proof
把$\varphi_j$改变$2\pi$，会使$\tau$改变$v_j \in \Gamma$，而像不变。所以$\Psi$是良定义的。设$\rho \colon \mathbb{R}^n \to T^d \times \mathbb{R}^{n - d}$是把前$d$个坐标对$2\pi$取模的映射，设$L$是$\mathbb{R}^n$上由$(\varphi, y) \mapsto \tau(\varphi, y)$给出的线性同构。则
$$ \Psi \circ \rho = \Theta \circ L . $$ {#eq:larn-psi-square}
这里$\rho$和$\Theta \circ L$都是局部微分同胚，所以$\Psi$是光滑的局部微分同胚。它是满射，因为$\Theta$是满射。它是单射：若$\Theta(L(z)) = \Theta(L(z'))$，则$L(z - z') \in \Gamma$。所以$L(z - z')$是$v_1, \dots, v_d$的整数线性组合，即$\rho(z) = \rho(z')$。双射的局部微分同胚是微分同胚。

由@eq:larn-orbit-map，$\mathbb{R}^n$上的向量场$e_i$在$X_i$下与$\Theta$是相关联系的。线性映射$L^{-1}$把$e_i$映成常向量场。若$d < n$，则因子$\mathbb{R}^{n - d}$不紧致，因此$Y$也不紧致。
:::

::: lean thm:larn-tori
:::

$\Psi$的光滑性依赖于$\Theta$是局部微分同胚。光滑双射不一定有光滑逆映射，如$s \mapsto s^3$所示。

::: example ex:larn-free-levels (在环面上的自由运动以及在空间中的自由运动)
对于$\mathbb{R}^n$中的自由粒子，等值集$p = \text{const}$满足$\Gamma = \{0\}$和$d = 0$。若粒子在环面$Q = T^n$上运动，积分$p_i$相同。但此时$\Gamma = 2\pi\mathbb{Z}^n$，等值集是环面。对于$Q = \mathbb{R} \times S^1$，得到$d = 1$，即圆柱面。
:::

::: check chk:larn-lattices
1. $\{m + n\sqrt2 \mid m, n \in \mathbb{Z}\}$是$\mathbb{R}$的一个离散子群吗？@prop:larn-discrete-subgroups对此有何说明？
2. 求由$(2, 0)$、$(0, 2)$和$(1, 1)$在$\mathbb{R}^2$中生成的群$\Gamma$的一个基。
3. 球面$S^2$是紧致的、连通的且维数为2。@thm:larn-tori对它上的场有什么说法？
:::
