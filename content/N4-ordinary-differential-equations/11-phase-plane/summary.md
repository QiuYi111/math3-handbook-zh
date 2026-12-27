---
title: 本章小结
---

- 平面自治系统@eq:phpl-system的轨道是点、闭曲线和单射曲线，它们从不交叉。相图标出平衡点及其类型、零轨线，以及进入和离开鞍点的轨道。程序从初始点网格（@alg:phpl-portrait）绘制相图，但网格会漏掉分界线，分界线必须从鞍点出发追踪（@ex:phpl-duffing，@fig:phpl-duffing）。
- 零轨线$\{ f = 0 \}$和$\{ g = 0 \}$（@def:phpl-nullcline）把平面分成若干区域，在每个区域内$x$和$y$沿每条解单调变化。一条留在某个区域内且有界的解会收敛，其极限是平衡点（@prop:phpl-monotone）。在竞争物种的例子中，零轨线决定哪个物种获胜（@ex:phpl-competition）。
- 在保守系统$x'' = -V'(x)$（@def:phpl-conservative）中，能量$E = \frac12 y^2 + V(x)$保持不变，相图关于$x$轴对称；满足$V'(c) = 0$和$V''(c) < 0$的点是鞍点（@thm:phpl-energy）。势函数$V$的“势阱”中布满了闭轨道，其周期由积分@eq:phpl-period给出（@prop:phpl-period）；若$V$是严格极小值且$V'' > 0$，则该点是中心（@cor:phpl-minimum）。单摆的周期随振幅增大而增大（@fig:phpl-period）。
- Lotka-Volterra系统@eq:phpl-lotka-volterra的第一积分为$H$，由@eq:phpl-lv-integral给出。第一象限内的每条轨道都是围绕$\mathbf{p} = (c/d, a/b)$的闭轨道，其周期平均值分别为$c/d$和$a/b$（@thm:phpl-lotka-volterra）。这些闭轨道很脆弱：加一个很小的逻辑增长项就会破坏它们。
- 闭合曲线的绕数是场沿该曲线转动的圈数（@def:phpl-index-curve），它由积分@eq:phpl-index-integral给出，也可通过累加转过的角度（@alg:phpl-index）来计算。在不经过零点的前提下，曲线或场的变形不会改变绕数（@thm:phpl-index-homotopy），因此绕数非零的圆周包围一个平衡点（@cor:phpl-index-disc）。
- 孤立平衡点的指数等于围绕它的一个小圆的绕数（@def:phpl-index-equilibrium）。当这个行列式不为$0$时，它等于$\operatorname{sign} \det D\mathbf{f}(\mathbf{p})$，所以鞍点的指数为$-1$，节点、焦点或中心的指数为$+1$（@prop:phpl-index-types）。曲线的指数等于其内部所有平衡点指数之和（@thm:phpl-index-sum）。
- 闭合轨道的指数为$1$，所以它包围的平衡点指数之和为$1$（@thm:phpl-orbit-encloses）。该证明用到切线转向定理（@lem:phpl-hopf）。因此闭合轨道不能只包围鞍点，竞争物种不会振荡（@ex:phpl-competition-no-cycle）。
- 梯度系统没有闭合轨道（@prop:phpl-gradient-no-cycle）。如果$\operatorname{div}(B \mathbf{f})$在一个没有“孔”的区域内不变号，那么该区域内没有闭合轨道（@def:phpl-dulac，@thm:phpl-dulac）。摩擦排除了Duffing振子的周期解，函数$1/(xy)$排除了带逻辑增长项的猎物种群的周期解。在环状区域中，这一判据仍允许存在一条围绕孔洞的闭合轨道（@pit:phpl-dulac-holes）。
