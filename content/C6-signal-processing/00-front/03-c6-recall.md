---
title: C6 从前面各卷回顾了哪些内容
---

本书不再重新定义 N8、C3、P1、C4 以及它们所依赖的其他各卷已经定义过的内容。本页列出它回顾的主要结果：每组思想一段，按各章首次使用的先后排列。每段都写明前面各卷的标签，便于你直接翻到定义或定理本身。页面最后是贯穿全书的四个信号和一个滤波器。一个简短的 Python 程序核对了它们的数值。

## 从第一章起就会用到

**直线上的傅里叶变换。** 对$f \in L^1(\mathbb{R})$，其傅里叶变换为$\hat f(\xi) = \int f(x)\, e^{-2\pi i x\xi}\, dx$（@def:ftr-fourier-transform）。将$f$平移$h$，$\hat f(\xi)$就乘以$e^{-2\pi i h\xi}$；乘以因子$e^{2\pi i x\eta}$，$\hat f$就平移$\eta$（@prop:ftr-rules）。两个可积函数卷积的变换，等于它们各自变换的乘积（@thm:ftr-convolution）。高斯函数$e^{-\pi x^2}$的变换就是它自己（@thm:ftr-gaussian）。若$f$和$\hat f$都可积，则对几乎每个$x$都有$f(x) = \int \hat f(\xi)\, e^{2\pi i x\xi}\, d\xi$（@thm:ftr-inversion）。这些结论在$\mathbb{R}^n$上也成立，只是要把$x\xi$换成$x \cdot \xi$；第6至8章在平面上用到了这些结论。

**变换$L^2$。** 在施瓦茨空间（@def:ftr-schwartz）上的变换可连续延拓至$L^2(\mathbb{R})$（@def:plch-transform-l2）。它具有线性性质且是满射的，并保持内积，因此$\|\mathcal{F}f\|_2 = \|f\|_2$（@thm:plch-plancherel）。对于$f \in L^2(\mathbb{R})$，在$x$处的自相关为$\int |\mathcal{F}f(\xi)|^2 e^{2\pi i x\xi}\, d\xi$（@prop:plch-autocorrelation）。

**$L^2$中的傅里叶级数。** 每一个平方可和的序列 $(c_n)$都是某个属于 $L^2(\mathbb{T})$ 的函数的恰好一组傅里叶系数，且两个空间之间的映射保持范数（@thm:ltwo-riesz-fischer）。因此，一个能量有限信号 $x$ 对应于一个周期为 $L^2$ 的函数 $\hat x(\omega) = \sum_n x[n]\, e^{-in\omega}$。数字 $x[n]$ 是该信号的第 $-n$ 个傅里叶系数。

**希尔伯特空间。** 希尔伯特空间上的有界线性泛函，就是与某个固定向量的内积（@thm:hilb-riesz-frechet）。若只有$0$与正交规范族中的所有向量都正交，则该族是完备正交系（@def:hilb-complete-system）。此时，每个向量都可写成沿该族各方向的分量之和，其系数的平方和等于其范数的平方（@thm:hilb-parseval）。

**卷积。** 对在 $\mathbb{R}^n$ 上的可积函数，其卷积为 $(f * g)(x) = \int f(x - y)\, g(y)\, dy$（@def:fub-convolution）。杨不等式说明 $\|f * g\|_p \le \|f\|_1\, \|g\|_p$ 对于 $f \in L^1$、$g \in L^p$ 和 $1 \le p \le \infty$（@prop:lsp-young-convolution）成立。第一章证明了序列情形下的同一不等式。

**巴拿赫极限。** 巴拿赫极限是定义在有界序列$x_1, x_2, \dots$上的线性泛函，去掉第一项后其值不变。它在非负序列上取值非负，且在常数列$1$上给出$1$（@def:hahn-banach-limit）。巴拿赫极限存在，并且每一个在收敛序列上都与极限一致（@thm:hahn-banach-limit-exists）。第一章用它构造了一个无法用卷积描述的系统。

**均值、方差与协方差。** P1定义了期望：离散情形（@def:expectation-discrete）、密度情形（@def:expectation-density）以及一般情形（@def:expectation-general）。它还定义了方差（@def:variance）、独立性（@def:independent-random-variables），以及用“不相关”一词定义的协方差（@def:covariance）。当随机变量两两不相关时，和的方差等于各变量方差之和（@thm:variance-of-sum）。两个方差有限且为正的随机变量的相关系数，等于它们的协方差除以各自标准差之积（@def:correlation）。第一章讨论的两个信号的“相关性”是另一个概念，书中每次都会说明指的是哪一个。

