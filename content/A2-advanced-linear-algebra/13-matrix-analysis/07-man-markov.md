---
title: 马尔可夫链混合有多快
---

兰兰证明了当$P$可对角化时，对于正规链有$P^k x \to q$。现在谱半径给出了每一个正规链的收敛速率，且无需对$P$作任何条件假设。如同A1所述，$P$是随机矩阵，其每一列都是概率向量，而$q$是稳态。我们记作$\mathbf{1} = (1, \dots, 1)$，因此有$\mathbf{1}^{\mathsf T} P = \mathbf{1}^{\mathsf T}$和$\mathbf{1}^{\mathsf T} q = 1$。

::: theorem thm:man-markov-rate (马尔可夫链的收敛速度) {lean="none: the proof needs the Perron-Frobenius theorem for primitive matrices and Gelfand's formula for the matrix Q, and it is long"}
设$P$是一个原始随机矩阵，其稳态为$q$。设$\gamma$是$P$除特征值$1$外其余特征值的最大模长，且当$n = 1$时，有$\gamma = 0$。那么$\gamma < 1$，并且当$Q = P - q \mathbf{1}^{\mathsf T}$时，
$$ P^k x - q = Q^k x, \qquad \lim_{k \to \infty} \lVert Q^k \rVert^{1/k} = \gamma , $$
对每一个概率向量$x$、每一个$k \ge 1$和每一种算子范数，都有$\lVert P^k x - q \rVert \le C_\varepsilon (\gamma + \varepsilon)^k$对每个$\varepsilon > 0$成立，其中$C_\varepsilon$为常数。
:::

::: proof
我们有$P q \mathbf{1}^{\mathsf T} = q \mathbf{1}^{\mathsf T}$和$q \mathbf{1}^{\mathsf T} P = q \mathbf{1}^{\mathsf T}$，以及$(q \mathbf{1}^{\mathsf T})^2 = q \mathbf{1}^{\mathsf T}$。所以$Q q \mathbf{1}^{\mathsf T} = 0$和$q \mathbf{1}^{\mathsf T} Q = 0$。在$P^k = (Q + q \mathbf{1}^{\mathsf T})^k$的展开式中，每一个混合乘积都是$0$，因此$P^k = Q^k + q \mathbf{1}^{\mathsf T}$，且$P^k x = Q^k x + q$。接下来，设$W$为满足$\mathbf{1}^{\mathsf T} v = 0$的$v$构成的子空间。则$\mathbb{C}^n$是$W$与$q$方向直线的直和。$P$和$Q$都把$W$映射到$W$中，且它们在$W$上相同，而$Pq = q$和$Qq = 0$。所以$Q$的特征值是$0$，而$P$在$W$上的特征值，就是$P$去掉一个$1$后的特征值。由@thm:man-perron-frobenius知，$\rho(P) = 1$是单特征值，其余特征值的模均小于1。所以$\rho(Q) = \gamma < 1$，而@thm:man-gelfand给出极限。
:::

数$1 - \gamma$是该链的谱间隙。由于$\gamma^k = e^{k \ln \gamma}$和$-\ln \gamma \ge 1 - \gamma$，当步数足够多时，每经过大约$1 / (1 - \gamma)$步，到$q$的距离就缩小为原来的$e$倍。间隙小意味着混合慢。

例如，考虑一个含$n$个状态的环上的懒惰随机游走。每一步它以概率$1/2$留在原地，以概率$1/4$移到两个相邻状态之一。所以$P = \frac12 I + \frac14 (C + C^{\mathsf T})$，其中$C$是$n$阶循环移位。$C$的特征值是$n$次单位根$\omega^j$，所以$P$的特征值是
$$ \frac{1 + \cos(2\pi j / n)}{2}, \qquad j = 0, 1, \dots, n - 1 . $$
这里$\gamma = (1 + \cos(2\pi/n))/2$，而间隙为$\sin^2(\pi / n) \approx \pi^2 / n^2$。环长增加一倍，需要的步数约为原来的四倍，如@fig:man-mixing所示。

::: figure fig:man-mixing {fig=a2-man-mixing width=0.95}
图中画出含8个状态和16个状态的环上懒惰随机游走的距离$\lVert P^k e_1 - q \rVert_1$，从状态1出发，每隔五步描一点，采用对数坐标。虚线为$1.2 \gamma^k$，其中对8个状态取$\gamma = 0.854$，对16个状态取$0.962$。在含16个状态的环上，游走达到相同距离所需的步数约为原来的四倍。
:::

如果没有惰性，偶环上的游走永远不会混合。当 $n$ 为偶数时，普通游走的特征值是 $\cos \pi = -1$，它的矩阵不可约但不本原，并且 $P^k e_1$ 在偶数状态与奇数状态之间交替。弗罗贝尼乌斯求出了所有这类矩阵的形式：模为 $r$ 的特征值是 $r$ 乘以某个阶数为 $h$ 的单位根，这就是图的周期 [@frobenius1912；@seneta2006，第 1 章]。 @exr:man-periodic 证明了其中一部分。由 @exr:man-steady-exists，不可约链仍有一个稳态，但 $P^k x$ 不一定收敛到它。P1 从概率的角度讲述马尔可夫链，D. Levin 和 Y. Peres 的著作 [@levin2017] 深入研究了混合时间。

::: check chk:man-markov
1. 链$P = \begin{bmatrix} 0.9 & 0.2 \\ 0.1 & 0.8 \end{bmatrix}$从$x$出发。经过多少步后，$\lVert P^k x - q \rVert$不超过$\lVert x - q \rVert$的$10^{-6}$倍？
2. 求含4个状态的环上懒惰随机游走的$\gamma$。
3. 为什么含4个状态的环上的普通游走不收敛？
:::
