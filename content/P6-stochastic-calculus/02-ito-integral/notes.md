---
title: 补充阅读
---

## 历史

维纳于1923年在连续路径上建立了测度[@wiener1923]。Paley、维纳和Zygmund于1933年为确定性的$f$定义了$\int f \, dB$：先对光滑的$f$作分部积分，再在$L^2$中取极限[@paley1933b]；这就是第2.6节的维纳积分。伊藤于1944年定义了不使用未来信息的随机被积函数的积分，采用第2.1节的左和与第2.2节的等距关系[@ito1944]。Doob 1953年的著作把积分推广到平方可积鞅$M$，其中$\mathbb{E}[(M_t - M_s)^2 \mid \mathcal{F}_s]$是确定的[@doob1953]。Kunita和Watanabe于1967年处理了所有平方可积鞅。他们把这类鞅构成的空间看作希尔伯特空间，引入协变和@thm:qvs-kunita-watanabe中的不等式，并用@eq:itoi-characterization刻画积分[@kunitawatanabe1967]。通过Riesz-Fréchet定理对@thm:itoi-integral的证明沿用了他们的思路。

Wong和Zakai于1965年证明，用$B$的多边形逼近驱动的普通积分和方程，其极限带有一个修正项[@wongzakai1965]。斯特拉托诺维奇于1966年定义了他的对称积分[@stratonovich1966]。使用这种积分时，Wong和Zakai的极限不需要修正项，链式法则也和普通的一样。

## 后续安排

第3章证明伊藤公式，即伊藤积分的链式法则，并由此得到斯特拉托诺维奇的链式法则和第2.7节的收敛$\int F'(B^n) \, dB^n \to \int F'(B) \circ dB$。第4章用括号$\langle H \cdot M \rangle = \int H^2 \, d\langle M \rangle$证明 Lévy 刻画以及Burkholder、Davis和Gundy的不等式。第5章赋予@eq:itoi-wong-zakai这类方程意义并求解，还证明@ex:itoi-ou中的过程解$dX = -X \, dt + dB$。第8章证明本章结论的逆命题：布朗滤流中的每个平方可积鞅都是一个常数加上$\int H \, dB$，其中$H$是某个被积函数。对N7而言，这个积分是希尔伯特空间之间等距映射的例子：先定义在稠密子空间上，再延拓；@prop:itoi-wiener-gaussian把$L^2([0, \infty))$与由$B$生成的高斯空间等同起来。

第9章对Tanaka公式中@ex:itoi-sign的$\mathbf{1}_{\{B > 0\}}$这类过程进行积分。在那里，$|B|$与$\int \operatorname{sgn}(B) \, dB$之差是$B$在$0$处的局部时。第11章把交易策略的收益写成伊藤积分，如第2.1节所示。选择左端点正体现交易者看不到未来。规划中的P11卷《随机偏微分方程》对时空白噪声积分。只要选定一个二阶项，它的粗糙路径就能逐条路径地赋予$\int B \, dB$意义。该二阶项的两种自然选择分别给出本章的伊藤积分和斯特拉托诺维奇积分。

## 其他参考书

[@karatzasshreve1991，第3.2节]通过简单过程和等距关系构造$L^2(M)$上的积分，并把协变刻画作为命题证明。[@revuzyor1999，第IV章]把@thm:itoi-integral的刻画作为定义，本章也是如此。[@legall2016，第5章]证明了同样的刻画，并以更简洁的形式把积分推广到连续半鞅。

Mathlib 包含$\mathbb{R}$上的高斯分布（`ProbabilityTheory.gaussianReal`）、高斯过程（`ProbabilityTheory.IsGaussianProcess`）以及滤流的可预测σ-代数（`MeasureTheory.Filtration.predictable`），但在本卷所用的版本中还没有随机积分，也没有伊藤等距[@mathlib2026]。在 Mathlib 之外，Degenne、Ledvinka、Marion 和 Pfaffelhuber 用 Lean 构造了布朗运动[@degenneledvinkamarionpfaffelhuber2025]；Coelho 在他们的工作基础上，把$[0, T]$上关于布朗运动的伊藤积分构造成等距映射[@coelho2026]。截至 2026-12-24，这两项工作都是预印本，未经同行评审。@exr:itoi-discrete-ito在 Lean 中证明了@eq:itoi-left-identity背后的代数恒等式。
