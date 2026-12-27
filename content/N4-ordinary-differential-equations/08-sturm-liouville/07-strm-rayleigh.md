---
title: 瑞利商
---

对对称矩阵，由@thm:rayleigh可知，最小特征值是瑞利商的最小值。瑞利在他的声学著作中，用同样的思想处理了弦和板的问题。猜一个最低模态的形状，就得到它频率的上界；猜得好，上界就好。本节证明斯图姆-刘维尔问题的这一原理，并用它比较系数不同的问题。

## 商

在狄利克雷条件$y(a) = y(b) = 0$下，若函数在$[a, b]$上连续、分段属于$C^1$、不恒为$0$，且在$a$和$b$处为零，则称它为可容许的。它的瑞利商为
$$ R[y] = \frac{\displaystyle \int_a^b \big( p \, y'^2 + q \, y^2 \big) \, dt}{\displaystyle \int_a^b w \, y^2 \, dt} . $$ {#eq:strm-rayleigh}
对特征值$\lambda$对应的特征函数$\varphi$，分部积分得$\int (p \varphi'^2 + q \varphi^2) \, dt = \int \varphi \, L \varphi \, dt = \lambda \int w \varphi^2 \, dt$，因为边界项$p \varphi' \varphi$在两端都为零。所以$R[\varphi] = \lambda$。分子是形状为$y$的弦的能量；分母是它在模态中的动能，只差一个因子$\omega^2$。可容许的$y$不必有二阶导数：图中的折线@fig:strm-expansion就是可容许的。

::: theorem thm:strm-rayleigh (瑞利原理)
考虑一个正则斯图姆-刘维尔问题。

1. 在狄利克雷条件下，$R[y] \ge \lambda_1$对每一个可容许的$y$成立，且仅当为第一特征函数的倍数时取等号$\varphi_1$。
2. 对于任意条件@eq:strm-conditions，设$y \ne 0$属于类$C^2$，满足条件且满足$\langle y, \varphi_j \rangle_w = 0$对$j < k$。则$\int_a^b y \, L y \, dt \ge \lambda_k \| y \|_w^2$成立，等号当且仅当为$\varphi_k$的倍数时取得。
:::

::: proof
第一部分：由@thm:strm-oscillation可知，$\varphi_1$在$(a, b)$内没有零点，所以可在那里取$\varphi_1 > 0$。它在$a$和$b$处的零点都是单零点，因此对可容许的$y$，商$v = y / \varphi_1$在两端附近有界，并且在$(a, b)$上连续、分段$C^1$。取$y = \varphi_1 v$得$p y'^2 = p \varphi_1'^2 v^2 + 2 p \varphi_1 \varphi_1' v v' + p \varphi_1^2 v'^2$，而方程$(p \varphi_1')' = (q - \lambda_1 w) \varphi_1$给出
$$ \big( p \varphi_1 \varphi_1' v^2 \big)' = (q - \lambda_1 w) \, y^2 + p \varphi_1'^2 v^2 + 2 p \varphi_1 \varphi_1' v v' . $$
合起来，
$$ p y'^2 + q y^2 = \lambda_1 w y^2 + p \varphi_1^2 v'^2 + \big( p \varphi_1 \varphi_1' v^2 \big)' . $$
在$[a + \delta, b - \delta]$上积分。最后一项给出两端的值；当$\delta \to 0$时，它们趋于$0$，因为在那里$\varphi_1 \to 0$，而$v$和$\varphi_1'$保持有界。在$y$的角点处，函数$v$连续，所以各段的贡献相互抵消。因此
$$ \int_a^b \big( p y'^2 + q y^2 \big) \, dt = \lambda_1 \int_a^b w y^2 \, dt + \int_a^b p \, \varphi_1^2 \, v'^2 \, dt \ge \lambda_1 \int_a^b w y^2 \, dt , $$
等号恰好当每一段上$v' = 0$时成立，也就是当$y$是$\varphi_1$的倍数时。

第二部分：令$c_j = \langle y, \varphi_j \rangle_w$，并令$d_j = \langle L y / w, \varphi_j \rangle_w = \int \varphi_j \, L y \, dt$。由@prop:strm-lagrange得$d_j = \int y \, L \varphi_j \, dt = \lambda_j c_j$。把@thm:strm-expansion的帕塞瓦尔恒等式用于$y + L y / w$和$y - L y / w$，再相减，得到
$$ \int_a^b y \, L y \, dt = \langle y, L y / w \rangle_w = \sum_j c_j d_j = \sum_{j \ge k} \lambda_j c_j^2 \ge \lambda_k \sum_{j \ge k} c_j^2 = \lambda_k \| y \|_w^2 . $$
等号恰好当对所有满足$\lambda_j > \lambda_k$的$j$，都有$c_j = 0$时成立，也就是当$y = c_k \varphi_k$时。
:::

除狄利克雷条件以外，分部积分的边界项不为零。结合$p(a) y'(a) = \cot\alpha \, y(a)$和$p(b) y'(b) = \cot\beta \, y(b)$得
$$ \int_a^b y \, L y \, dt = \int_a^b \big( p y'^2 + q y^2 \big) \, dt + \cot\alpha \, y(a)^2 - \cot\beta \, y(b)^2 , $$
当$\alpha = 0$或$\beta = \pi$时，省略相应的一项。诺伊曼条件完全不产生边界项。定理第二部分就是用这个左边的形式写的，所以在这些条件下，商的分子包含两个边界项。

## 用试探函数求上界

第一部分把每个可容许函数变成$\lambda_1$的一个上界。对@ex:strm-euler的弦，已知$\lambda_1 = 20.7923$，均匀弦的形状$\sin \pi t$给出$R[\sin \pi t] = 21.2242$，而抛物线$t (1 - t)$给出
$$ R[t (1 - t)] = \frac{\int_0^1 (1 - 2t)^2 \, dt}{\int_0^1 t^2 (1 - t)^2 (1 + t)^{-2} \, dt} = \frac{1/3}{0.015567} = 21.4126 . $$
密度在左端较大，所以最低模态的最大值在中点左侧，位于$t = 0.45$。@fig:strm-rayleigh中画出了族$y_c = t (1 - t)(1 + c t)$的商，这族函数能移动最大值的位置。它的最小值是$20.976$，在$c = -0.35$处取得，与$\lambda_1$相差不到$0.9$%。特征值的误差比形状的误差小得多。在$\varphi_1$附近，商的变化只是函数变化的平方，就像对称矩阵的情形。

::: figure fig:strm-rayleigh {fig=n4-strm-rayleigh width=1.0}
对$-y'' = \lambda y / (1 + t)^2$的弦，在$y(0) = y(1) = 0$下，$y_c = t(1 - t)(1 + ct)$的瑞利商$R[y_c]$，其中$-0.84 \le c \le 0.66$（实线），以及第一特征值$\lambda_1 = 20.792$（虚线）。每个值都在$\lambda_1$以上。在$c = -0.35$处的最小值$20.976$比它高不到$1$%，且$R[y_0] = 21.413$。
:::

下界需要另一个论证。这里$w \le 1$，所以对每个可容许的$y$，$R[y] \ge \int y'^2 / \int y^2 \ge \pi^2$。这是因为在$[0, 1]$上，均匀弦$-y'' = \lambda y$的第一部分给出了这个结果。因此$9.87 \le \lambda_1 \le 20.98$。同样，由$w \ge \frac14$得$\lambda_1 \le 4 \pi^2$。

## 特征值的比较

上一段中的界是一条一般规则的特例。如果$[a, b]$上两个狄利克雷条件问题的系数满足$p \le \tilde p$、$q \le \tilde q$和$w \ge \tilde w$，那么对每个可容许的$y$，$R[y] \le \tilde R[y]$，由第一部分得$\lambda_1 \le \tilde\lambda_1$。所以弦越硬、恢复力越强或弦越轻，最低音就越高。由柯朗的极小极大原理[@courant1920]，这条规则对所有特征值都成立：
$$ \lambda_k = \min_{E} \ \max \big\{ R[y] : y \in E , \ y \ne 0 \big\} , $$ {#eq:strm-minmax}
其中$E$遍历在$a$和$b$处为零的连续、分段$C^1$函数空间中所有$k$维子空间。这是@exr:sym-courant-fischer在算子上的形式，不需要知道特征函数。由此，对所有$k$有$\lambda_k \le \tilde\lambda_k$；又由$\frac14 \le w \le 1$，可得@ex:strm-euler中弦的界$k^2 \pi^2 \le \lambda_k \le 4 k^2 \pi^2$。N7证明了有紧逆的自伴算子的@eq:strm-minmax，N9把它用于拉普拉斯算子的特征值。

::: check chk:strm-rayleigh
1. 对$[0, 1]$上的$-y'' = \lambda y$，在狄利克雷条件下计算$R[\sin \pi t]$。
2. 为什么折线$\min(t, 1 - t)$是可容许的？它对$-y'' = \lambda y$的瑞利商是多少？
3. 一根弦在$[0, 1]$上的密度为$1 \le w \le 2$。给出$\lambda_1$的界。
:::
