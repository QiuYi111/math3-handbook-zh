---
title: 答案与解法
---

## 自我检测

::: answer chk:itm-model
1. $n = 100^{2} = 10^{4}$ 未知数。每一对 $2 \cdot 100 \cdot 99 = 19{,}800$ 邻居给出两个条目 $-1/h^{2}$，因此共有 $10^{4} + 39{,}600 = 49{,}600$ 个非零条目，略少于 $5n$。
2. $h = \frac{1}{2}$、$A_1 = (8)$ 和 $A_2 = (16)$ 是一阶矩阵，其特征值为 8 和 16，与 $\frac{4}{h^{2}} \sin^{2} \frac{\pi}{4} = 8$ 一致且为该值的两倍。
3. 大约在$10^{2} = 100$，因为$\kappa_2 \approx 4/(\pi^{2} h^{2})$。
:::

::: answer chk:itm-splitting
1. $M = \tau^{-1} I$，$N = \tau^{-1} I - A$和$G = I - \tau A$。
2. 大约$6 \ln 10 / (-\ln 0.9) \approx 13.8 / 0.105 \approx 131$步。
3. $G = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$具有$\rho(G) = 0$和$G^{2} = 0$。因此$e_2 = G^{2} e_0 = 0$：无论从何处开始，迭代在两步后结束。
:::

::: answer chk:itm-jacobi-gs
1. 雅可比法：$x_1 = (\frac{3}{2}, \frac{3}{2})$。高斯-赛德尔法：先$(x_1)_1 = \frac{3}{2}$，再$(x_1)_2 = (3 - \frac{3}{2})/2 = \frac{3}{4}$。解为$(1, 1)$。
2. 雅可比法每一步只读取旧向量，因此各次更新互不相关。在高斯-赛德尔法中，更新一个点要用到它左边邻居的新值，而这个新值又要用到更左边邻居的新值，依此类推：这些更新连成一条链。
3. 用$1 - \cos^{2} \pi h \approx \pi^{2} h^{2}$，八位数字大约需要$18.4 / (\pi^{2} h^{2}) = 18.4 \cdot 101^{2} / \pi^{2} \approx 19{,}000$步。
:::

::: answer chk:itm-sor
1. $\det G_\omega = (1 - 1.5)^{4} = 0.0625$。四个特征值的乘积大小为$0.5^{4}$，所以至少有一个特征值的大小不小于$0.5$，因此$\rho(G_\omega) \ge 0.5$。
2. $\sin(\pi/100) \approx 0.0314$，所以$\omega_{\mathrm{opt}} \approx 1.939$和$\rho \approx 0.939$。八个数字大约需要$18.4 / 0.063 \approx 293$步。
3. 于是$h \approx 10^{-4}$，$n = 10^{8}$。SOR 法需要约$18.4 / (2\pi \cdot 10^{-4}) \approx 29{,}000$步，每步约$8n$次浮点运算，总共约$2 \cdot 10^{13}$次浮点运算。如果一种方法的步数不随$m$增长（例如多网格法），它的运算量会比这少得多。
:::

::: answer chk:itm-descent
1. $f(x) = x_1^{2} + 2 x_2^{2} - 2 x_1 - 4 x_2$，$x^{*} = (1, 1)$和$f(x^{*}) = -3$。
2. $r_{k + 1}^{\mathsf T} r_k = r_k^{\mathsf T} r_k - \alpha_k r_k^{\mathsf T} A r_k = 0$，这是因为选取了$\alpha_k$。
3. 每步的因子约为$1 - 2/\kappa = 1 - 2 \cdot 10^{-4}$，因此约需要$6 \ln 10 / (2 \cdot 10^{-4}) \approx 69{,}000$步。
:::

::: answer chk:itm-cg
1. 有三个不同的特征值：1、2 和 5，因此最多需要三步。
2. $\frac{10}{2} \ln(2 \cdot 10^{6}) \approx 5 \cdot 14.5 \approx 73$步。
3. 这个界估计要$\frac{1}{2} 10^{6} \ln(2/\varepsilon)$步，但由@cor:itm-cg-distinct可知，三步就能得到答案。这个界只考虑谱的两端。
:::

