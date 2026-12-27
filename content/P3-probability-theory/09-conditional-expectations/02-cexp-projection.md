---
title: 投影法证明存在性
---

N6 由 Radon–Nikodym 定理得到$\mathbb{E}[X \mid \mathcal{G}]$。对具有有限二阶矩的变量，有一种更短的方法，也解释了“最佳猜测”这个名字：把$X$投影到由信息决定的变量上。然后用单调极限可得到每个可积的$X$。

## 已知变量的空间

设$L^2 = L^2(\Omega, \mathcal{F}, \mathbb{P})$，内积为$\langle X, Z \rangle = \mathbb{E}[XZ]$。由 Riesz–Fischer 定理（N6，@thm:lsp-riesz-fischer），它是希尔伯特空间。设$L^2(\mathcal{G})$是$L^2$中包含一个$\mathcal{G}$-可测变量的等价类的集合。它是子空间，而且是闭的。设$Z_n \in L^2(\mathcal{G})$是$\mathcal{G}$-可测的，并在$L^2$中收敛于$Z$。则$Z_n \to Z$依概率收敛，且存在子列几乎必然收敛（@prop:pexp-subsequence）。变量$Z' = \limsup_k Z_{n_k}$，在取无穷值处设为$0$，是$\mathcal{G}$-可测的，并几乎必然等于$Z$。因此$Z$所在的等价类属于$L^2(\mathcal{G})$。

在开头的例子中，$L^2(\mathcal{G}_k)$是$2^k$个二进区间上的阶梯函数空间，维数为$2^k$。每个区间上的平均值就是在这个空间上的正交投影。P1 在@fig:ce-projection中为$\sigma(Z)$画过同样的图。

::: theorem thm:cexp-l2-projection (条件期望作为投影)
设$X \in L^2$，设$Y$是$X$在$L^2(\mathcal{G})$上的正交投影。则$Y$是$\mathbb{E}[X \mid \mathcal{G}]$的一个版本。
:::

::: proof
由投影定理（N6，@thm:lsp-projection，第3部分），$Y \in L^2(\mathcal{G})$，所以可以取$Y$为$\mathcal{G}$-可测，且$X - Y$与$L^2(\mathcal{G})$正交。对$G \in \mathcal{G}$，示性函数$\mathbf{1}_G$属于$L^2(\mathcal{G})$，所以$\mathbb{E}[(X - Y) \mathbf{1}_G] = 0$，即@eq:cexp-defining。最后$Y \in L^2 \subseteq L^1$，因为$\mathbb{E}\lvert Y \rvert \le (\mathbb{E}[Y^2])^{1/2}$。
:::

投影定理还说明$Y$是$L^2(\mathcal{G})$中离$X$最近的点。用猜测的语言来说：

::: proposition prop:cexp-best-predictor (均方意义下的最佳猜测)
设$X \in L^2$。对每个满足$\mathbb{E}[Z^2] < \infty$的$\mathcal{G}$-可测$Z$，
$$ \mathbb{E}\big[(X - Z)^2\big] = \mathbb{E}\big[(X - \mathbb{E}[X \mid \mathcal{G}])^2\big] + \mathbb{E}\big[(\mathbb{E}[X \mid \mathcal{G}] - Z)^2\big] . $$
所以$\mathbb{E}[X \mid \mathcal{G}]$在所有这样的$Z$中具有最小的均方误差，且几乎处处唯一。
:::

::: proof
设$Y = \mathbb{E}[X \mid \mathcal{G}]$。则$X - Y$与$Y - Z \in L^2(\mathcal{G})$正交，而这个公式是$X - Z = (X - Y) + (Y - Z)$的勾股定理。最后一项为$0$当且仅当$Z = Y$几乎必然成立。
:::

对于$\mathcal{G} = \sigma(W)$，这就是 P1，@thm:best-predictor。开头的表格给出了σ-代数$\mathcal{G}_k$下的最小误差。随着$\mathcal{G}_k$增大，$L^2(\mathcal{G}_k)$增大，所以误差只能减小。

## 可积变量

::: theorem thm:cexp-existence-l1 (可积变量的存在性)
设$X$可积。则$\mathbb{E}[X \mid \mathcal{G}]$存在。若$X \ge 0$，则$\mathbb{E}[X \mid \mathcal{G}] \ge 0$几乎必然成立。
:::

::: proof
先设$X \in L^2$且$X \ge 0$，令$Y$为投影。集合$G = \{Y < 0\}$属于$\mathcal{G}$，且$\mathbb{E}[Y \mathbf{1}_G] = \mathbb{E}[X \mathbf{1}_G] \ge 0$。若某变量在$G$上为负，则它在$G$上的积分为负，除非$\mathbb{P}(G) = 0$。因此$Y \ge 0$几乎必然成立。用于差值可得投影保持序：若在$L^2$中$X \le X'$，则$Y \le Y'$几乎必然成立。

接下来设$X \ge 0$可积。变量$X_n = \min(X, n)$有界，所以属于$L^2$，并且递增趋于$X$。设$Y_n$是它们的投影。由第一步，在某个零测集$N$外有$0 \le Y_1 \le Y_2 \le \cdots$。令$Y = \lim_n Y_n$在$N$外成立，而在$N$上令$Y = 0$。由于$N \in \mathcal{G}$，变量$Y$是$\mathcal{G}$-可测的。对$G \in \mathcal{G}$，两次应用单调收敛定理（N6，@thm:mct-monotone）得
$$ \mathbb{E}[Y \mathbf{1}_G] = \lim_n \mathbb{E}[Y_n \mathbf{1}_G] = \lim_n \mathbb{E}[X_n \mathbf{1}_G] = \mathbb{E}[X \mathbf{1}_G] . $$
由$G = \Omega$可知$\mathbb{E}[Y] = \mathbb{E}[X] < \infty$成立。因此$Y$是可积的，而$Y$是$\mathbb{E}[X \mid \mathcal{G}]$的一个版本。

对于一般的可积 $X$，写出 $X = X^+ - X^-$ 并写出 $Y = \mathbb{E}[X^+ \mid \mathcal{G}] - \mathbb{E}[X^- \mid \mathcal{G}]$。两项都满足 @eq:cexp-defining，因此它们的差也满足。
:::

这个证明只用到投影定理和单调极限。它是概率情形下N6（@thm:radn-conditional-exists）的第二个证明，也是P1（@thm:conditional-expectation-exists）的证明。约翰·冯·诺依曼反向进行了这一论证，并由$L^2$中的一个投影得到拉东-尼科迪姆定理。

::: check chk:cexp-projection
1. 设$\mathcal{G}$由事件$A$生成，且$0 < \mathbb{P}(A) < 1$。求$L^2(\mathcal{G})$的一个正交归一基，并写出$X$在这个基下的投影。
2. 用@prop:cexp-best-predictor证明：对$X \in L^2$，成立$\mathbb{E}\big[\mathbb{E}[X \mid \mathcal{G}]^2\big] \le \mathbb{E}[X^2]$。
3. 在@thm:cexp-existence-l1的证明中，为什么$N$在$\mathcal{G}$中是零测集？
:::