**分贝。** 功率$P_1$比功率$P_2$高$10 \log_{10}(P_1/P_2)$分贝（@def:lsc-decibel）。若一个滤波器把某个音的幅度乘以$g$，就把它功率乘以$g^2$。因此它的增益为$20 \log_{10} g$分贝。

## 从第二章开始使用

**采样定理。** 一个函数在$L^2(\mathbb{R})$中是带限到$[-\frac W2, \frac W2]$的，如果其变换在该区间以外的几乎每一个$\xi$处都是$0$，且最小的这样的$W$称为它的奈奎斯特速率（@def:psum-band-limited）。如果$f$也是连续的，则对每一个$x$都有$f(x) = \sum_n f(\frac nW) \operatorname{sinc}(Wx - n)$（@thm:psum-sampling）。一个程序用这个级数的有限项相加，并具有已知的误差（@alg:psum-sampling）。

**泊松求和与折叠。** 设$f$连续，且对某个$C, \delta > 0$和所有实数$x$，$|f(x)|$和$|\hat f(x)|$都不超过$C(1 + |x|)^{-1-\delta}$。则对每个$x$有$\sum_n f(x + n) = \sum_k \hat f(k)\, e^{2\pi i kx}$（@thm:psum-poisson）。在同样假设下，按速率$W$得到的采样级数与$f$相差最多$2 \int_{|\xi| > W/2} |\hat f(\xi)|\, d\xi$（@cor:psum-aliasing）。

**三角系。**函数$e^{inx}$、$n \in \mathbb{Z}$构成$L^2[-\pi, \pi]$的一组标准正交基，其中内积除以$2\pi$（@thm:hilb-trig-complete）。第2章把它转到频带上，得到带限函数的一组基。

**Wirtinger不等式。** 设$g$在长度为$\ell$的区间上连续且分段$C^1$，且在两端取值均为$0$。则$\int |g|^2 \le (\ell/\pi)^2 \int |g'|^2$（@prop:fwrk-wirtinger-interval）。关于圆的定理要求用平均值$0$代替零点（@thm:fwrk-wirtinger）。第二章在不均匀时间的采样点之间使用第一种形式。

## 自第三章起使用

**离散傅里叶变换。** A2用因子$1/\sqrt N$定义该变换（@def:cip-dft）。在这种形式下，它是一个酉矩阵（@prop:cip-dft-unitary），因此保持平方和不变。N8在有限阿贝尔群$G$上的变换中加入了因子$1/|G|$，在那里有$\frac{1}{|G|} \sum_x |f(x)|^2 = \sum_\chi |\hat f(\chi)|^2$（@thm:fagr-plancherel）。本书写变换时不带这个因子，所以有$\sum_k |X[k]|^2 = N \sum_n |x[n]|^2$。

**快速变换。** 对于偶数长度$N$的变换，长度为$N$的变换由两个长度为$N/2$的变换构成，分别对应偶数索引项和奇数索引项（@thm:fagr-fft，@alg:fagr-fft）。对于$N = 2^p$，这需要$\frac N2 \log_2 N$个蝶形结构，每个蝶形结构包含一次复数乘法和两次复数加法（@def:tgi-butterfly，@thm:tgi-fft-count）。

**循环卷积。** 两个长度为$N$的列表做循环卷积（@def:tgi-circular-convolution）时，其变换等于两者变换逐项相乘（@thm:tgi-convolution）。若两个列表的长度分别为$L$和$M$，并分别在两端补零至长度$N \ge L + M - 1$，则循环卷积具有通常的卷积性质（@prop:tgi-zero-padding）。有限阿贝尔群上的一个线性映射，若它与所有平移都可交换，则它恰好是卷积；此时每个特征函数都是它的特征向量（@prop:fagr-circulant）。

**系数中的混叠现象。** 设 $f(x) = \sum_k c_k e^{ikx}$ 为有限项的 $|c_k|$ 之和。取 $f$ 在点 $2\pi j/N$ 处的 $N$ 个样本，其离散变换记为 $X[k]$。则 $\frac1N X[k] = \sum_m c_{k + mN}$（@thm:tgi-aliasing）。

