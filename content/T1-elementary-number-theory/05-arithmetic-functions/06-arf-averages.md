---
title: 数论函数的和
---

$\tau(n)$的值上下跳动（@fig:arf-opening），但它们的和却很规整。本节要求出下面的量有多大：
$$
D(x) = \sum_{n \leq x} \tau(n) \qquad \text{and} \qquad \Phi(x) = \sum_{n \leq x} \varphi(n)
$$
对实数$x \geq 1$而言，并给出误差的明确上界。求和遍历所有满足$1 \leq n \leq x$的整数$n$。所用工具是交换求和次序，并与积分作比较。

## 除数问题

和$D(x)$计算的是满足$de \leq x$的正整数对$(d, e)$的个数：每个$n \leq x$贡献满足$de = n$的$\tau(n)$个数对。这些是双曲线$de = x$上或下方的格点。按列计数。给定$d \leq x$，可能的$e$为$1, \dots, \lfloor x/d \rfloor$。所以
$$
D(x) = \sum_{d \leq x} \Big\lfloor \frac{x}{d} \Big\rfloor .
$$
现在$\lfloor x/d \rfloor$等于$x/d$减去一个$[0, 1)$中的数，所以$D(x)$接近$x$乘以调和和$H(x) = \sum_{n \leq x} 1/n$。

::: lemma lem:arf-harmonic (调和和)
对实数$x \geq 1$，$\ \log x < H(x) \leq 1 + \log x$。
:::

::: proof
设$m = \lfloor x \rfloor$。由于$1/t$递减，对每个$n \geq 1$有$1/n > \int_n^{n+1} dt/t$，而对$n \geq 2$有$1/n < \int_{n-1}^{n} dt/t$。对$n \leq m$求和，得
$$
H(x) > \int_1^{m+1} \frac{dt}{t} = \log(m + 1) > \log x , \qquad H(x) \leq 1 + \int_1^m \frac{dt}{t} = 1 + \log m \leq 1 + \log x .
$$
:::

::: theorem thm:arf-divisor-sum (除数函数的和)
对于实数 $x \geq 1$，
$$
x \log x - x < D(x) \leq x \log x + x .
$$
所以，当$n \leq x$时，$\tau(n)$的平均值$D(x)/x$与$\log x$之差小于1。
:::

::: proof
写出$\lfloor x/d \rfloor = x/d - \theta_d$与$0 \leq \theta_d < 1$。然后写出$D(x) = x H(x) - \sum_{d \leq x} \theta_d$，且$\theta_d$的和位于$[0, x)$之中。借助@lem:arf-harmonic、$D(x) \leq x H(x) \leq x \log x + x$和$D(x) > x H(x) - x > x \log x - x$。
:::

误差界$x$较为粗糙。狄利克雷于1849年[@dirichlet1849]找到了更精确的计数方法。区域$de \leq x$在$d$和$e$上对称，且每个点具有$d \leq \sqrt{x}$或$e \leq \sqrt{x}$。因此只需计算靠近坐标轴的两个带状区域，并减去它们重叠的正方形部分，如@fig:arf-hyperbola所示。

::: proposition prop:arf-hyperbola (双曲线方法)
设 $x \geq 1$ 和 $s = \lfloor \sqrt{x} \rfloor$。则
$$
D(x) = 2 \sum_{d \leq s} \Big\lfloor \frac{x}{d} \Big\rfloor - s^2 .
$$
:::

::: proof
设$A$为满足$de \leq x$且$d \leq s$的数对$(d, e)$的集合，$B$为满足$e \leq s$的数对的集合。如果$d > s$且$e > s$，那么$d, e \geq s + 1 > \sqrt{x}$且$de > x$。因此每个数对都属于$A$或$B$，且$D(x) = |A| + |B| - |A \cap B|$。按列计数得$|A| = \sum_{d \leq s} \lfloor x/d \rfloor$，由对称性得$|B| = |A|$。满足$d, e \leq s$的数对有$de \leq s^2 \leq x$，所以$A \cap B$是整个正方形$\{1, \dots, s\}^2$，共有$s^2$个点。
:::

这个计数技巧称为**双曲线法**。它用大约$\sqrt{x}$步计算出$D(x)$，而不是$x$步。它还提供了更精确的估计。在对$d \leq s$求和时，来自取整函数的误差小于$s \leq \sqrt{x}$，而不是$x$，并且通过更精细形式的@lem:arf-harmonic，狄利克雷获得了
$$
D(x) = x \log x + (2\gamma - 1) x + R(x), \qquad |R(x)| \leq C \sqrt{x} ,
$$
对于一个常数 $C$。这里 $\gamma = 0.5772\ldots$是欧拉常数，是 $H(x) - \log x$（@sec:arf-link-limits）的极限。@exr:arf-dirichlet-divisor要求详细说明，@fig:arf-tau-average展示了结果。

::: figure fig:arf-hyperbola {fig=t1-arf-hyperbola width=0.5}
111个格点满足$de \leq 30$。这里$s = 5$。条带$d \leq 5$（蓝色和深色）有$30 + 15 + 10 + 7 + 6 = 68$个点，条带$e \leq 5$（橙色和深色）也有68个点，二者共享一个$5 \times 5$方格（深色）。所以$D(30) = 2 \cdot 68 - 25 = 111$。
:::

