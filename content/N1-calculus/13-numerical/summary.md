---
title: 本章小结
---

- 浮点数有固定位数的二进制数字和一个指数（@def:num-float）。舍入到最近的数时，相对误差至多为单位舍入误差$u = 2^{-53}$（@prop:num-rounding），但两个相近数相减会丢失数字。
- 二分法在$n$步后找到一个根，误差界为$(b - a)/2^{n+1}$（@prop:bisection-rate）。若$f$和$\lvert f' \rvert \ge \mu$的值含有大小为$\eta$的舍入误差，则能达到的精度为$\eta/\mu$（@prop:num-bisection-rounding）。
- 收敛阶为$q$是指$\lvert e_{n+1} \rvert \le C \lvert e_n \rvert^q$（@def:order-of-convergence）。线性收敛每步增加固定位数的数字；二次收敛则使位数加倍。
- 闭区间的一个压缩映射恰好有一个不动点，且从任意初始值出发的迭代过程都收敛到该不动点，并具有先验和后验的误差界（@thm:contraction-fixed-point）。一个界$\lvert g' \rvert \le L < 1$可保证压缩性（@prop:num-derivative-contraction）。
- 牛顿法$x_{n+1} = x_n - f(x_n)/f'(x_n)$（@def:newton-iteration）在简单根附近具有二次收敛性，收敛速率为$\lvert e_{n+1} \rvert \le K e_n^2$（@thm:newton-quadratic）。远离根时，它可能循环或发散，而在重根处仅具线性收敛性。
- 梯形法则的误差界为 $(b - a) h^2 M_2/12$（@thm:trapezoidal-error），辛普森法则对三次多项式精确，其误差界为 $(b - a) h^4 M_4/180$（@thm:simpson-error）。
- 梯形法则的误差是$\tfrac{h^2}{12}(f'(b) - f'(a)) + O(h^4)$（@prop:num-trapezoid-expansion）。理查森外推法消去这一误差；反复进行，就得到罗姆伯格方法（@alg:romberg）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{fl}(x)$ | 最接近 $x$ 的浮点数 | @sec:num-floating |
| $T_n(f)$ | 用$n$个子区间计算的梯形法则 | @sec:num-quadrature |
| $S_n(f)$ | 用$n$个子区间计算的辛普森法则，$n$为偶数 | @sec:num-quadrature |
| $R(k, j)$ | 罗姆伯格表第$k$行第$j$列的项 | @sec:num-richardson |