**狄利克雷核。** 它是$D_N(t) = \sum_{n=-N}^{N} e^{int}$（@def:fejr-dirichlet-kernel）。第三章在窗函数的变换中会遇到这类和的平移形式。

**共轭梯度法。**可逆矩阵的条件数是$\kappa = \|A\|_2\, \|A^{-1}\|_2$（@def:condition-number）。对于对称正定矩阵，若$\kappa > 1$，则$k$步后的能量范数误差至多是初始误差的$2\sigma^k$倍，其中$\sigma = (\sqrt\kappa - 1)/(\sqrt\kappa + 1)$（@alg:cgm-cg，@cor:cgm-kappa-bound）。聚集特征值有帮助。设每个特征值$\lambda$对某个中心$m$$c_i > 0$满足$|\lambda - c_i| \le \delta c_i$，且$0 < \delta < 1$。则$m$步后的误差至多是初始误差的$C\delta$倍，$C$只依赖于特征值和这些中心（@prop:cgm-cluster）。预条件子$M$把$A$的特征值换成$M^{-1}A$的特征值（@def:itm-preconditioner，@alg:pcd-pcg）。若对所有$x$都有$c_1\, x^{\mathsf T}Mx \le x^{\mathsf T}Ax \le c_2\, x^{\mathsf T}Mx$，其中$0 < c_1 \le c_2$、$A$，且$M$对称正定，则这些特征值落在$[c_1, c_2]$中（@thm:pcd-equivalence）。

**舍入误差。**单位舍入$u$给出一次运算相对误差的上界（@def:flp-unit-roundoff）。由$n$个因子$(1 + \delta_i)^{\pm 1}$组成的乘积，若$|\delta_i| \le u$且$nu < 1$，则等于$1 + \theta$，其中$|\theta| \le nu/(1 - nu)$（@lem:bks-gamma-rules）。算法的输出若是经过小的相对变化的数据的精确答案，就称该算法是向后稳定的（@def:nla-backward-stable）。

**正态分布与指数分布。** 若$X$服从均值为$\mu$、方差为$\sigma^2$的正态分布，且$a \ne 0$，则$aX + b$服从均值为$a\mu + b$、方差为$a^2\sigma^2$的正态分布（@def:normal-law，@thm:normal-affine）。速率为$\lambda$的指数分布，在$x \ge 0$时密度为$\lambda e^{-\lambda x}$（@def:exponential-law）。第三章在白噪声的谱中发现了这种分布。

**维纳代数。** 它是形如$\sum_n c_n e^{int}$且满足$\sum_n |c_n| < \infty$的函数组成的集合（N7，第11.1节）。若这样的函数没有零点，则$1/f$也在这个集合中（@thm:gelf-wiener）。第三章把它用于Toeplitz系统。

## 从第四章开始使用

**吉布斯现象。** 方波从$-1$跳到$1$。随着项数增加，它的部分傅里叶和的最大值趋于$1.17898$，而不是$1$（@thm:fejr-gibbs）。因此超调量始终约为跳变量的9%。第四章发现，凡是急剧截断的滤波器都有这种现象。

**圆上的卷积。** 设函数$f$和$g$在圆上可积，定义$(f * g)(x) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(x - y)\, g(y)\, dy$。则$f * g$的傅里叶系数是$f$和$g$的傅里叶系数的乘积（@def:fser-convolution,@thm:fser-convolution）。

**恒等定理。** 在一个区域内的两个全纯函数，若在该区域内某集合上相等，且该集合有极限点，则这两个函数处处相等（@thm:cif-identity）。第四章利用该定理证明：一个因果稳定滤波器若能消除整个频带，则必为零滤波器。

**最佳多项式。** 设$f$在$[a, b]$上连续，设$p$是一个次数不超过$n$的多项式。最大误差$|f - p|$达到最小时，当且仅当$f - p$在$n + 2$个点上取到最大绝对值且符号交替，并且这样的$p$是唯一的（@thm:bap-equioscillation）。若一个误差在$n + 2$个点上符号交替，则它对所有该次数的多项式都给出一个下界（@prop:bap-de-la-vallee-poussin）。雷梅兹算法逐步找到这些点（C1，第4.4节）。第4章把这三个结果都推广到区间并集和加权的情形。

