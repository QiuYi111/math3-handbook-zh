---
title: 练习
---

::: exercise exr:ston-multiplication-generator {level=1}
设$g$是定义在σ-有限测度空间$(X, \mu)$上的实可测函数，设$U(t)$为$e^{itg}$在$L^2(X, \mu)$上的乘法算子。直接证明$U$是在最大定义域$\{ u : g u \in L^2 \}$上的一组强连续酉群，其生成元为$M_g$。
:::

::: exercise exr:ston-weyl-relations {level=1}
在$L^2(\mathbb{R})$的最大定义域$H^1(\mathbb{R})$上定义$Q = M_x$，并定义$P = -i \frac{d}{dx}$。求$e^{itQ}$和$e^{isP}$，并证明 Weyl 关系$e^{isP} e^{itQ} = e^{ist} e^{itQ} e^{isP}$对所有实数$s$和$t$成立。在$s = t = 0$处对$u \in \mathcal{S}(\mathbb{R})$微分该关系，以恢复@eq:ubd-ccr的对易关系$(P Q - Q P) u = -i u$。
:::

::: exercise exr:ston-oscillator-period {level=1}
设$\bar H$为@prop:spub-oscillator的振子，其本征值为$2\pi(2n + 1)$，厄米函数为$e_n$，且设$(\Pi u)(x) = u(-x)$。证明$e_n(-x) = (-1)^n e_n(x)$，并推得$e^{-i\bar H/4} = -i \Pi$和$e^{-i\bar H/2} = -I$。因此，群$e^{-it\bar H}$具有周期$1$，在相位$-1$下具有周期$\frac12$。$u(x) = e^{-\pi(x - a)^2}$的$e^{-i\bar H/4} u$是什么？
:::

::: exercise exr:ston-dilation-unitary {level=1}
在$L^2(\mathbb{R}^n)$上定义$(U(\theta) f)(x) = e^{n\theta/2} f(e^\theta x)$。证明$U(\theta)$是酉算子，$U(\theta + \varphi) = U(\theta) U(\varphi)$成立，并且$U(\theta)^{-1} = U(-\theta)$成立。对于$g(x) = e^{-\pi |x|^2}$，证明$\langle g, U(\theta) g \rangle / \lVert g \rVert^2 = (\cosh \theta)^{-n/2}$。
:::

::: exercise exr:ston-exp-multiplication {level=2}
设$\mathcal{H}$是可分离的。从@thm:spub-multiplication-form和@exr:ston-multiplication-generator重新证明@prop:ston-exp：化归为在$L^2(X, \mu)$上的$A = M_g$，并验证三部分在空间的酉变换下保持不变。
:::

::: exercise exr:ston-spectral-mapping {level=2}
证明@prop:ston-spectral-mapping。若$z$属于$f$的$E$-本质范围，则找出满足$\lVert (f(A) - z) x \rVert \le \varepsilon$的单位向量$x$；否则，将$f(A) - z$求逆。对于连续的$f$，使用@prop:spub-spectrum-support。求$\sigma(\chi_{\mathbb{Q}}(A))$，其中$A = M_x$作用于$L^2(\mathbb{R})$。
:::

::: exercise exr:ston-fractional {level=2}
证明@prop:ston-fractional。对于$x \in D(A)$，说明$\lVert x - e^{-tA} x \rVert \le \min(\lVert x \rVert, t \lVert A x \rVert)$，且函数$h_{a, b}$在$[a, b]$上的积分等于$h_{a, b}(A) x$；令$a \to 0$和$b \to \infty$，并应用@prop:ston-calculus-rules的第3部分。
:::

::: exercise exr:ston-weak-continuity {level=2}
设$U$满足@def:ston-unitary-group的条件，除了$t \mapsto \langle y, U(t) x \rangle$仅假设对所有$x$和$y$连续。证明$\lVert U(t) x - x \rVert^2 = 2 \lVert x \rVert^2 - 2 \operatorname{Re} \langle x, U(t) x \rangle$，并推得$U$是强连续的。该论证对收缩算子族是否成立？
:::

::: exercise exr:ston-ac-decay {level=2}
证明@prop:ston-ac-decay。对于$y = x \in \mathcal{H}_{ac}$，由@thm:radn-radon-nikodym写出$\mu_x = \rho \, d\lambda$，其中$\rho \in L^1(\mathbb{R})$，并用$\hat \rho$表示回波振幅。对一般的$y$进行极化。证明高斯函数$2^{1/4} e^{-\pi x^2}$在$-\frac{d^2}{dx^2}$下的振幅按$|2\pi t|^{-1/2}$衰减。
:::