::: answer chk:itm-preconditioning
1. 于是$M^{-1} A = I$只有一个特征值，所以一步就够了。但这一步要算出$z_0 = A^{-1} b$，而这正是原问题。
2. $D^{-1} A = I$，所以$\hat{\kappa} = 1$，一步就够了。
3. 大约有51个长度为$10^{6}$的向量，共占$51 \cdot 8 \cdot 10^{6}$字节，约为400兆字节；而一个向量只占8兆字节。
:::

## 练习题

::: solution exr:itm-jacobi-gs-steps
1. $4 - 2 = 2$，$-1 + 8 - 3 = 4$和$-2 + 12 = 10$。
2. 雅可比法：$x_1 = (0.5, 1, 2.5)$ 和 $x_2 = (0.75, 1.75, 2.75)$，误差为 $0.25$。高斯-赛德尔法：$x_1 = (0.5, 1.125, 2.78125)$ 和 $x_2 = (0.78125, 1.890625, 2.97265625)$，第一项的误差为 $0.21875$。
3. $G_J = \frac{1}{4} \operatorname{tridiag}(1, 0, 1)$的特征值为$\frac{1}{2} \cos \frac{k\pi}{4}$，因此$\rho(G_J) = \sqrt{2}/4 \approx 0.354$。该矩阵是三对角矩阵，所以是一致有序的，因此$\rho(G_{GS}) = \rho(G_J)^{2} = \frac{1}{8}$。
:::

::: solution exr:itm-laplacian-n3
1. $A_1 = 16 \operatorname{tridiag}(-1, 2, -1)$。它的特征值为$64 \sin^{2}(\pi/8) \approx 9.37$、$64 \sin^{2}(\pi/4) = 32$和$64 \sin^{2}(3\pi/8) \approx 54.6$。
2. 用$v = (\frac{\sqrt{2}}{2}, 1, \frac{\sqrt{2}}{2})$：第一行得到$32 \cdot \frac{\sqrt{2}}{2} - 16 = 16\sqrt{2} - 16 \approx 6.63$，第二行得到$-16\sqrt{2} + 32 \approx 9.37$。两者都是$9.37$倍的$v$的元素，第三行与第一行相同。
3. $\kappa_2 = 54.6 / 9.37 \approx 5.83$，即$\cot^{2}(\pi/8) = (1 + \sqrt{2})^{2} \approx 5.828$。在这样粗的$h$下，估计值$4/(\pi^{2} h^{2}) = 64/\pi^{2} \approx 6.5$偏大11%。
:::

::: solution exr:itm-cg-step
1. $r_0 = p_0 = (1, 1)$和$\alpha_0 = 2/7$，所以$x_1 = (\frac{2}{7}, \frac{2}{7})$和$r_1 = (1, 1) - \frac{2}{7}(4, 3) = (-\frac{1}{7}, \frac{1}{7})$。然后$\beta_0 = \frac{2/49}{2} = \frac{1}{49}$和$p_1 = (-\frac{6}{49}, \frac{8}{49})$。现在$A p_1 = (-\frac{10}{49}, \frac{10}{49})$、$p_1^{\mathsf T} A p_1 = \frac{140}{2401}$和$\alpha_1 = \frac{2/49}{140/2401} = \frac{7}{10}$。所以$x_2 = (\frac{2}{7} - \frac{6}{70}, \frac{2}{7} + \frac{8}{70}) = (\frac{1}{5}, \frac{2}{5})$。
2. $3 \cdot \frac{1}{5} + \frac{2}{5} = 1$和$\frac{1}{5} + 2 \cdot \frac{2}{5} = 1$。矩阵有两个不同的特征值，因此只需两步即可。
3. $r_1^{\mathsf T} r_0 = -\frac{1}{7} + \frac{1}{7} = 0$ 和 $p_1^{\mathsf T} A p_0 = -\frac{24}{49} + \frac{24}{49} = 0$。
:::

::: hint exr:itm-jacobi-spd-diverges
$A = (1 - a) I + a J$，其中$J$是全1矩阵，其特征值为3、0和0。
:::

