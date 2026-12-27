---
title: 阿贝尔的定理
---

@eq:ps-log-series的级数$L(x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \cdots$收敛半径为1，在$x = 1$处它是交错调和级数$1 - \frac12 + \frac13 - \cdots$，由@thm:alternating-series-test知其收敛。在$(-1, 1)$内，其和为$\ln(1 + x)$（第16章），当$x \to 1$时趋于$\ln 2$。$x = 1$处的和是否等于$\ln 2$？@thm:ps-uniform无法判定，但阿贝尔定理可以：若级数在某个端点收敛，则其在该处的和等于从内部趋近的极限。

::: theorem thm:abel (阿贝尔定理)
设$\sum_{n=0}^\infty c_n$收敛，其和为$s$。则$\sum c_n x^n$在$|x| < 1$内收敛，其和$f$满足
$$ \lim_{x \to 1^-} f(x) = s . $$
:::

::: proof
级数在$x = 1$处收敛，因此由@lem:ps-domination可知它在$|x| < 1$内绝对收敛。设$s_n = c_0 + \dots + c_n$，并置$s_{-1} = 0$，则对$n \ge 0$有$c_n = s_n - s_{n-1}$。

首先我们进行分部求和。对于$|x| < 1$和$N \ge 1$，
$$ \sum_{n=0}^N c_n x^n = \sum_{n=0}^N s_n x^n - x \sum_{n=0}^{N-1} s_n x^n = (1 - x) \sum_{n=0}^{N-1} s_n x^n + s_N x^N . $$
数列$(s_n)$收敛，所以它有界，$|s_n| \le B$。因此由与$\sum B |x|^n$比较可知$\sum s_n x^n$绝对收敛，且$s_N x^N \to 0$。令$N \to \infty$：
$$ f(x) = (1 - x) \sum_{n=0}^\infty s_n x^n . $$
由于 $(1 - x) \sum_{n=0}^\infty x^n = 1$，我们可以写出 $s = (1 - x) \sum s x^n$ 并相减：
$$ f(x) - s = (1 - x) \sum_{n=0}^\infty (s_n - s) x^n . $$ {#eq:ps-abel-identity}
设 $\varepsilon > 0$。选择 $N$，以 $|s_n - s| < \varepsilon/2$为基准对 $n > N$进行处理，并置入 $C = \sum_{n=0}^N |s_n - s|$。对于 $0 < x < 1$，在 $N$处将级数分割：
$$ |f(x) - s| \le (1 - x) C + (1 - x) \sum_{n > N} \frac{\varepsilon}{2} x^n \le (1 - x) C + \frac{\varepsilon}{2} , $$
因为 $(1 - x) \sum_{n > N} x^n \le (1 - x) \sum_{n \ge 0} x^n = 1$。代入 $\delta = \varepsilon/(2C + 1)$。对于 $1 - \delta < x < 1$ 我们得到 $(1 - x) C < \varepsilon/2$，所以 $|f(x) - s| < \varepsilon$。这是 @def:one-sided-limit 的单侧极限。
:::

::: lean thm:abel
:::

以$x/R$或$-x/R$代替$x$时，该定理在任意半径$R$的两端均成立：和函数在收敛区间内连续，包含端点。

::: example ex:ps-log2-leibniz (两个经典求和式)
1. 级数 $L(1) = \sum (-1)^{n+1}/n$ 收敛。由 @thm:abel 及函数 $\ln$ 的连续性（第16章），
$$ 1 - \frac12 + \frac13 - \frac14 + \cdots = \lim_{x \to 1^-} \ln(1 + x) = \ln 2 . $$
2. 级数$A(1) = \sum (-1)^n/(2n + 1)$由@thm:alternating-series-test知收敛，它对应@eq:ps-arctan-series。由@thm:abel和$\arctan 1 = \pi/4$（第16章），
$$ 1 - \frac13 + \frac15 - \frac17 + \cdots = \frac{\pi}{4} . $$
:::

::: example ex:ps-abel-converse (逆命题不成立)
级数$\sum (-1)^n x^n$的和为$1/(1 + x) \to \frac12$，是当$x \to 1^-$时的结果。在$x = 1$处它变为$1 - 1 + 1 - \cdots$，该级数发散。@fig:ps-abel将这种情况与收敛的情形作了比较。
:::

::: figure fig:ps-abel {fig=n1-abel-limit width=1}
两个级数之和为$x \to 1^-$。（a）$L(x) = \ln(1 + x)$趋近于$\ln 2$，而$1 - \frac12 + \frac13 - \cdots$的前n项和$s_1, \dots, s_8$，在$x = 1$右侧，逐渐逼近同一个值。（b）$1/(1 + x)$趋近于$\frac12$，但$1 - 1 + 1 - \cdots$的前n项和在1和0之间跳跃，没有极限。
:::

兰兰于1897年证明，若$n c_n \to 0$[@tauber1897]，则逆命题成立，参见@exr:ps-tauber。

### 计算$\pi$的快速级数

用@ex:ps-log2-leibniz计算$\pi/4$的级数收敛很慢：要得到六位正确数字，大约需要五十万项。对于较小的$x$，$A(x)$的项以因子$x^2$缩小，如@fig:ps-arctan所示。因此，我们借助马钦公式，用函数$A$在小值点处的取值来表示$\pi/4$，该公式在第16章中证明。
$$ \frac{\pi}{4} = 4 \arctan \frac15 - \arctan \frac{1}{239} . $$ {#eq:ps-machin}

::: figure fig:ps-arctan {fig=n1-arctan-series width=1}
$x - x^3/3 + x^5/5 - \cdots$的1阶、3阶、9阶和21阶部分和，以及和$A(x) = \arctan x$。在$x = \frac15$处，它们看起来都与$A$一致。在$x = 1$处，它们缓慢地趋近$\pi/4$；而在$|x| > 1$处，它们偏离该函数。
:::

利用$\arctan(1/m) = \sum_{k \ge 0} (-1)^k / \bigl((2k + 1) m^{2k+1}\bigr)$，每个$m = 5$项大约比前一项小$25$倍，每个$m = 239$项大约小$57000$倍。计算机用整数运算：把所有数乘以$S = 10^{n + g}$，其中$n$是数字的位数，$g$是保护位数。每一项都向下取整。

::: algorithm alg:machin (用马钦公式计算$\pi$的各位数字)
1. 给定数字$n$的位数，取$g = 10$和$S = 10^{n + g}$
2. 对于$m = 5$和对于$m = 239$
3. | 置$t = \lfloor S/m \rfloor$、$a_m = 0$和$k = 0$
4. | 当$t > 0$时
5. | | 将$(-1)^k \lfloor t/(2k + 1) \rfloor$加到$a_m$上
6. | | 置$t = \lfloor t/m^2 \rfloor$和$k = k + 1$
7. | 置$K_m = k$
8. 置$P = 16 a_5 - 4 a_{239}$和$E = 16(K_5 + 1) + 4(K_{239} + 1)$
9. 若$\lfloor (P - E)/10^g \rfloor = \lfloor (P + E)/10^g \rfloor$，则返回这个整数；否则用更大的$g$重新运行
:::

::: proposition prop:ps-machin-correct (数字是正确的)
如果@alg:machin返回整数$D$，则$D = \lfloor 10^n \pi \rfloor$，因此$D$是3后面接$\pi$的前$n$位小数。
:::

::: proof
对整数$u \ge 0$和$b, c \ge 1$，有$\lfloor \lfloor u/b \rfloor / c \rfloor = \lfloor u/(bc) \rfloor$。所以在循环中，当$t = \lfloor S/m^{2k+1} \rfloor$时，第5步所加的数为$\lfloor S/((2k + 1) m^{2k+1}) \rfloor$，即$S \arctan(1/m)$的精确项$S/((2k + 1) m^{2k+1})$向下取整，误差在$[0, 1)$内。当$t = 0$时循环停止，即当$S/m^{2k+1} < 1$对$k = K_m$成立时。级数的项交错且递减，所以由@eq:ser-alternating-bound可知，从第$K_m$项起的余项小于第$K_m$项本身，而该项小于1。合起来得$|a_m - S \arctan(1/m)| < K_m + 1$。由@eq:ps-machin得$S\pi = 16 S \arctan \frac15 - 4 S \arctan \frac{1}{239}$，故$|P - S\pi| < E$。除以$10^g$：数$10^n \pi$严格位于$(P - E)/10^g$与$(P + E)/10^g$之间。因此$\lfloor 10^n \pi \rfloor$位于第9步得到的两个相等整数部分之间。
:::

`Go` 函数`ArctanInv`就是第3步到第6步的循环，使用`math/big`中的整数。

```go file=examples/N1/machin/machin.go region=arctan
m2 := big.NewInt(m * m)
t := new(big.Int).Quo(scale, big.NewInt(m)) // t = floor(S/m)
a = new(big.Int)
term := new(big.Int)
for k = 0; t.Sign() > 0; k++ {
    term.Quo(t, big.NewInt(2*k+1)) // floor(S/((2k+1) m^(2k+1)))
    if k%2 == 0 {
        a.Add(a, term)
    } else {
        a.Sub(a, term)
    }
    t.Quo(t, m2) // t = floor(S/m^(2k+3))
}
```

对于$n = 1000$，该程序使用$K_5 = 722$和$K_{239} = 212$项，因此有$E = 12420$，以及$|P/S - \pi| < 1.25 \times 10^{-1006}$。第9步以$g = 10$成功。示例`ExamplePi`会打印计数、误差界以及前50位和后50位数字：

```text
terms: 722 212 bound: 12420
first: 3.14159265358979323846264338327950288419716939937510
last:  18577805321712268066130019278766111959092164201989
```

该测试检查前50位数字、从第762位小数开始的六个9，以及1100位数字是否是对1000位的延伸。

::: pitfall pit:ps-abel-converse
阿贝尔定理需要$\sum c_n$的收敛这一前提。仅凭$f(x)$当$x \to 1^-$时的极限，并不能证明它，如@ex:ps-abel-converse所示。
:::

::: check chk:ps-abel
1. 对于$\sum_{n=0}^\infty x^n$，@thm:abel的哪个假设在$x = 1$处不成立？当$x \to 1^-$时，和函数有什么变化？
2. 求 $\lim_{x \to 1^-} \sum_{n=0}^\infty (-1)^n x^{2n}$。$\sum (-1)^n$是否收敛？
3. 用$S/5^{2k+1} < 1$（取$S = 10^{110}$）计算$\arctan \frac15$的级数时，要得到$n = 100$位数字，@alg:machin需要取多少项？
:::
