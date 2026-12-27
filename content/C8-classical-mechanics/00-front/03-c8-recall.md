---
title: C8 回顾的 N4 和 G4 中的内容
---

N4、G4 以及本书所依赖的其他各卷中已经定义过的内容，本书不再重复定义。本页列出本书回顾的内容，每组概念用一小段说明，按各章首次用到它们的顺序排列。每段都写出前面各卷的标签，便于你直接查阅相应的定义或定理。本页最后列出贯穿全书的系统。一个简短的 Python 程序核对了本页的每一个数值。

## 自第一章起使用

**流与首次积分。** N4 证明了：只要 $\mathbf{f}$ 局部利普希茨（@thm:exu-picard-lindelof），$\mathbf{x}' = \mathbf{f}(\mathbf{x})$ 对每个初值都在局部恰有一个解。这些解构成流 $\varphi_t$（@def:exu-flow，@thm:exu-flow），其曲线是轨道（@def:exu-orbit）。平衡点是 $\mathbf{f}$ 的零点（@def:foe-equilibrium）。首次积分是满足 $\nabla H \cdot \mathbf{f} = 0$ 的函数 $H$，因此它沿每个解为常数（@def:exu-first-integral）。每一章都用到这些术语。

**质量、速度和周期。** 中小学各卷定义了质量（S4）、转点的角速度（@def:rad-angular-speed）和周期函数的周期（@def:wav-periodic）。第 1 章用它们描述点的运动。

**质心与转动惯量。** N2 定义了带密度的物体的质心及其关于某轴的转动惯量（@def:centre-of-mass，@def:moment-of-inertia）。第 1 章使用质点系的质心，第 6 章用这些转动惯量构造惯性张量。

**保守场。** 一个场 $\mathbf{F}$ 在函数 $f$ 的势（@def:conservative-field）满足 $\mathbf{F} = \nabla f$ 时称为保守场。其曲线积分仅取决于端点（@thm:conservative-iff-path-independent）。第一章将力取为 $-\nabla U$，并证明总能量保持不变。

**平面中的保守系统。** N4 研究了势能为 $V$ 的 $x'' = -V'(x)$（@def:phpl-conservative）。能量是一个首次积分（@thm:phpl-energy）。闭轨道的周期由一个积分给出（@prop:phpl-period），而 $V$ 的一个极小值点是一个中心（@cor:phpl-minimum）。相图显示平面系统的轨道（@sec:lsys-planar）。分界线是一条趋向鞍点的轨道（@sec:phpl-portraits）。第 1、7、10 章以这种形式使用摆。

**叉积。** A1 在 $\mathbb{R}^3$ 中定义了 $\mathbf{u} \times \mathbf{v}$（@def:cross-product）。第一章用它构造角动量 $M = m \, \mathbf{x} \times \mathbf{x}'$，第六章用它构造刚体的角速度。

**圆锥曲线。** S24 用两个焦点定义椭圆（@def:con-ellipse），用一个焦点和一条准线定义偏心率（@def:fdx-conic），并给出以极点为焦点的圆锥曲线的极坐标方程（$r = ep/(1 - e \cos\theta)$）（@thm:plr-conic）。第一章用这种形式求出开普勒轨道。第三章使用摆线（@def:pmc-cycloid）和参数曲线（@def:pmc-curve）。

**龙格-库塔方法。** N4 给出了经典的四阶方法（@alg:foe-rk4，@prop:dep-rk4-order）。第1、2章和第4章的程序都使用它，第8章把它与辛方法进行比较。

## 从第二章开始使用

**子流形与水平集。** 设 $c$ 是 $F$ 的一个正则值，意思是在 $F^{-1}(c)$ 的每一点（@def:sie-regular-value），$dF$ 都是满射。这时 $F^{-1}(c)$ 是一个嵌入子流形（@def:sie-embedded-submanifold，@thm:sie-regular-level-set）。如果 $dF$ 在某一点不是满射，这一点就称为这个光滑映射的临界点（@def:sie-critical-point）。第二章把约束系统的位形看作一个水平集，第十章把积分的水平集看作环面。

**拉格朗日乘子。** N2 定义了约束问题的拉格朗日乘子和拉格朗日函数（@def:lagrange-multiplier），并证明了多个约束下的乘子法则（@thm:lagrange-several-constraints）。这里的拉格朗日函数不是第二章的拉格朗日量。第二章把乘子看作约束力，第三章把它们用于约束变分问题。