::: figure fig:arf-tau-average {fig=t1-arf-tau-average width=0.85}
$(D(x) - x \log x)/x$的数量适用于$x \leq 1000$。由@thm:arf-divisor-sum可知，它介于$-1$与1之间。事实上，它趋近于$2\gamma - 1 = 0.1544\ldots$（虚线），且波动幅度像$1/\sqrt{x}$一样逐渐缩小。
:::

$R(x)$能变得多小呢？界$C\sqrt{x}$曾被多次降低，降至幂次$x^{\theta}$，其中$\theta$略低于$1/3$。哈代于1916年证明，没有低于$1/4$的指数可行。目前最佳指数尚不清楚，寻找它就是狄利克雷除数问题。@hardy2008第18.2节证明了具有$\sqrt{x}$的估计。

## 欧拉函数之和

对于$\varphi$，主要项来自莫比乌斯反演。我们用N1中的两个事实：级数$\sum_{d \geq 1} \mu(d)/d^2$绝对收敛，以及
$$
\sum_{d=1}^{\infty} \frac{\mu(d)}{d^2} = \frac{6}{\pi^2} .
$$
第二个事实来自欧拉的结论$\sum_{m \geq 1} 1/m^2 = \pi^2/6$。把这两个绝对收敛的级数相乘，合并满足$md = n$的项；$1/n^2$的系数是$\sum_{d \mid n} \mu(d) = \varepsilon(n)$，所以乘积为1。

::: proposition prop:arf-phi-sum (欧拉函数之和)
对于实数 $x \geq 1$，
$$
\Big| \Phi(x) - \frac{3}{\pi^2} x^2 \Big| \leq x (2 + \log x) .
$$
:::

::: proof
由@prop:arf-phi-mobius，$\varphi(n) = \sum_{de = n} \mu(d) \, e$。对$n \leq x$求和，并合并具有固定$d$的项；然后$e$遍历$1, \dots, \lfloor x/d \rfloor$：
$$
\Phi(x) = \sum_{d \leq x} \mu(d) \sum_{e \leq x/d} e = \sum_{d \leq x} \mu(d) \, \frac{\lfloor y_d \rfloor (\lfloor y_d \rfloor + 1)}{2}, \qquad y_d = \frac{x}{d} .
$$
写出$\lfloor y \rfloor = y - \theta$与$0 \leq \theta < 1$。于是$\lfloor y \rfloor (\lfloor y \rfloor + 1)/2 = y^2/2 + E$，其中$E = y(1 - 2\theta)/2 + (\theta^2 - \theta)/2$，所以当$y \geq 1$时$|E| \leq y/2 + 1/8 \leq y$。因此
$$
\Phi(x) = \frac{x^2}{2} \sum_{d \leq x} \frac{\mu(d)}{d^2} + E', \qquad |E'| \leq \sum_{d \leq x} \frac{x}{d} \leq x (1 + \log x) ,
$$
由@lem:arf-harmonic。最后令$m = \lfloor x \rfloor$。余项满足$\big| \sum_{d > m} \mu(d)/d^2 \big| \leq \sum_{d > m} \frac{1}{d(d-1)} = \frac{1}{m} \leq \frac{2}{x}$。因此，将部分和替换为$6/\pi^2$，主项的变化至多为$\frac{x^2}{2} \cdot \frac{2}{x} = x$。
:::

所以$\Phi(x)$等于$3x^2/\pi^2$，误差为阶$x \log x$，$\varphi(n)/n$在$n \leq x$上的平均值接近$6/\pi^2$。真实误差要小得多：对于$x \leq 1000$，它始终低于$0.7x$。

## 互素数对

任取两个整数，它们互质的可能性有多大？设$C(N)$是满足$1 \leq a, b \leq N$且$\gcd(a, b) = 1$的数对$(a, b)$的个数。给定$b$，有$\varphi(b)$个满足$a \leq b$且与$b$互质的值，而$a = b$只在$b = 1$时出现。所以满足$a \leq b$的数对有$\Phi(N)$个，满足$a \geq b$的也是这么多，且只有$(1, 1)$同时满足这两种情况：
$$
C(N) = 2 \Phi(N) - 1 .
$$
由@prop:arf-phi-sum可知，$C(N)/N^2$与$6/\pi^2 = 0.6079\ldots$的差异最多为$(5 + 2\log N)/N$。因此，从$\{1, \dots, N\}^2$中随机选取一对数，其互素的概率接近$6/\pi^2$，约为61%。@fig:arf-coprime-grid展示了情形$N = 40$，共有$C(40) = 979$对，概率为61.2%。

::: figure fig:arf-coprime-grid {fig=t1-arf-coprime-grid width=0.5}
在每个满足$1 \leq a, b \leq 40$的互质数对$(a, b)$处画一个点：1600个点中有979个。偶数行和偶数列只保留奇数搭档，对角线除$(1, 1)$外为空。
:::

::: check chk:arf-averages
1. 用@sec:arf-functions中的表计算$D(10)$，再用@prop:arf-hyperbola计算一次。
2. 检查@thm:arf-divisor-sum在$x = 10$处的取值范围。
3. 计算 $\Phi(10)$ 和 $C(10)$，并将 $C(10)/100$ 与 $6/\pi^2$ 进行比较。
:::