::: solution exr:itm-jacobi-spd-diverges
1. 特征值为$1 + 2a$，对应特征向量$(1, 1, 1)$，还有两个特征值为$1 - a$。当且仅当$-\frac{1}{2} < a < 1$时，所有特征值都是正的。
2. $G_J = I - A$的特征值为$-2a$、$a$和$a$，所以$\rho(G_J) = 2\lvert a \rvert$。当$\frac{1}{2} \le a < 1$时，$\rho(G_J) \ge 1$；由@thm:itm-splitting-converges可知，存在某个初始值，其误差不趋于0。当$e_0 = (1, 1, 1)$时，误差为$(-2a)^{k} e_0$。
3. 高斯-赛德尔法对$(-\frac{1}{2}, 1)$中的每一个$a$都收敛。
:::

::: solution exr:itm-gs-1d
1. $(D - L)^{-1} = \begin{pmatrix} \frac{1}{2} & 0 & 0 \\ \frac{1}{4} & \frac{1}{2} & 0 \\ \frac{1}{8} & \frac{1}{4} & \frac{1}{2} \end{pmatrix}$ 和 $G_{GS} = \begin{pmatrix} 0 & \frac{1}{2} & 0 \\ 0 & \frac{1}{4} & \frac{1}{2} \\ 0 & \frac{1}{8} & \frac{1}{4} \end{pmatrix}$。
2. 沿第一列展开，特征值为0和$\begin{pmatrix} \frac{1}{4} & \frac{1}{2} \\ \frac{1}{8} & \frac{1}{4} \end{pmatrix}$的特征值。后者迹为$\frac{1}{2}$，行列式为0，所以三个特征值为0、0和$\frac{1}{2}$。$G_J$的特征值为$\frac{\sqrt{2}}{2}$、0和$-\frac{\sqrt{2}}{2}$，且$(\pm\frac{\sqrt{2}}{2})^{2} = \frac{1}{2}$。
3. 该关系只涉及非零$\lambda$，而$\mu = 0$会得到$\lambda = 0$。由第2部分可知，矩阵$G_{GS}$的特征值0的代数重数为2。其中一个0来自第一列，因为旧的$x_1$值从未被使用，所以这一列为零；另一个来自$2 \times 2$块，其行列式为0。矩阵$G_{GS}$的秩为2，因此特征值0的特征子空间只有1维。
:::

::: solution exr:itm-sor-two
1. $(D - 2L)^{-1} = \begin{pmatrix} \frac{1}{2} & 0 \\ \frac{1}{2} & \frac{1}{2} \end{pmatrix}$，与$\begin{pmatrix} -2 & 2 \\ 0 & -2 \end{pmatrix}$的乘积是$\begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}$。
2. 特征多项式是$\lambda^{2} + \lambda + 1$，两个根为$e^{\pm 2\pi\mathrm{i}/3}$。它们互不相同，满足$\lambda^{3} = 1$，因此$G_2$可以对角化，且$G_2^{3} = I$。
3. 误差以周期3重复：$e_3 = e_0$。SOR 既不收敛也不发散。此处$\rho(G_2) = 1 = \lvert \omega - 1 \rvert$，所以卡恩界取等号。
:::

::: solution exr:itm-descent-identity
1. 如果$e_1 = e_0 - \alpha_0 A e_0 = 0$，则$A e_0 = \alpha_0^{-1} e_0$。反之，如果$A e_0 = \lambda e_0$，则$r_0 = \lambda e_0$和$\alpha_0 = \frac{\lambda^{2} e_0^{\mathsf T} e_0}{\lambda^{3} e_0^{\mathsf T} e_0} = \frac{1}{\lambda}$，所以$e_1 = e_0 - e_0 = 0$。
2. 对于$A = cI$，每一个向量都是特征向量。如果$A$不是$I$的倍数，则存在两个对应不同特征值的特征向量$q_1, q_2$，而$e_0 = q_1 + q_2$不是特征向量。
3. 取$x_0 = (1, 1)$。若$e_k = (u, v)$，且$u, v \ne 0$，则$\alpha_k = \frac{u^{2} + 16 v^{2}}{u^{2} + 64 v^{2}}$严格介于$\frac{1}{4}$与1之间，因此$e_{k + 1} = ((1 - \alpha_k) u, (1 - 4\alpha_k) v)$仍有两个非零分量。由归纳法，对所有的$k$，都有$e_k \ne 0$。
:::