**切丛与余切丛。** 切丛 $TM$ 包含 $M$ 上所有点的速度（@def:tgt-tangent-bundle）。余切空间 $T_p^*M$ 是 $T_pM$ 的对偶，其中的元素是余向量（@def:tgt-cotangent-space）。这些余向量构成余切丛 $T^*M$（@def:tgt-cotangent-bundle）。第二章的拉格朗日量定义在 $TQ$ 上，第七章的哈密顿函数定义在 $T^*Q$ 上。

**度量与凯利场。** 黎曼度量是在每个切空间上的光滑内积（@def:tlie-riemannian-metric）。李导数衡量张量沿流的改变（@def:tlie-lie-derivative），凯利场使度量保持不变（@def:tlie-killing）。第二章的动能是 $Q$ 上的一个度量。第三章用它的长度，第五章用它的凯利场。

**弗罗贝尼乌斯定理。** 如果一个分布中任意两个场的括号仍在这个分布中，就称这个分布是对合的（@def:frb-involutive）。弗罗贝尼乌斯定理指出，这恰好等价于该分布是可积的（@def:frb-integrable，@thm:frb-frobenius）。第二章用它区分对速度的约束和对位置的约束，第十章再次使用它。

## 自第三章起使用

**临界点与凸函数。** N2 在 $\mathbb{R}^n$ 中定义了临界点（@def:critical-point）和凸函数（@def:convex-function-rn），并给出了二阶导数判别法（@thm:second-derivative-test-rn）。第三章讨论作用的临界点何时是极小值。第七章用凸性来研究勒让德映射，第十章用 N2 的环面（@sec:surf-parametrized）。

## 从第四章开始使用

**线性化。** 在平衡点 $\mathbf{p}$ 处的线性化是 $\mathbf{y}' = D\mathbf{f}(\mathbf{p}) \mathbf{y}$（@def:lzn-linearization）。它决定双曲平衡点附近的相图（@thm:lzn-hartman-grobman），但不能决定中心附近的相图（@prop:lzn-center-fails）。第四章在势能的极小值处作线性化，第六章在稳定旋转处作线性化。

**稳定性。** N4 定义了稳定平衡点（@def:lyap-stable），并证明了李雅普诺夫定理和切塔耶夫定理（@thm:lyap-stability，@thm:lyap-chetaev）。它在 $\mathbb{R}^{2m}$ 中把哈密顿系统定义为 $\mathbf{x}' = J \nabla H(\mathbf{x})$，并证明了 $H$ 是第一积分（@def:lyap-hamiltonian，@prop:lyap-hamiltonian）。第四、六、七章都用到这些内容。

**平面线性系统。** 迹和行列式决定 $\mathbf{x}' = A\mathbf{x}$ 中原点的类型（@thm:lsys-classification），其中中心和鞍点是两种情形（@def:lsys-center，@def:lsys-saddle）。受迫振子的振幅有共振曲线（@prop:lsys-resonance）。第4章和第11章用到这些结论。

**Floquet 理论。** 周期线性系统有单值矩阵（@def:lvar-monodromy）和 Floquet 乘子（@thm:lvar-floquet，@def:lvar-floquet-multiplier）。当迹满足 $|\Delta| < 2$ 时，希尔方程稳定；当 $|\Delta| > 2$ 时不稳定（@thm:lvar-hill）。马蒂厄方程有稳定性图（@alg:lvar-mathieu-chart）。第四章用它们研究参数共振。

**对称矩阵。** 实对称矩阵有一组标准正交的特征向量（@thm:spectral-real），也就是它的主轴（@cor:principal-axes）。瑞利商介于最小特征值和最大特征值之间（@def:rayleigh-quotient，@thm:rayleigh）。第四章用它们求简正模态，第六章用它们求主转动惯量。

**线性代数的形式。** A2 定义了对称形式的符号差（@def:form-signature），并证明了交错形式有辛基，所以它的秩是偶数（@def:form-symplectic-basis，@thm:form-symplectic-basis）。第四章用到符号差，第八章用辛基处理达布定理的线性情形。

**波。** S19 给出了振幅和正弦曲线的名称（@def:wav-amplitude，@def:wav-sinusoid）。第四章把每个简正模态都写成一个正弦曲线。

## 自第五章开始使用

**李群。** G4 定义了李群（@def:lgp-lie-group）、李代数（@def:lgp-lie-algebra）、单参数子群（@def:lgp-one-parameter-subgroup）和指数映射（@def:lgp-exponential）。$G$ 在 $M$ 上的光滑作用（@def:lgp-smooth-action）把李代数中的每个元素变成一个 $M$ 上的场，这个场就是它的无穷小生成元（@sec:lgp-actions）。$SO(3)$ 的李代数是 $\mathbb{R}^3$，并带有叉积（@prop:lgp-so3-cross）。罗德里格斯公式给出了它的指数映射（@prop:lgp-rodrigues），而 $S^3$ 把 $SO(3)$ 覆盖两次（@thm:lgp-su2-so3）。第五章在这些内容的基础上构造动量映射，第六章用它们让刚体旋转。

