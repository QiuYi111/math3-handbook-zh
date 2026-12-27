---
title: 圈积
---

取$n$个群$G$的副本，让一个置换群$H$重排这些副本。所得结果是一个有正规子群$G^n$的半直积，称为圈积（wreath product）。它描述各维立方体的对称性、魔方的位置状态，以及对称群的Sylow子群。

## 定义

设$G$为群，$H$是$S_n$的子群。用$G^n = G \times \dots \times G$表示$n$个$G$的直积，其元素记为$g = (g_1, \dots, g_n)$。对$\sigma \in H$，令$\varphi_\sigma$按$\sigma$移动坐标：
$$ \varphi_\sigma(g_1, \dots, g_n) = (g_{\sigma^{-1}(1)}, \dots, g_{\sigma^{-1}(n)}) . $$ {#eq:sdp-shuffle}
位置$i$上的分量移到位置$\sigma(i)$。映射$\varphi_\sigma$是$G^n$的自同构，因为$G^n$中的乘积是逐坐标进行的。对$\sigma, \tau \in H$，$\varphi_\sigma(\varphi_\tau(g))$在位置$i$上的分量就是$\varphi_\tau(g)$在位置$\sigma^{-1}(i)$上的分量，即$g_{\tau^{-1}(\sigma^{-1}(i))} = g_{(\sigma\tau)^{-1}(i)}$。所以$\varphi_\sigma \circ \varphi_\tau = \varphi_{\sigma\tau}$，且$\varphi$是从$H$到$\operatorname{Aut}(G^n)$的同态。

::: definition def:sdp-wreath (圈积)
设$G$为群，$H \leq S_n$。群$G$关于$H$的**圈积**是半直积
$$ G \wr H = G^n \rtimes_\varphi H , $$
其中$\varphi$由@eq:sdp-shuffle给出。
:::

由@thm:sdp-semidirect-group，$G \wr H$是阶为$|G|^n \, |H|$的群，$G^n$是正规子群，其补群为$H$。它的乘积为
$$ (g, \sigma)(g', \tau) = (g \, \varphi_\sigma(g'), \ \sigma\tau) . $$
把$(g, \sigma)$看成操作步骤：先按$\sigma$移动$n$个副本，再用$g_i$作用在位置$i$上的副本。若$G$作用在集合$X$上，则$G \wr H$以这种方式作用在$n$个$X$的副本上。在@exr:sdp-wreath-action中可验证这条规则给出一个作用。

## 带符号的排列

符号置换矩阵是一个$n \times n$矩阵，每行每列恰有一个元素为$\pm 1$，其余元素为$0$。这样的矩阵将每个单位向量$e_i$映到$\pm e_j$。符号置换矩阵构成一个群$B_n$，称为**超八面体群**。对$n = 2$共有8个，如图@fig:sdp-signed-permutations所示。

::: figure fig:sdp-signed-permutations {fig=a3-sdp-signed-permutations width=0.95}
$n = 2$的八个符号置换矩阵，分别用$e_1$（实线）和$e_2$（虚线）的像表示。第一行保持坐标轴并改变符号；第二行交换坐标轴。它们是正方形的8个对称。
:::

::: proposition prop:sdp-hyperoctahedral-order (立方体的对称性)
设$C = [-1, 1]^n$为$\mathbb{R}^n$中的立方体。
1. 正交矩阵$A$满足$A(C) = C$当且仅当$A \in B_n$。
2. $B_n \cong \mathbb{Z}/2 \wr S_n$，所以 $|B_n| = 2^n \, n!$。
:::