::: solution exr:itm-jacobi-digits
1. 雅可比法：$13.8 / (1 - \cos(\pi/100)) \approx 28{,}000$步。高斯-赛德尔法：约$14{,}000$步。最优SOR：约$220$步。
2. $\kappa \approx 4{,}052$，因此需要$\frac{1}{2} \sqrt{4{,}052} \ln(2 \cdot 10^{6}) \approx 462$步。观测到的次数约为它的三分之一。
3. 取$n = 9{,}801$时：雅可比法约需$1.6 \cdot 10^{9}$次浮点运算，高斯-赛德尔法需$8 \cdot 10^{8}$次，SOR需$1.7 \cdot 10^{7}$次，共轭梯度法按理论界限需$7 \cdot 10^{7}$次，按观测次数约需$2.5 \cdot 10^{7}$次。SOR 的开销约为高斯-赛德尔法的1/50，共轭梯度法按观测次数计，开销约为高斯-赛德尔法的1/30。
:::

::: solution exr:itm-cg-monotone
1. $x_{k + 1}$最小化A范数误差，覆盖$\mathcal{K}_{k + 1}$，其中包含$x_k$。因此$\lVert e_{k + 1} \rVert_A \le \lVert e_k \rVert_A$。
2. $r_0 = p_0 = (1, 0.1)$，$r_0^{\mathsf T} r_0 = 1.01$且$p_0^{\mathsf T} A p_0 = 2$，所以$\alpha_0 = 0.505$，$r_1 = (0.495, -4.95)$。于是得到$\lVert r_1 \rVert_2 / \lVert r_0 \rVert_2 \approx 4.975 / 1.005 \approx 4.95$。由$e_0 = x^{*} = (1, 0.001)$和$e_1 = (0.495, -0.0495)$得$\lVert e_0 \rVert_A^{2} = 1.0001$和$\lVert e_1 \rVert_A^{2} = 0.49$，所以A范数误差乘以因子$0.70$。
3. 残差可能增大，而误差同时减小。根据残差作判断，可能让方法多做不必要的迭代；残差连续几步上升，并不说明失败。
:::

::: hint exr:itm-gs-dominant
设$\ell_i = \sum_{j < i} \lvert a_{ij} \rvert / \lvert a_{ii} \rvert$和$u_i = \sum_{j > i} \lvert a_{ij} \rvert / \lvert a_{ii} \rvert$。则$\ell_i + u_i \le \gamma$。
:::

::: solution exr:itm-gs-dominant
1. $(D - L) y = U x$给出$y_i = -\frac{1}{a_{ii}} \bigl( \sum_{j < i} a_{ij} y_j + \sum_{j > i} a_{ij} x_j \bigr)$。
2. 假设对$j < i$有$\lvert y_j \rvert \le \gamma$。因为$\gamma < 1$，所以$\lvert y_i \rvert \le \ell_i \gamma + u_i \le \ell_i + u_i \le \gamma$。$i = 1$的情形满足$\ell_1 = 0$，也已包含在内。
3. 因此，对满足$\lVert x \rVert_\infty = 1$的每个$x$，都有$\lVert G_{GS} x \rVert_\infty \le \gamma$，即$\lVert G_{GS} \rVert_\infty \le \gamma < 1$。由@thm:itm-jacobi-dominant的论证可知高斯-赛德尔法收敛。
:::

::: hint exr:itm-sor-2x2
其中$L = \begin{pmatrix} 0 & 0 \\ a & 0 \end{pmatrix}$和$U = \begin{pmatrix} 0 & a \\ 0 & 0 \end{pmatrix}$，有$\det\bigl( \lambda (I - \omega L) - (1 - \omega) I - \omega U \bigr) = 0$。
:::

::: solution exr:itm-sor-2x2
1. 行列式是 $\det \begin{pmatrix} \lambda + \omega - 1 & -\omega a \\ -\lambda\omega a & \lambda + \omega - 1 \end{pmatrix} = (\lambda + \omega - 1)^{2} - \lambda\omega^{2} a^{2}$。
2. 这是杨氏关系，其中$\mu = a$是$G_J$唯一的非负特征值。如同在@prop:itm-optimal-omega中一样，有$\omega_{\mathrm{opt}} = 2/(1 + \sqrt{1 - a^{2}})$和$\rho = \omega_{\mathrm{opt}} - 1 = (1 - \sqrt{1 - a^{2}})/(1 + \sqrt{1 - a^{2}})$。
3. 对于$a = 0.99$：$\rho(G_J) = 0.99$，$\rho(G_{GS}) = 0.9801$，$\omega_{\mathrm{opt}} \approx 1.753$和$\rho \approx 0.753$。八位数字大约需要1,833、916和65步。
:::

