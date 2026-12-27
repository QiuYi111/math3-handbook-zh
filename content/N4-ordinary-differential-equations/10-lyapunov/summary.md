---
title: 本章小结
---

- 平衡点$\mathbf{p}$是稳定的，如果从它附近出发的解对所有$t \ge 0$都保持在其附近（@def:lyap-stable）；它是渐近稳定的，如果它稳定且附近的解趋于它（@def:lyap-asymptotic）。否则它是不稳定的。对于平面线性系统，特征值起决定作用（@ex:lyap-linear-cases）。也可能有吸引但不稳定的情况（@ex:lyap-attract）。
- $V$沿解的导数为$\dot V = \nabla V \cdot \mathbf{f}$（@eq:lyap-vdot），无需解方程即可算出。李雅普诺夫函数除在$\mathbf{p}$外为正，并满足$\dot V \le 0$（@def:lyap-function）。它使$\mathbf{p}$稳定（@thm:lyap-stability）。单摆的能量是第一个例子（@ex:lyap-pendulum）。
- 若严格李雅普诺夫函数满足在远离$\mathbf{p}$处$\dot V < 0$，则它使$\mathbf{p}$渐近稳定（@thm:lyap-asymptotic）。在紧子水平集$V \le c$上，若$V$是严格负的，则该子水平集位于吸引域内（@def:lyap-basin，@prop:lyap-sublevel）。@alg:lyap-basin在网格上估计吸引域。
- 对于矩阵$A$，每一个特征值的实部都是负的，当且仅当李雅普诺夫方程$A^{\mathsf T} P + PA = -Q$对某个正定矩阵$Q$有正定解（@thm:lyap-equation）。线性化所对应的解在平衡点附近给出一个二次严格李雅普诺夫函数（@cor:lyap-linearization）。@alg:lyap-solve把该方程作为线性系统来求解。
- 有界解的极限点构成一个非空紧不变集（@lem:lyap-limit-set）。拉萨勒不变性原理：设紧集是正不变的，且在其上$\dot V \le 0$，则解趋向于$\{ \dot V = 0 \}$中最大的不变集（@thm:lyap-lasalle）。当除$\{ \mathbf{p} \}$外没有其他轨道位于$\{ \dot V = 0 \}$中时，平衡点是渐近稳定的（@cor:lyap-lasalle-asymptotic），阻尼摆就是一例（@ex:lyap-damped-pendulum）。
- 在梯度系统$\mathbf{x}' = -\nabla V$中，函数$V$沿每个非常数解严格递减，不存在周期轨道，孤立的严格极小点是渐近稳定的（@def:lyap-gradient-system，@prop:lyap-gradient）。在哈密顿系统$\mathbf{x}' = J \nabla H$中，函数$H$沿解保持不变，$H$的严格极点是稳定的，但不是渐近稳定的（@def:lyap-hamiltonian，@prop:lyap-hamiltonian）。
- 切塔耶夫定理用这样一个函数证明不稳定性：该函数在到达$\mathbf{p}$的区域$G$上为正且在区域内递增，并且在区域边界上$V = 0$（@thm:lyap-chetaev）。倒立摆是不稳定的，可用$V = uv$证明（@ex:lyap-inverted-pendulum）。
- 没有通用的方法可以求出李雅普诺夫函数。能量、由李雅普诺夫方程得到的二次型，以及计算出的吸引域，给出的区域大小各不相同；而计算出的吸引域只是一种估计，不是证明。
