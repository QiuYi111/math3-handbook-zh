---
title: 当无解时
---

## 一个弯曲方向错误的圆

对于环形区域，我们没有找到高于高度$\operatorname{arcosh} R$的*径向*薄膜。也许存在另一种薄膜？如果内边界值变化，是否可能有一种只在一侧较高的薄膜？下一个命题给出了所有解的统一上界。它只使用外圆上的值，不使用其他数据。

::: proposition prop:eql-annulus (不依赖内环的界)
设 $U = \{ x \in \mathbb{R}^2 : 1 < |x| < R \}$。设 $u \in C^2(U)$满足最小曲面方程，设 $u$在 $\{ 1 < |x| \le R \}$上连续，且设 $u \le 0$对 $|x| = R$成立。则
$$ u(x) \le \operatorname{arcosh} R - \operatorname{arcosh} |x| \qquad \text{for } 1 < |x| \le R . $$ {#eq:eql-annulus}
:::

::: proof
设$1 < \varrho < R$。满足$c = \varrho$的薄膜@eq:eql-catenoid是
$$ v_\varrho(x) = \varrho \, \Big( \operatorname{arcosh} \frac R\varrho - \operatorname{arcosh} \frac{|x|}\varrho \Big) , \qquad \varrho \le |x| \le R . $$
它对$0$而言是$|x| = R$，在$|x| = \varrho$处的斜率为$-\infty$。设$m$为环形区域$\varrho < |x| < R$边界上的$u - v_\varrho$的最大值。由@thm:eql-comparison可知，在该环形区域内$u \le v_\varrho + m$成立。假设$m > 0$。由于$u - v_\varrho \le 0$在$|x| = R$上成立，存在一点$x_1$，满足$|x_1| = \varrho$和$u(x_1) = v_\varrho(x_1) + m$。对于$s > 0$和$e = \frac{x_1}{\varrho}$，我们得到
$$ \frac{u(x_1 + se) - u(x_1)}{s} \le \frac{v_\varrho(x_1 + se) - v_\varrho(x_1)}{s} . $$
当$s \to 0$时，右边趋于$-\infty$。左边趋于$\nabla u(x_1) \cdot e$，它是一个有限数，因为$x_1$是$U$中的点。这是矛盾。所以$m \le 0$和$u \le v_\varrho$在$\varrho \le |x| \le R$上成立。我们令$\varrho \to 1$。
:::

设$u$是在$\bar U$上连续的解。则$u \le \operatorname{arcosh} R$在内圆上成立。因此，若外圆上的导线是平的，而内圆上的导线在某一点高于$\operatorname{arcosh} R$，则狄利克雷问题无解。

垂直斜率是证明成立的关键。比较函数具有垂直斜率，解在其处永远无法与它相切。在调和问题中不存在这样的函数。

::: corollary cor:eql-puncture (一个点无法撑起薄膜)
设$u \in C^2$在平面内对$0 < |x| < R$满足最小曲面方程，设$u$在$0 < |x| \le R$上连续，且$u \le 0$在$|x| = R$上成立。则$u \le 0$。
:::

::: proof
设$0 < \varepsilon < R$。函数$\frac1\varepsilon u(\varepsilon x)$对$1 < |x| < \frac R\varepsilon$满足方程。由@prop:eql-annulus得$u(x) \le \varepsilon \operatorname{arcosh} \frac R\varepsilon - \varepsilon \operatorname{arcosh} \frac{|x|}\varepsilon$对$|x| > \varepsilon$成立。当$\varepsilon$时，两项都趋于$0$，因为$\operatorname{arcosh} s \le \log 2s$。
:::

对$u$在$0$附近没有任何假设。调和函数$\log \frac{R}{|x|}$表明$\Delta u = 0$允许奇点存在。肥皂膜从针尖滑落。

::: remark rem:eql-jenkins-serrin (哪些区域是好的)
设$U \subset \mathbb{R}^n$有界，且其边界属于类$C^2$。$\partial U$的*平均曲率*是其主曲率的平均，对球面为正。Jenkins 和 Serrin 于 1968 年找到了精确条件 [@jenkinsserrin1968]。最小曲面方程的 Dirichlet 问题对所有属于类$C^2$的边界值有解，当且仅当$\partial U$的平均曲率处处非负。在平面上，如果$U$连通，这意味着$U$是凸的。在空间中，这一条件更弱。取一个实心环，其中心线是半径为$\varrho_1$的圆，横截面是半径为$\varrho_2$的圆盘。它不凸，但当$\varrho_1 \ge 2 \varrho_2$时其表面的平均曲率处处非负。@exr:eql-serrin给出了存在性部分的证明。在那里，曲面障碍取代了@sec:eql-boundary-gradient中的平面。
:::

## 过强的右端项

区域不是唯一可能的障碍。在$1$维时，每个区域都是区间，因此是凸的，但下面的问题仍可能无解。

::: example ex:eql-one-dimension (一座桥断裂了)
考虑$-u'' = 1 + (u')^2$在$(0, \ell)$上满足$u(0) = u(\ell) = 0$。函数$\theta = \arctan u'$的导数为$\frac{u''}{1 + (u')^2} = -1$。所以$\theta(x) = a - x$和$u(x) = \log \cos(x - a) + b$。两个边界值仅在$a = \frac \ell2$时相等。角度$\theta$在$(0, \ell)$中必须保持在$- \frac\pi2$与$\frac\pi2$之间，因此需要$\ell \le \pi$。当$\ell < \pi$时，解为
$$ u(x) = \log \frac{\cos(x - \ell/2)}{\cos(\ell/2)} , \qquad \max u = - \log \cos \frac \ell2 . $$ {#eq:eql-one-dimension}
当$\ell = \pi$时，函数$\log \cos (x - a)$无界，因而无解。当$\ell \to \pi$时，$u$的最大值趋于无穷。当$\ell = 3$时，它是$2.65$；当$\ell = 3.1$时，它是$3.87$。
:::

这里方案的第一步就先失败了：$|u|$没有界。设$Tv$是$-u'' = 1 + (v')^2$在两端取值为$0$的解。则$u = tTu$就是$-u'' = t \, (1 + (u')^2)$；如上所述，这恰好在$t\ell < \pi$时有解。当$t \to \frac\pi\ell$时，解趋于无穷，如@fig:eql-homotopy(b)所示。在$\mathbb{R}^n$的一个球中，方程$-\Delta u = 1 + |\nabla u|^2$的行为相同，临界尺寸由一个特征值给出（@exr:eql-one-plus）。如果右端项有界，就不会发生这种情况（@exr:eql-bounded-right）。

| 问题 | 有界的是什么 | 失去的是什么 |
|:--|:--|:--|
| 一致凸区域上的薄膜 | $\lvert u\rvert$，$\lvert\nabla u\rvert$，$[\nabla u]_\gamma$ | 无 |
| 环形区域上的薄膜 | $\lvert u\rvert$ | $\lvert\nabla u\rvert$ 在内圆处 |
| $-u'' = 1 + (u')^2$, $\ell \ge \pi$ | 无 | $\lvert u\rvert$ |

::: check chk:eql-nonconvex
1. 环的半径为$1$和$3$，外圈导线的高度为$0$。内圈导线的高度介于$1.5$和$1.8$之间。是否存在一片是图形的薄膜？
2. 在证明@prop:eql-annulus时，为何需要$\varrho > 1$？
3. 给出一个函数，使得@cor:eql-puncture在$\Delta u = 0$和$n = 3$的情况下为假。
4. 在实心环上最靠近其轴的点处，检验条件$\varrho_1 \ge 2 \varrho_2$与@rem:eql-jenkins-serrin是否一致。
:::