::: hint exr:itm-cg-cluster
使用文中的多项式，并分别在$[a, b]$上和离群点处估计它的两个因式的大小。
:::

::: solution exr:itm-cg-cluster
1. 文中的多项式$p$属于$\mathcal{P}_k$，且在每个$\mu_j$处为零。在$[a, b]$上，该乘积的大小至多为1；按照@thm:itm-cg-chebyshev的证明，把$b/a$换成$\kappa$，可得切比雪夫因子的大小至多为$2 q^{k - r}$，其中$q = (\sqrt{b/a} - 1)/(\sqrt{b/a} + 1)$。然后使用@eq:itm-cg-minmax。
2. 由$b/a = 1.2$和$r = 10$得$q \approx 0.0455$。当$k - 10 \ge \ln(2 \cdot 10^{8}) / \ln(1/q) \approx 6.2$时，该界达到$10^{-8}$，所以在$k = 17$处。由@fig:itm-clusters得到的计算误差约在同一步达到$10^{-8}$。
3. 对于$\mu < a$，因子$\lvert 1 - t/\mu \rvert$在$[a, b]$上达到$b/\mu - 1$，这对接近0的$\mu$来说是巨大的。小异常值造成的损失远大于大异常值。
:::

::: hint exr:itm-laplacian-kronecker
按行排序时，$I \otimes A_1$作用于每个格点所在的行，$A_1 \otimes I$连接相邻行中的对应位置。
:::

::: solution exr:itm-laplacian-kronecker
1. $I \otimes A_1$是分块对角矩阵，各块为$A_1$：它给出沿每条网格行的差分。$A_1 \otimes I$的各块为$(A_1)_{ii'} I$：它给出$h^{-2}(2u_{ij} - u_{i - 1, j} - u_{i + 1, j})$。两者之和为@eq:itm-five-point。
2. $(B \otimes C)(v \otimes w)$的第$i$块是$\sum_j b_{ij} C (v_j w) = (Bv)_i \, Cw$。因此$A_2 (v_l \otimes v_k) = v_l \otimes \lambda_k v_k + \lambda_l v_l \otimes v_k = (\lambda_k + \lambda_l)(v_l \otimes v_k)$，而$v_l \otimes v_k$在点$(i, j)$处的分量为$\sin(il\pi h) \sin(jk\pi h)$。
3. $A_3 = I \otimes I \otimes A_1 + I \otimes A_1 \otimes I + A_1 \otimes I \otimes I$是$m^{3}$阶矩阵。其特征值为$\lambda_k + \lambda_l + \lambda_p$，且$\kappa_2 = 3\lambda_m / 3\lambda_1 = \cot^{2}(\pi h/2)$，与一维和二维的情形相同。
:::

::: solution exr:itm-counts
1. 对$m = 16, 32, 64$各运行一次，得到如下步数，括号内为预测值。雅可比法：1,064、4,020 和 15,599（预测 1,073、4,059 和 15,765）。高斯-赛德尔法：533、2,011 和 7,801（预测 536、2,029 和 7,882）。SOR：64、124 和 248（预测 50、97 和 190）。共轭梯度法：28、59 和 119（上界 103、200 和 395）。SOR 比预测的慢，原因是存在若尔当块（@pit:itm-sor-count）；共轭梯度法的步数比上界少到约三分之一至四分之一。
2. 对$m = 32$：用$\omega_{\mathrm{opt}} - 0.05$需219步，用$\omega_{\mathrm{opt}} + 0.05$需160步，而用最优值需124步。对$m = 64$：分别为545步和500步，而最优值需248步。取值过小代价更高，因为@fig:itm-sor-omega的曲线左侧更陡。
3. 从$m = 32$到$m = 64$：雅可比法和高斯-赛德尔法的$\alpha \approx 1.96$，SOR的$\alpha \approx 1.0$，共轭梯度法的$\alpha \approx 1.01$。
:::