::: exercise exr:ston-half-line {level=3}
在$L^2(0, \infty)$上，对$x > t$定义$(S(t) u)(x) = u(x - t)$，对$x < t$定义$0$，其中$t \ge 0$。证明每个$S(t)$都是等距变换但不是酉算子，$S(s + t) = S(s) S(t)$成立，且$t \mapsto S(t) u$连续。求$S(t)^*$。在$\{ u \in H^1(0, \infty) : u(0) = 0 \}$上定义$B = -i \frac{d}{dx}$。证明：对$u \in D(B)$有$(S(t) u - u)/t \to -u'$；$B$是闭的且对称，缺陷指数为$(1, 0)$（见@def:sadj-deficiency-indices）；$B$没有自伴扩张；且不存在$L^2(0, \infty)$上的酉群$U$，使得对所有$t \ge 0$都有$U(t) = S(t)$。
:::

::: exercise exr:ston-rage-pp {level=3}
证明@thm:ston-rage的第2部分。说明$\mathcal{H}_{pp}$是$A$的特征向量张成的闭线性包，并将$x \in \mathcal{H}_{pp}$写成$\sum_k c_k \varphi_k$，其中$\varphi_k$是正交归一特征向量，$\lambda_k$是相应的特征值。证明轨道落在满足$|a_k| = |c_k|$的$\sum_k a_k \varphi_k$构成的集合中，且该集合是紧的。由此推出：对于$L^2(\mathbb{R}^n)$上的$A = H$，当$R \to \infty$时，$\sup_t \lVert \chi_{\{|x| > R\}} e^{-itH} x \rVert \to 0$。
:::

::: exercise exr:ston-oscillator-core {level=3}
设 $H_n = -\Delta + 4\pi^2 |x|^2$ 在 $\mathcal{S}(\mathbb{R}^n)$ 上。已知 @prop:spub-oscillator 的 Hermite 函数之积 $\Phi_k(x) = e_{k_1}(x_1) \cdots e_{k_n}(x_n)$ 构成 $L^2(\mathbb{R}^n)$ 的一组标准正交基，并且设 $\bar H_n$ 为在基 $\Phi_k$ 下对角化的自伴算子，在其最大定义域上，满足 $\bar H_n \Phi_k = 2\pi (2|k| + n) \Phi_k$。利用 @thm:ston-core 证明 $\mathcal{S}(\mathbb{R}^n)$ 是 $\bar H_n$ 的核心，该算子是 $H_n$ 的扩张。然后利用含 $e^{2\theta} = 1/2\pi$ 和 @prop:ston-dilation 的伸缩 $U(\theta)$ 证明 $\mathcal{S}(\mathbb{R}^n)$ 是 $-\Delta + |x|^2$ 的闭包的核心，其特征值为 $2|k| + n$。
:::

::: exercise exr:ston-euler-rate {level=3}
证明@eq:ston-euler中的数$\delta_n$满足$\delta_n \le 1/n$，因此对每个$A \ge 0$和$t \ge 0$，有$\lVert (1 + \frac tn A)^{-n} - e^{-tA} \rVert \le \frac1n$。在$s = \sqrt n$处分段：当$s \le \sqrt n$时使用$0 \le s - n \log(1 + \frac sn) \le \frac{s^2}{2n}$；当$s \ge \sqrt n$时证明$(1 + \frac{1}{\sqrt n})^{-n} \le e^{1/2 - \sqrt n} \le \frac1n$。证明$n \delta_n \to 2 e^{-2}$。
:::

::: exercise exr:ston-strang-order {level=3}
设$A$和$B$有界且自伴，满足$S(\tau) = e^{i\tau A/2} e^{i\tau B} e^{i\tau A/2}$和$V(\tau) = e^{i\tau(A + B)}$。证明$S(\tau) - V(\tau) = O(\tau^3)$：展开到$\tau^2$阶项，其余项用幂级数尾部估计。由此推出，当$|t| \le 1$时$\lVert S(t/n)^n - V(t) \rVert \le C |t|^3 / n^2$成立，其中$C$依赖于$\lVert A \rVert + \lVert B \rVert$。说明为何$S(\tau) S(-\tau) = I$使$\log S(\tau)$在$\tau$较小时成为$\tau$的奇函数，从而其中不出现$\tau^4$阶的项。
:::