## 自第七章开始使用

**相空间中的体积。** 变分方程是沿解的线性化（@def:dep-variational）。刘维尔公式表明，$\det D\varphi_t$ 等于散度积分的指数（@thm:dep-liouville），所以无散度的流保持体积（@prop:dep-volume）。第七章由它证明刘维尔定理，第八章再次使用变分方程。

**微分形式与辛形式。** G4 定义了内乘（@def:dfm-interior-product），并证明了形式上的 Cartan 公式 $\mathcal{L}_X = d \, i_X + i_X \, d$（@thm:dfm-cartan）。在 $T^*M$ 上，它构造了自然一形式（@def:dfm-tautological-form）和辛形式（@def:dfm-symplectic-form）。哈密顿向量场由 $i_{X_H}\omega = dH$ 确定（@def:dfm-hamiltonian-field），它的流保持 $H$ 和 $\omega$ 不变（@thm:dfm-hamiltonian-flow）。第7、8、10章都建立在这些结论之上。

**积分。** 体积形式是处处不为零的顶形式（@def:stk-volume-form）。斯托克斯定理表明 $\int_M d\omega = \int_{\partial M} \omega$（@thm:stk-stokes）。德拉姆群 $H^1(T^2)$ 的基是 $[d\theta], [d\varphi]$（@def:drc-de-rham-group，@prop:drc-torus）。第七章用到刘维尔体积，第十章把作用量看作回路上的积分。

**向量场与流。** G4 构造了向量场的流（@def:vff-flow），并证明了紧流形上的向量场是完备的（@def:vff-complete，@thm:vff-compact-complete）。环面上的克朗内克流在斜率无理时稠密（@prop:vff-kronecker）。两个完备向量场的括号为零，当且仅当它们的流可交换（@def:vff-lie-bracket，@thm:vff-commuting-flows）。在向量场不为零的点附近，可以用一个坐标卡把它写成 $\partial/\partial x^1$（@thm:vff-flow-box）。第7、8、10章都用到这些结论。

## 自第10章开始使用

**周期轨道。** N4 定义了周期轨道（@def:pbt-periodic-orbit）和周期轨道的庞加莱映射（@def:pbt-poincare-map）。第十章和第十一章用到它们，第十一章画出了受击转子的庞加莱映射。

## 贯穿全书的系统

书中贯穿了六个系统。

- **单摆** $H = p^2/2 - \cos q$。振幅为 $\pi/2$ 时，它的周期为 $4K = 7.416299$，其中 $K = 1.854075$；而小摆动时的周期为 $2\pi = 6.283185$。它的分界线 $p = \pm 2\cos(q/2)$ 围出面积为 16 的区域，所以其上的作用量为 $16/(2\pi) = 8/\pi = 2.546479$。第1、2、3、4、7、8、10和11章都用到它。
- **谐振子** $H = (p^2 + q^2)/2$。其所有运动的周期均为 $2\pi$。第3、4、5、7、8、9、10和11章均使用它。
- **开普勒轨道**，取 $GM = 1$，从距中心 1 处以速度 1.2 沿垂直于半径的方向出发。它的能量为 $E = -0.28$，半长轴为 $a = -1/(2E) = 1.785714$，离心率为 $e = 0.44$。周期为 $2\pi a^{3/2} = 14.9933$。它到中心的距离在 $a(1 - e) = 1$ 和 $a(1 + e) = 2.571429$ 之间变化。第1、3、5、7、8、9和10章都用到它。
- **双摆**，两摆的质量和长度都相等，且 $g/l = 1$。它的位形空间是环面 $T^2$。在最低位置附近，它的简正频率为 0.765367 和 1.847759，是 $\nu^2 = 2 \mp \sqrt{2}$ 的根。第2章、第4章和第10章用到它。
- **自由刚体**，主转动惯量为 $(I_1, I_2, I_3) = (1, 2, 3)$。它的位形空间是 $SO(3)$。绕最小转动惯量和最大转动惯量轴的旋转是稳定的。绕中间轴以角速度 1 旋转则不稳定：小误差按 $e^{0.577350 \, t}$ 增长，其中 $0.577350 = 1/\sqrt{3}$。第2、6、10章用到它。
- **球面单摆**，即球面上的一点在重力作用下的运动。它的位形空间是球面 $S^2$，能量和关于竖直轴的角动量 $M_z$ 是它的积分。第2、5、7章用到它。
