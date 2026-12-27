---
title: 本章小结
---

- 公式$-i \frac{d}{dx}$在$(0, 1)$上给出$C_c^\infty(0, 1)$上的对称算子，其闭包的谱是整个平面；还给出一族自伴算子$A_\theta$，满足条件$u(1) = e^{i\theta} u(0)$，特征值为$\theta + 2\pi k$（@sec:sadj-opening）。
- 稠定算子的伴随算子是闭的，其图是$(J \Gamma(A))^\perp$（@prop:sadj-adjoint-graph）；$A$可闭当且仅当$D(A^*)$稠密，此时$\bar A = A^{**}$（@thm:sadj-closable）。此外$\ker A^* = (\operatorname{ran} A)^\perp$。
- 对称算子满足$A \subset A^*$，自伴算子满足$A = A^*$。自伴算子在对称算子中是极大的（@prop:sadj-maximal）。对称算子$A$自伴当且仅当$\operatorname{ran}(A \pm i) = \mathcal{H}$（@thm:sadj-basic-criterion）。自伴算子的谱是实的，且$\lVert R(z) \rVert \le \frac{1}{|\operatorname{Im} z|}$。
- 实乘法算子、$H^1(\mathbb{R})$上的$-i \frac{d}{dx}$和$H^2(\mathbb{R}^n)$上的$-\Delta$都是自伴的；$C_c^\infty(\mathbb{R})$上的振子本质自伴；一个实点$\lambda$只要$\operatorname{ran}(A - \lambda) = \mathcal{H}$就够了（@prop:sadj-real-point）。
- 缺陷子空间$K_\pm = \ker(A^* \mp i)$衡量闭对称算子离自伴有多远；且$D(A^*) = D(A) \oplus K_+ \oplus K_-$（@thm:sadj-von-neumann-formula）。对称算子的凯莱变换是等距映射，恰对自伴算子是酉的（@prop:sadj-cayley）。
- 闭对称算子的自伴扩张对应从$K_+$到$K_-$的酉映射，存在当且仅当$n_+ = n_-$（@thm:sadj-extensions）。$(0, 1)$上的动量算子有一整圆这样的扩张，$(0, \infty)$上没有；$(0, 1)$上的$-\frac{d^2}{dx^2}$有一族自伴扩张，实维数为$4$，含狄利克雷、诺伊曼、周期和罗宾条件。
- 与共轭对易的对称算子指标相等，所以有自伴扩张（@thm:sadj-von-neumann-conjugation），每个实 Sturm-Liouville 算子都是如此。
- 对$(0, \infty)$上的$\tau = -\frac{d^2}{dx^2} + q$，要么$\tau u = z u$的每个解对每个$z$都平方可积，要么当$\operatorname{Im} z \ne 0$时恰有一个解（差一个常数倍）（@thm:sadj-weyl-alternative）。极限点情形下，$\infty$处不需要条件（@cor:sadj-weyl-self-adjoint）。$q$有下界时成立，对$q = -x^4$不成立；$\frac{c}{x^2}$的端点$0$是极限点当且仅当$c \ge \frac{3}{4}$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $J$ | 两份$\mathcal{H}$上的映射$(x, y) \mapsto (-y, x)$ | @sec:sadj-adjoint |
| $K_+$, $K_-$ | 缺陷子空间 $\ker(A^* - i)$ 和 $\ker(A^* + i)$ | @sec:sadj-deficiency |
| $n_+$, $n_-$ | 缺陷指数，$K_+$和$K_-$的维数 | @sec:sadj-deficiency |
| $V$ | 对称算子的凯莱变换 | @sec:sadj-deficiency |
| $C$ | 一个共轭 | @sec:sadj-conjugation |
| $\tau$ | 表达式 $-u'' + q u$ | @sec:sadj-weyl |
