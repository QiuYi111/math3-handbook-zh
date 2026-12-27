---
title: 本章小结
---

- 弱最大值原理：设$U$有界，$b$有界且$Lu \le 0$。则对$c = 0$有$\max u = \max_{\partial U} u$，对$c \ge 0$有$\max u \le \max_{\partial U} u_+$（@thm:emx-weak）。对于$c < 0$，该结论可能不成立（@ex:emx-sine）。它给出比较性、唯一性（@cor:emx-comparison）以及上界$|u| \le \max_{\partial U} |u| + C \sup |f|$（@prop:emx-bound）。
- 霍普夫引理：在边界上取得最大值且存在内切球时，法向导数为正（@lem:emx-hopf）。若最大值是$0$，则$c$的符号无关紧要。
- 强最大值原理：在连通的$U$中，若最大值$M$在内部点处取得，则必有$u = M$：对$c = 0$、对$c \ge 0$和$M \ge 0$均成立，或对$M = 0$成立（@thm:emx-strong）。因此，上解$u \ge 0$为正或为$0$（@cor:emx-positive）。
- 无论$c$的符号如何，只要在$\bar U$上存在正超解，就可得到该原理（@prop:emx-supersolution）。在狭长域中存在这样的超解（@prop:emx-narrow）。对$-\Delta + c$，小体积已足够（@prop:emx-small-volume）。
- 对于系数有界的散度型方程，当$c \ge 0$时，该原理在$H^1(U)$中成立（@thm:emx-weak-solutions）。因此，对每个$\ell \in H^{-1}(U)$，方程$Lu = \ell$在$H_0^1(U)$中恰有一个弱解（@cor:emx-solvability）。
- $\zeta^2 |\nabla u|^2 + \lambda u^2$ 的最大原理限制了球内梯度的大小（@prop:emx-bernstein）。
- 在一个球内，方程$-\Delta u = f(u)$满足$u = 0$的正解是径向的，并且在利普希茨函数$f$下单调递减（@thm:emx-moving-planes）。在环域中这一结论不成立（@fig:emx-annulus）。
- 在次解与超解按正确顺序之间存在一个解，且迭代法可找到最小解和最大解（@thm:emx-iteration）。对于$\mu > 0$，逻辑方程有正解当且仅当$\mu > \lambda_1$（@prop:emx-logistic）。
- 带有正确符号的矩阵具有最大原理（@prop:emx-discrete）。中心差分在$|b| h \le 2$情况下恰好具有最大原理。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L_0$ | 运算符 $L$ 去掉其最后一项 $cu$ | @sec:emx-weak |
| $C_n$ | 波纳卡尔不等式中的体积常数 | @sec:emx-negative |
| $\Sigma_\lambda$ | 球或区域的帽部，其中 $x_1 > \lambda$ | @sec:emx-moving-planes |
| $x^\lambda$ | $x$ 在平面 $x_1 = \lambda$ 上的镜像 | @sec:emx-moving-planes |
| $w_\lambda$ | 兰兰在帽上的函数 $u(x^\lambda) - u(x)$ | @sec:emx-moving-planes |
| $\underline u$ | 下解，低于我们所寻求的解 | @sec:emx-iteration |
| $\bar u$ | 上解，位于我们所寻求的解之上 | @sec:emx-iteration |
| $L_h$ | 差分格式的矩阵以步长 $h$ | @sec:emx-computing |