**最小二乘法。** 向量$x$使$\|Ax - b\|_2$达到最小，当且仅当它是正规方程$A^{\mathsf T}Ax = A^{\mathsf T}b$的解（@def:normal-equations，@thm:normal-equations）。如果$A$的列线性无关，则最小化解只有一个。C3用QR分解计算这个解，不形成$A^{\mathsf T}A$（@alg:qrl-lsq）。

**沿噪声梯度的步骤。** 随机梯度下降法随机选取求和式中的一个项，沿其梯度进行每一步（@def:sgd-method）。第4章的学习滤波器也以单个样本为单位执行相同操作。

## 自第五章开始使用

**洛朗级数。** 在环域上全纯的函数可以表示为该环域上的洛朗级数（@def:laur-laurent-series、@thm:laur-laurent），并且系数是唯一的（@prop:laur-uniqueness）。两个没有公共零点的多项式之商，等于一个多项式加上有限项$A/(z - a)^n$，其中$a$是分母的零点（@cor:laur-partial-fractions）。极点是一种孤立奇点，其洛朗级数中只有有限个负幂项，但至少有一个（@def:laur-pole）。开集上的亚纯函数在该开集内除极点外没有其他奇点（@def:laur-meromorphic）。

**留数与零点。** 设$f$在包含一个闭圆盘的开集上全纯，只有圆盘内有限个点例外。把圆盘边界逆时针绕行一圈，沿边界圆周的积分等于$2\pi i$乘以这些点处留数之和（@thm:res-residue-theorem）。设$f$和$g$在包含该闭圆盘的开集上全纯，且在圆周上满足$|f - g| < |f|$。则$f$和$g$在圆盘内部的零点个数相同，按重数计算（@thm:argp-rouche）。第五章用第一个结果求z变换的逆变换，用第二个结果证明稳定性判据。

**差分方程。** C1，第11.4节求解了常系数线性差分方程。解由多项式的根的幂次构成，多重根时带有$n$的多项式因子。第五章在方程中引入输入项，并将根视为极点。

## 自第六章开始使用

**改变积分顺序。** 若$f$对两个σ-有限测度的乘积可积，则其积分可以按任一顺序计算（@thm:fub-fubini）。第六章用这一点来求短时傅里叶变换的逆变换。

**希尔伯特变换。** 它在$L^2(\mathbb{R})$上把傅里叶变换乘以$-i \operatorname{sgn}(\xi)$（@def:plch-hilbert）。它是酉算子，并把实函数映为实函数（@thm:plch-hilbert-unitary）。第六章把$i$倍的希尔伯特变换加到一个实信号上，再从所得的和中读出每个时刻的频率。

**不确定性。** 函数 $f \ne 0$ 在 $L^2(\mathbb{R})$ 中的分散度 $\Delta(f)$ 是密度 $|f|^2/\|f\|^2$（@def:uncp-spread）的标准差。海森堡不等式表明 $\Delta(f)\, \Delta(\hat f) \ge \frac{1}{4\pi}$（@thm:uncp-heisenberg）。当且仅当为平移和调制的高斯函数时，等式成立（@prop:uncp-equality）。

**同时看时间与频率。** 函数$f$以$g$为窗的短时傅里叶变换是$V_g f(x, \xi) = \int f(t)\, \overline{g(t - x)}\, e^{-2\pi i t\xi}\, dt$（@def:uncp-stft）。当$f, g \in L^2(\mathbb{R})$时，$|V_g f|^2$在整个平面上的积分是$\|f\|^2 \|g\|^2$（@prop:uncp-stft-inversion）。N8大多使用高斯窗，第六章则考虑一般的窗。

## 自第七章开始使用

**积分号下的极限。** Fatou引理说明：对可测的$f_n \ge 0$，$\liminf f_n$的积分不超过各积分的下极限（@thm:mct-fatou）。若$f_n \to f$几乎处处成立，并且存在一个可积函数控制住所有$|f_n|$的绝对值，则$\int f_n \to \int f$（@thm:mct-dominated）。第七章在把滤子构造为乘积的极限时，同时用到了这两个结论。

**导数与矩。** 若$f$和$x f$在实直线上可积，则$\hat f$具有连续导数$\widehat{g}$，且$g(x) = -2\pi i x f(x)$（@prop:ftr-derivative）。圆周上的可积函数几乎处处由它的傅里叶系数唯一确定（@thm:fser-uniqueness）。

