---
title: 本章小结
---

- 每个二次多项式恰好共轭于一个$f_c(z) = z^2 + c$（@def:jul-quadratic-family，@prop:jul-normal-form）。逃逸半径$\max(2, |c|)$之外的轨道趋于$\infty$（@thm:jul-escape），所以充满的 Julia 集$K_c$是紧的，且其边界$J_c$非空（@def:jul-filled，@def:jul-julia）。逃逸速率$G_c$衡量轨道离开的快慢（@eq:jul-escape-rate）。逃逸时间画出$K_c$（@alg:jul-escape，@fig:jul-escape），但网格无法区分连通的集合和尘土（@pit:jul-grid）。
- 对于$c = 0$，Julia 集是圆周，其上的映射是倍增映射（@prop:jul-circle，@fig:jul-circle）。对于$c = -2$，它是线段$[-2, 2]$，其上的映射是参数为$\mu = 4$的逻辑斯蒂映射（@thm:jul-chebyshev，@fig:jul-chebyshev，@eq:jul-logistic-chebyshev）。在两种情形下，$K_c$外的与$w \mapsto w^2$的共轭都精确给出逃逸速率。
- 循环的乘数决定它是吸引还是排斥（@eq:jul-multiplier，@eq:jul-local）。吸引盆是开集，而$J_c$是$\infty$的吸引盆的边界（@eq:jul-boundary）。巴西利亚集和兔子有经过$0$的超吸引循环（@fig:jul-basilica，@fig:jul-rabbit），而吸引循环总会吸引$0$（@rem:jul-one-cycle）。在$c = 1/4$和$c = -3/4$处，不动点的乘数为$1$或$-1$，轨道分别只以$1/n$或$1/\sqrt{n}$的速度逼近它。
- $K_c$、$\operatorname{int} K_c$、$J_c$以及$\infty$的吸引盆都是完全不变的（@def:jul-completely-invariant、@lem:jul-open、@thm:jul-invariant）。排斥循环位于$J_c$中（@lem:jul-coefficient，@prop:jul-repelling），$J_c$没有内部，$K_c$没有洞，$J_c$是无穷集，从不动点$\beta$出发的逆向迭代画出它（@alg:jul-inverse，@fig:jul-inverse）。
- 曼德布罗特集位于半径为$2$的圆盘内，是紧集（@def:jul-mandelbrot，@thm:jul-mandelbrot-disc，@fig:jul-mandelbrot）。主心形区域包含吸引不动点，而圆盘$|c + 1| < 1/4$则包含周期为$2$的吸引周期点（@def:jul-main-cardioid，@prop:jul-cardioid）。在心形区域乘数为$e^{2\pi i p/q}$的顶点处，会附着一个周期为$q$的芽，其中心的Julia集上，$q$部分在$\alpha$处相接。在实轴上，$M$等于$[-2, 1/4]$，逻辑分岔再次出现（@prop:jul-real-line，@eq:jul-logistic-parameter，@fig:jul-real）。靠近尖点和颈处逃逸缓慢（@pit:jul-slow）。
- $K_c$在$c \in M$时是连通的，否则为康托集（@thm:jul-dichotomy）。当$|c|$较大时，由两个反分支构成的编码将$f_c$在$K_c$上的作用共轭于移位（@thm:jul-cantor，@fig:jul-cantor）。
- 法图集是使迭代构成正规族的区域，它是$J_c$的补集（@prop:jul-fatou）。蒙泰尔定理表明在$J_c$中存在稠密的逆轨道，且无孤立点，而法图的证明给出了@prop:jul-one-cycle。用牛顿法求$z^2 - 1$时与平方运算共轭，其吸引域为半平面；而对于$z^3 - 1$，三个吸引域共享一条分形边界（@fig:jul-newton）。