::: exercise exr:ston-stone-announcement {level=4 source=stone1932b}
本习题通过正定函数证明 Stone 论文[@stone1932b]中的定理。若对任意有限族$t_j$和$c_j$都有$\sum_{j, k} \overline{c_j} c_k \varphi(t_k - t_j) \ge 0$，则称$\mathbb{R}$上的函数$\varphi$是正定的。已知 Bochner 定理：连续正定函数$\varphi$可以写成$\int e^{it\lambda} \, d\mu(\lambda)$，其中有限正测度$\mu$是唯一的。

1. 设$U$为一个强连续的酉群。证明$\varphi_x(t) = \langle x, U(t) x \rangle$是连续且正定的，并得到测度$\mu_x$，满足$\mu_x(\mathbb{R}) = \lVert x \rVert^2$。
2. 极化得到复测度 $\mu_{y, x}$ 与 $\langle y, U(t) x \rangle = \int e^{it\lambda} \, d\mu_{y, x}$，并由 $\langle y, E(\Omega) x \rangle = \mu_{y, x}(\Omega)$ 定义 $E(\Omega)$。证明 $E(\Omega)$ 有界且自伴。
3. 由群的乘法关系及 Bochner 定理中测度的唯一性，证明$\mu_{y, U(s) x} = e^{is\lambda} \mu_{y, x}$，进而证明$E(\Omega) U(s) = U(s) E(\Omega)$和$E(\Omega) E(\Omega') = E(\Omega \cap \Omega')$。因此$E$是投影值测度。
4. 设 $A = \int \lambda \, dE(\lambda)$。证明 $U(t) = e^{itA}$。

与@thm:ston-stone的证明相比：每条路径如何使用$U$的连续性？
:::

::: exercise exr:ston-ruelle {level=4 source=ruelle1969}
设$H$在$L^2(\mathbb{R}^n)$上是自伴的，设$\chi_R$是$\{ |x| \le R \}$的指示函数，并假设对每个$R$，$\chi_R (H + i)^{-1}$都是紧的。Ruelle 用其态的运动刻画了两个谱子空间[@ruelle1969]。证明：
$$ \mathcal{H}_c = \Big\{ x : \lim_{T \to \infty} \frac1T \int_0^T \lVert \chi_R e^{-itH} x \rVert^2 \, dt = 0 \text{ for every } R \Big\} , \qquad \mathcal{H}_{pp} = \Big\{ x : \lim_{R \to \infty} \sup_{t} \lVert (1 - \chi_R) e^{-itH} x \rVert = 0 \Big\} . $$
对于$\subset$，仿照@ex:ston-sech-well的论证，并使用@exr:ston-rage-pp。对于$\supset$，写出$x = x_{pp} + x_c$，并证明$x$的条件传递到$x_{pp}$或$x_c$。
:::

::: exercise exr:ston-harmonic-split {level=2 compute=true}
利用`examples/N12/stone`中的函数`Evolve`，在长度为$L = 8$、取$N = 256$个点的盒状区域上，以$u(0, x) = e^{-\pi(x - 1)^2}$为初值求解$i u_t = -u_{xx} + 4\pi^2 x^2 u$。由@exr:ston-oscillator-period可知，在$t = \frac14$处的精确解为$-i e^{-\pi(x + 1)^2}$。计算在$t = \frac14$处、经过$n = 50, 100, 200, 400, 800$步的李步（Lie）与斯特朗步（Strang）的相对误差，以及在$t = \frac18$处、相对于经过$25600$步的斯特朗步，计算$n = 50, 100, 200, 400$的相对误差。求出阶数，并依据@eq:ston-lie-strang解释为何李步在$t = \frac14$处的阶数为$2$，在$t = \frac18$处的阶数为$1$。
:::

::: exercise exr:ston-exp-unitary {level=2 lean=true}
对于复希尔伯特空间上的有界自伴算子`a : H →L[ℂ] H`，用 Lean 与 Mathlib 证明`NormedSpace.exp (Complex.I • a)`是酉算子，且满足`selfAdjoint.expUnitary`。然后证明群律$U(s + t) = U(s) U(t)$，其中$U(t)$为`selfAdjoint.expUnitary (t • ⟨a, ha⟩)`，且满足`Commute.expUnitary_add`。
:::

## 谈一谈

- 解释为什么生成元的定义包含因子$i$，以及当$A$在上有界时（即上方有界时），$e^{tA}$会出现什么问题。
- @exr:ston-ruelle的两个定义与物理学家所说的束缚态和散射态相符吗？
- 项目：用`Evolve`，在屏障处发送@fig:ston-split-step，平均动量从$1$到$4$，并绘制透射质量随能量的变化。