**哈尔系统。** 哈尔函数构成$L^2[0, 1]$的一个完备标准正交系，而到较细尺度为止的部分和给出短区间上的平均值（@prop:hilb-haar-complete）。第七章把它们推广到整个实直线。

**Hölder连续。** 如果存在常数$C$，使得对所有$x, y$都有$|f(x) - f(y)| \le C|x - y|^\alpha$，就称函数关于指数$\alpha \in (0, 1]$是Hölder连续的（@def:mcont-holder）。第七章证明：这种函数的小波系数按一个取决于$\alpha$的速率衰减，并给出一个部分逆命题。

## 自第八章开始使用

**拉普拉斯算子与热传导。** 一个$C^2$函数的拉普拉斯是其在坐标轴方向上的二阶导数之和（@def:laplacian）。在热方程中，时间的变化率是空间拉普拉斯的常数倍（N2，第15.6节）。第八章通过它使图像变得平滑。

**直方图与中位数。** 直方图用条形画出每个组的频数（@def:dph-histogram）。随机变量的中位数在其每侧都有至少$\frac12$的概率，它本身同时计入两侧（@def:quantile-function）。第八章从一幅图像的灰度值计算出这两者。

**余弦变换。** C1类型的离散余弦变换使用点$jk\pi/n$，并把两端的两项各减半（@def:tgi-dct）。第八章使用另一种类型，其点向半步移动。

**Tikhonov正则化。** 它在$\lambda > 0$（@def:svdc-tikhonov）的条件下最小化$\|Ax - b\|_2^2 + \lambda^2 \|x\|_2^2$。在奇异值分解中，它把解的第$i$部分乘以$\sigma_i^2/(\sigma_i^2 + \lambda^2)$，因此起滤波作用（@thm:svdc-filter）。当数据满足离散Picard条件（@def:svdc-picard）时，这种方法有帮助。

**对偶性。** 设$f$在$\mathbb{R}^n$上和$g$在$\mathbb{R}^m$上为实值且凸函数，设$A$为一个$m \times n$矩阵。函数$f$的共轭为$f^*(y) = \sup_x (\langle y, x\rangle - f(x))$（@def:cvxf-conjugate）。若$f(x) + g(Ax)$的下确界为有限值，则它等于$-f^*(A^{\mathsf T}y) - g^*(-y)$（@thm:ldual-fenchel）的最大值。C4也在Slater条件成立时证明了强对偶性（@thm:ldual-strong-duality）。

**近端方法。** $\lambda f$的近端算子把$v$映为$f(x) + \frac{1}{2\lambda}\|x - v\|^2$的最小化点（@def:prox-operator）。对恰当、凸且闭的$f$，向量$v$等于$f$和$f^*$的近端算子在$v$处的取值之和（@prop:prox-moreau-decomposition）。近端梯度法对光滑部分走一步梯度法，对另一部分走一步近端法（@def:prox-gradient-method，@alg:prox-ista）。FISTA加入了动量（@def:prox-fista），而C4的程序在函数值上升时还会重新启动动量（@alg:prox-fista）。设$f$是凸函数且为$L$-光滑的，$g$是恰当、凸且闭的函数，并设$f + g$有一个最小化点$x^*$。那么，不加这些重启时，FISTA经过$k \ge 1$步后的函数值误差至多为$2L\|x_0 - x^*\|^2/(k + 1)^2$（@thm:prox-fista-rate）。交替方向乘子法把一个问题分解成两个更容易的问题（@def:prox-admm，@thm:prox-admm-convergence）。

**总变差。** 函数在区间上的总变差，是它对所有划分的变化之和$|f(x_{i+1}) - f(x_i)|$的上确界（@def:bv-variation）。第八章为图像定义了它的离散形式。

## 自第九章开始使用

**次梯度。** 若对所有$y$都有$f(y) \ge f(x) + \langle g, y - x\rangle$（@def:cvxf-subgradient），则向量$g$是$f$在点$x$处的次梯度。点$f$是$0$的最小化点，当且仅当@prop:cvxf-optimality-subgradient是该点处的次梯度。