::: proof
1. 符号置换矩阵重新排列向量的坐标，并改变其中一些坐标的符号。因此它是正交的，并把$C$映到$C$。反过来，设$A$是正交矩阵且$A(C) = C$，并设$a = A e_i$是$A$的一列。由于$A^{-1} = A^{\mathsf{T}}$也把$C$映到$C$，对每个$x \in C$都有
$$ |\langle a, x \rangle| = |\langle e_i, A^{\mathsf{T}} x \rangle| \leq 1 . $$
取$x$与$x_j = 1$当$a_j \geq 0$，取$x_j = -1$与$a_j < 0$当$\langle a, x \rangle = \sum_j |a_j| \leq 1$。然后$|a_j| \leq 1$。因此每个$a_j^2 \leq |a_j|$，故
$$ 1 = \sum_j a_j^2 \leq \sum_j |a_j| \leq 1 . $$
各步都取等号，所以对每个$j$有$a_j^2 = |a_j|$，且每个$a_j$等于$0$或$\pm 1$。这种形式的单位向量是$\pm e_j$。所以$A$的每一列都是某个$\pm e_j$，其中$j$；又因$A$可逆，各列互不相同。因此$A \in B_n$。
2. 设$N$为对角元素是$\pm 1$的对角矩阵构成的群，它同构于$(\mathbb{Z}/2)^n$；设$P$为置换矩阵$P_\sigma e_i = e_{\sigma(i)}$构成的群，它同构于$S_n$。$B_n$中的矩阵可按唯一方式写成$D P_\sigma$：$\sigma$记录$\pm 1$所在的位置，$D$记录它们的符号。所以$B_n = NP$且$N \cap P = \{I\}$。对$D = \operatorname{diag}(d_1, \dots, d_n)$，
$$ P_\sigma D P_\sigma^{-1} e_{\sigma(i)} = P_\sigma D e_i = d_i \, e_{\sigma(i)} , $$
所以$P_\sigma D P_\sigma^{-1}$是对角矩阵，位置$j$上的元素为$d_{\sigma^{-1}(j)}$。因此$N$是$B_n$的正规子群，用$P_\sigma$共轭就是重排@eq:sdp-shuffle。由@thm:sdp-internal-semidirect，$B_n \cong (\mathbb{Z}/2)^n \rtimes_\varphi S_n = \mathbb{Z}/2 \wr S_n$。
:::

对$n = 2$得到$|B_2| = 8$，$B_2$是正方形的二面体群$D_4$。对$n = 3$得到立方体的48个对称，包括旋转和反射。旋转是$B_3$中行列式为1的24个矩阵。超八面体群的名字来自交叉多面体，即点$\pm e_i$的凸包，它与立方体有相同的对称；对$n = 3$，它就是正八面体。

软件包`products`中的测试`TestHyperoctahedral`把$B_n$的元素写成$2n$个点$\pm e_i$的置换。它把生成元$(e_i\ e_{i+1})(-e_i\ -e_{i+1})$（对$i < n$）和符号改变$(e_1\ -e_1)$传给@sec:alt-schreier-sims的 Schreier-Sims 程序。对$n \leq 6$，它求出阶$2^n n! = 2 \cdot 4 \cdot 6 \cdots 2n$。

## 对称群的Sylow子群

群$S_4$的阶是$24 = 2^3 \cdot 3$，所以它的 Sylow 2-子群的阶为8。把$\{1, 2, 3, 4\}$分成两对$\{1, 2\}$和$\{3, 4\}$。保持这对划分的置换由$(1\ 2)$和$(3\ 4)$（在对内作用）以及$(1\ 3)(2\ 4)$（交换两对）生成。它们构成群
$$ \langle (1\ 2), (3\ 4) \rangle \rtimes \langle (1\ 3)(2\ 4) \rangle \cong \mathbb{Z}/2 \wr \mathbb{Z}/2 , $$
它用$\mathbb{Z}/2 = S_2$作用于两个位置。它的阶是$2^2 \cdot 2 = 8$，所以它是$S_4$的一个 Sylow 2-子群，且同构于$B_2 \cong D_4$。按沿正方形的顺序给四个顶点标上$1, 3, 2, 4$：正方形的对称恰好就是这8个置换。

