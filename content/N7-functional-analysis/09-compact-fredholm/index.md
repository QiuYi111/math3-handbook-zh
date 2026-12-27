---
title: \"紧算子与弗雷德霍姆二择一\"
---

N3 求解了积分方程
$$ f(x) - \lambda \int_0^1 x y \, f(y) \, dy = 1 \qquad (0 \le x \le 1) $$
在@ex:cmap-fredholm中。对每一个$\lambda \ne 3$，它都有一个连续解，$f(x) = 1 + 3 \lambda x / (2 (3 - \lambda))$。Neumann级数仅在$|\lambda| < 3$时能找到该解。@fig:fred-opening展示了值$f(1)$随$\lambda$的变化情况。它在$\lambda = 3$处有极点，在其他所有点均为有限值。在$\lambda = 3$处，方程无解。

::: figure fig:fred-opening {fig=n7-fred-opening width=0.95}
解的值$f(1) = 1 + 3 \lambda / (2 (3 - \lambda))$相对于$\lambda$。阴影区域是区间$|\lambda| < 3$，在此区间内Neumann级数收敛。解存在于该区间的两侧，仅排除点$\lambda = 3$。
:::

线性方程组若是平方的，其行为也相同：要么对每一个右端项都有唯一解，要么齐次方程组有非零解。弗雷德霍姆于1903年证明，具有连续核的积分方程满足这一规律。里斯于1918年找到了原因：积分算子是紧算子。本章证明了每个在巴拿赫空间上的紧算子都满足这一规律，描述了紧算子的谱，并通过弗雷德霍姆算子的指数来计算方程的缺陷。紧性还给出了非线性映射的不动点，由萨乌德尔定理保证。

## 目标

学完本章后，你可以：

- 解秩有限的积分方程，并判断在哪些$\lambda$下它们有解；
- 判断一个算子是否是紧算子，是否具有有限秩近似，序列或弱收敛；
- 证明紧算子具有紧的巴拿赫空间对偶算子。
- 证明$z - T$对紧算子$T$和$z \ne 0$的瑞斯理论，以及弗雷德霍姆选言定理；
- 求一个紧算子的谱，并对一个积分算子进行数值计算。
- 计算Fredholm算子的指标，并利用其在紧扰动下的稳定性；
- 证明萨乌德尔不动点定理，并利用该定理求解非线性积分方程和微分方程。

## 先决条件

从N3部分你需要紧算子（@def:asc-compact-operator、@thm:asc-integral-operator、@prop:asc-compact-limit）以及阿斯科利-阿扎拉定理（@thm:asc-arzela-ascoli）。你还需要里斯引理（@thm:nsp-riesz-lemma、@cor:nsp-compact-ball）和布劳威尔不动点定理（@thm:cmap-brouwer）。从本书中你需要第三章的算子$V$、$K$、$S$、$S^*$和$M$，以及第四章和第五章中的伴随算子与补子空间（@prop:hahn-distance、@prop:hahn-finite-complemented、@thm:omap-bounded-inverse）。你还需要第七章的弱收敛，以及第八章的伴随算子和谱（@def:sptr-banach-adjoint、@def:sptr-spectrum）。

标量场$\mathbb{K}$是$\mathbb{R}$或$\mathbb{C}$。第9.6节考虑复标量场，正如第8章对谱所做的一样。对于复标量场，我们使用的第4章结果成立是因为@thm:hahn-complex。在本章中，$X$和$Y$是巴拿赫空间，$T$是紧算子，$T'$是它的巴拿赫空间伴随算子。字母$A$表示核为$x y$的算子，$K$是弦的算子，其核为$\min(x, y) - x y$。