**优化中的1-范数。** 在$\lambda$处做软阈值处理，就是把一个数向$0$移动$\lambda$；当它的绝对值不超过$\lambda$时，结果为$0$（@def:prox-soft-thresholding）。它逐元素地是$\lambda\|x\|_1$的近端算子（@prop:prox-soft-thresholding）。Lasso最小化$\frac12\|Ax - b\|^2 + \lambda\|x\|_1$（@def:prox-lasso）。

**线性规划。** 线性规划是在有限个线性方程和不等式约束下最小化一个线性函数（@def:lpsx-linear-program）。对于约束条件$Ax = b$、$x \ge 0$，可行集中的一个点是极值点，当且仅当该点正分量对应的矩阵$A$的列向量线性无关（@prop:lpsx-bfs-extreme）。第九章将寻找最小1-范数的过程写成一个线性规划问题。

**随机变量的界限。** 若干事件之并的概率不超过这些事件概率之和（@thm:union-bound）。一个非负随机变量取到至少$a > 0$的概率不超过$\mathbb{E}[X]/a$（@thm:markov-inequality）。方差有限的随机变量与其均值相差$t > 0$或更多时，其概率不超过$\operatorname{Var}(X)/t^2$（@thm:chebyshev-inequality）。

**零空间。** 矩阵的零空间由满足$Ax = 0$的$x$（@def:null-space）组成。第九章探讨零空间中包含哪些稀疏向量。

## 用于第10章

**指数界。** 函数 $X$ 的矩生成函数是 $M(t) = \mathbb{E}[e^{tX}]$，对每个 $t$ 成立（当该表达式有限时）（@def:mgf）。对于独立变量，和的函数是乘积（@thm:mgf-sum-independent），因为独立可积变量乘积的期望等于期望的乘积（@thm:expectation-product-independent）。对于正态分布，其形式为 $e^{\mu t + \sigma^2t^2/2}$（@prop:mgf-normal）。切尔诺夫界为 $\mathbb{P}(X \ge a) \le e^{-ta}M(t)$，对每个 $t \ge 0$ 成立，且满足 $M(t) < \infty$（@thm:chernoff-bound）。对于均值为 $0$ 的 $a \le X \le b$，有 $M(t) \le e^{t^2(b - a)^2/8}$（@lem:lln-hoeffding-lemma）。霍夫丁不等式对独立有界的变量之和提供界（@thm:hoeffding）。

**卡方分布。** 它是参数为$\frac k2$和$\frac12$的伽马分布（@def:cl-chi-squared）。$k$个独立标准正态变量的平方和服从这个分布。第10章需要它的尾部的一个界。

**网。** 集合的一个ε-网是这样一个点集：该集合的每个点都与其中某个点的距离小于$\varepsilon$（@def:cpt-epsilon-net）。第10章在网上的随机矩阵进行检验，再把界推广到整个球面上。

**范德蒙德矩阵。** 元素为$x_i^j$的矩阵，恰好在它的节点互不相同时可逆（@def:itp-vandermonde，@prop:itp-vandermonde-det）。第10.7节的普罗尼方法以此为基础。

## 连续信号

本书用四个小信号和一个滤波器贯穿全书。

- **440赫兹的音调**，每秒采样8000次。它的样本每200个数重复一次，这200个数是11个周期。在1024个样本的记录中，它位于离散变换的第$440 \cdot 1024/8000 = 56.32$步处，处于两个频率之间。第3章从变换中读出它。
- **递归滤波器** $y[n] = 0.9\, y[n-1] + 0.1\, x[n]$。它让常量保持不变，把缓慢变化的信号延迟9个样本，它在$\omega = \pi$处的增益是$1/19$，即$-25.575$分贝。第1章用它来平滑一段带噪声的记录。
- **块信号** $(3, 5, 4, 8, 13, 11, 7, 5)$。它的均值是7，它的能量（各数平方之和）是478。相邻数的平均值是$(4, 6, 12, 6)$，半差是$(-1, -2, 1, 1)$。第7章用小波描述它。
- **带噪声的记录。** 这个信号在相隔$k$步的样本之间具有协方差$0.9^{|k|}$，再给它加上方差为1的白噪声。第4章为它找出最佳滤波器。
- **稀疏向量**：长度为256，有8个非零元素。它们的位子有$\binom{256}{8} = 409663695276000$种选法。第10章从64个随机测量中恢复它。