同样的想法适用于$S_{p^2}$。把$p^2$个点分成$p$块，每块$p$个点。块内的$p$-循环和块之间的$p$-循环生成$\mathbb{Z}/p \wr \mathbb{Z}/p$，其阶为$p^p \cdot p = p^{p+1}$。整除$(p^2)!$的$p$的最大幂是$p^{p+1}$，因为在$1, \dots, p^2$中有$p$个$p$的倍数，其中一个是$p^2$。所以$\mathbb{Z}/p \wr \mathbb{Z}/p$是$S_{p^2}$的 Sylow$p$-子群。Kaloujnine@kaloujnine1948以同样方式把$S_{p^k}$的 Sylow$p$-子群描述为迭代圈积。@exr:sdp-sylow-symmetric考察$S_9$，@exr:sdp-sylow-iterated考察$S_{p^k}$。

## 魔方

在@sec:alt-puzzles中，魔方的转动置换8个角块和12个棱块，并让它们在原地翻转。用一个四元组记录一个状态：角块取其置换$\sigma \in S_8$和新位置上的扭转$t \in (\mathbb{Z}/3)^8$，棱块取其置换$\tau \in S_{12}$和翻转$f \in (\mathbb{Z}/2)^{12}$。适当为每个小块和每个位置选定参考面后，连续转动对应这些数据的乘法，与圈积@joyner2008中一样。所以魔方群$G$是
$$ W = (\mathbb{Z}/3 \wr S_8) \times (\mathbb{Z}/2 \wr S_{12}) , \qquad |W| = 3^8 \, 8! \cdot 2^{12} \, 12! . $$
这里不检验参考面的选取。@fig:sdp-rubik-twists以示出的一种选法展示了两次转动的角块扭转。顶层转动不扭转任何角块，前面转动把四个前角块各扭转$1, 2, 1, 2$个三分之一圈。

::: figure fig:sdp-rubik-twists {fig=a3-sdp-rubik-twists width=0.8}
转面四分之一圈引起的角块扭转。左图：顶层转动，每个角块的扭转为$0$。右图：前面转动，四个前角块的扭转为$1, 2, 1, 2$，从左上角起顺时针读取。它们的和是$6$，能被3整除。
:::

圈积解释了@sec:alt-puzzles的三个不变量。映射$(t, \sigma) \mapsto t_1 + \dots + t_8$是从$\mathbb{Z}/3 \wr S_8$到$\mathbb{Z}/3$的同态。在乘积$(t, \sigma)(t', \sigma') = (t + \varphi_\sigma(t'), \sigma\sigma')$中，重排$\varphi_\sigma$只移动$t'$的分量。所以各分量之和是$t$与$t'$各自之和的和。同样，翻转之和是从$\mathbb{Z}/2 \wr S_{12}$到$\mathbb{Z}/2$的同态。再加上$\sigma$与$\tau$的符号，得到同态
$$ \Theta \colon W \to \mathbb{Z}/3 \times \mathbb{Z}/2 \times \{\pm 1\}, \qquad \Theta(t, \sigma, f, \tau) = \Big(\sum_i t_i, \ \sum_j f_j, \ \operatorname{sgn} \sigma \operatorname{sgn} \tau\Big) . $$
它是满射的，因为一次单独扭转、一次单独翻转和一次交换两个角块分别得到三个因子。由第一同构定理（@thm:hom-first-isomorphism），其核$K$在$W$中的指数为12。三个不变量正说明$\Theta$在六个面的转动上是平凡的，所以$G \leq K$。在@sec:alt-schreier-sims中，计算机求得$|G| = |W|/12 = |K|$。因此$G = K$。魔方的一个状态可以达到，当且仅当扭转之和模3为$0$，翻转之和模2为$0$，且两个置换符号相同。群$W$是把魔方拆开再装回去得到的状态群，所以其中只有1/12能靠转面复原。

::: check chk:sdp-wreath
1. $S_3 \wr S_2$的阶是多少？$\mathbb{Z}/3 \wr S_8$的阶是多少？
2. 在$B_2$中，哪个符号置换矩阵表示正方形旋转四分之一圈，哪个表示关于直线$y = x$的反射？
3. 在$\mathbb{Z}/2 \wr S_3$中，计算$\big((1, 0, 0), (1\ 2\ 3)\big)\big((1, 1, 0), e\big)$。
:::
