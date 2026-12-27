---
title: 理查森外推与罗伯格方法
---

在@sec:num-quadrature的表中，每个梯形误差都接近前一个误差的四分之一。遵循已知规律的误差可以估计并去除。

::: proposition prop:num-trapezoid-expansion (梯形公式的主导误差项)
设$f$在$[a, b]$上具有四阶导数，且对所有$x$有$\lvert f^{(4)}(x) \rvert \le M_4$。则
$$ \Bigl\lvert T_n(f) - \int_a^b f - \frac{h^2}{12} \bigl( f'(b) - f'(a) \bigr) \Bigr\rvert \le \frac{(b - a) h^4}{288} M_4 . $$ {#eq:num-trapezoid-expansion}
:::

::: proof
取一个面板$[c, d]$，中点为$\bar t$，设$w$为@lem:num-trapezoid-panel的权重。令$v = -w - h^2/12$。则$\int_c^d v = h^3/12 - h^3/12 = 0$，引理给出
$$ \frac{h}{2} \bigl( f(c) + f(d) \bigr) - \int_c^d f = -\int_c^d w f'' = \frac{h^2}{12} \int_c^d f'' + \int_c^d v f'' . $$
由$s = t - \bar t$得$v = h^2/24 - s^2/2$，所以$v$关于$s$是偶函数，且在面板上$\lvert v \rvert \le h^2/12$。对$f''$应用@thm:taylor-lagrange，得$f''(t) = f''(\bar t) + f'''(\bar t) s + R(t)$且$\lvert R(t) \rvert \le M_4 s^2/2$。常数项给出$f''(\bar t) \int v = 0$；而$f'''(\bar t) s$项给出0，因为$v s$关于$s$是奇函数。所以
$$ \Bigl\lvert \int_c^d v f'' \Bigr\rvert = \Bigl\lvert \int_c^d v R \Bigr\rvert \le \frac{h^2}{12} \cdot \frac{M_4}{2} \int_{-h/2}^{h/2} s^2\,ds = \frac{M_4 h^5}{288} . $$
将$n$个面板的结果相加。各项$\tfrac{h^2}{12} \int f''$由@thm:ftc-second相加得$\tfrac{h^2}{12} \int_a^b f'' = \tfrac{h^2}{12} (f'(b) - f'(a))$，余项至多为$n M_4 h^5/288 = (b - a) h^4 M_4/288$。
:::

::: lean prop:num-trapezoid-expansion
:::

所以$T_n(f) = \int_a^b f + c h^2 + O(h^4)$，其中常数$c = (f'(b) - f'(a))/12$与$n$无关。对$[1, 2]$上的$1/x$，$c = (-\tfrac14 + 1)/12 = \tfrac1{16}$。当$n = 2, 4, 8$时，差值$T_n - \ln 2 - h^2/16$分别为$-4.4 \cdot 10^{-4}$、$-3.0 \cdot 10^{-5}$、$-1.9 \cdot 10^{-6}$。修正公式$T_n - h^2 (f'(b) - f'(a))/12$的误差为$O(h^4)$，但需要$f'$。

另一种去掉$h^2$项的方法无需求导。写出$I = \int_a^b f$。由于$T_n = I + c h^2 + O(h^4)$和$T_{2n} = I + c h^2/4 + O(h^4)$，该组合
$$ \frac{4 T_{2n} - T_n}{3} = I + O(h^4) $$ {#eq:num-richardson-trapezoid}
无需知道$c$即可将其消去。这称为**理查森外推**。一般规则：若用步长$h$计算出的量$A(h)$满足$A(h) = A + c h^p + O(h^q)$，其中$q > p$，则
$$ \frac{2^p A(h/2) - A(h)}{2^p - 1} = A + O(h^q) . $$ {#eq:num-richardson}
我们在$h$的两个取值处进行计算，并沿已知规律外推至极限$h = 0$。

梯形法则@eq:num-richardson-trapezoid给出一个已知的公式。使用$2n$个宽为$h' = h/2$的子区间，
$$ 4 T_{2n} - T_n = h' \bigl( 2 f_0 + 4 f_1 + 4 f_2 + \cdots + 2 f_{2n} \bigr) - h' \bigl( f_0 + 2 f_2 + 2 f_4 + \cdots + f_{2n} \bigr) , $$
除以3后，它是@eq:num-simpson的$S_{2n}$。辛普森法则就是梯形法则的理查森外推。

对于光滑的$f$，$T_n$的误差包含更多同类项：$T_n = I + c_1 h^2 + c_2 h^4 + c_3 h^6 + \cdots$，其中$c_j$与$n$无关。这是欧拉-麦克劳林公式[@suli2003]，@prop:num-trapezoid-expansion是它的第一步。每一次理查森外推都消去一项。按表格排列这些步骤，就得到**罗伯格方法**：
$$ R(k, 0) = T_{2^k}(f) , \qquad R(k, j) = R(k, j-1) + \frac{R(k, j-1) - R(k-1, j-1)}{4^j - 1} \quad (1 \le j \le k) . $$ {#eq:num-romberg}
第$j = 1$列是辛普森法则，第$j$列消去项$c_j h^{2j}$。

::: algorithm alg:romberg (罗伯格方法)
1. 给定$f$、区间$[a, b]$和行数$m$
2. 设定$h = b - a$和$R(0, 0) = h (f(a) + f(b))/2$
3. 对于$k = 1, \ldots, m$
4. | 令$h = h/2$，并对奇数$i$（满足$0 < i < 2^k$）令$R(k, 0) = R(k-1, 0)/2 + h \sum f(a + ih)$
5. | 对于 $j = 1, \ldots, k$
6. | | 令$R(k, j) = R(k, j-1) + (R(k, j-1) - R(k-1, j-1))/(4^j - 1)$
7. 返回表格 $R$
:::

第4行再次使用$T_{2^{k-1}}$的值，因此每行仅需计算$f$在中点处的新值。

```go file=examples/N1/quadrature/quadrature.go region=romberg
R := make([][]float64, m+1)
h := b - a
R[0] = []float64{h * (f(a) + f(b)) / 2}
for k := 1; k <= m; k++ {
    h /= 2
    mid := 0.0 // the new points a + h, a + 3h, ..., b - h
    for i := 1; i < 1<<k; i += 2 {
        mid += f(a + float64(i)*h)
    }
    R[k] = make([]float64, k+1)
    R[k][0] = R[k-1][0]/2 + h*mid // T_{2n} = T_n/2 + h * (new values)
    p := 1.0
    for j := 1; j <= k; j++ {
        p *= 4
        R[k][j] = R[k][j-1] + (R[k][j-1]-R[k-1][j-1])/(p-1)
    }
}
return R
```

对于$\int_1^2 dx/x$的测试，打印第$k = 0$到4行：

```text
0  0.7500000000
1  0.7083333333  0.6944444444
2  0.6970238095  0.6932539683  0.6931746032
3  0.6941218504  0.6931545307  0.6931479015  0.6931474776
4  0.6933912022  0.6931476528  0.6931471943  0.6931471831  0.6931471819
```

最后一项有错误$1.3 \cdot 10^{-9}$，从$T_{16}$使用的17个$f$值中，出现了错误$2.4 \cdot 10^{-4}$。@fig:num-romberg显示了一行额外的内容。

::: figure fig:num-romberg {fig=n1-romberg-table width=0.75}
$\int_1^2 dx/x$的罗伯格表，第$k = 0$至5行，每个元素标出正确的小数位数；颜色越深，位数越多。第一列是梯形法则，$T_1$有$1.2$位，$T_{32}$有$4.2$位。第二列是辛普森法则。最后一个元素$R(5, 5)$由33个$f$值得出，有$11.6$位。
:::

同一行中，位数增量逐渐减小：第五行的位数为$4.2, 7.5, 9.6, 10.9, 11.4, 11.6$。后面的列使用前面的行，例如$T_1$与$h = 1$，其中项$c_j h^{2j}$并不小。

::: pitfall pit:num-extrapolation (外推需要知道误差规律)
只有当误差具有这种形式时，@eq:num-richardson才能消去项$c h^p$。对于$\int_0^1 \sqrt x\,dx$，$T_n$的误差大致是$h^{1.5}$量级，而因子4的那一步消去的并不是这一项。不妨检验一下：如果比值$(A(h) - A(h/2))/(A(h/2) - A(h/4))$接近$2^p$，说明误差规律中的幂次确为$p$；如果不接近，就不要用$p$外推。
:::

::: check chk:num-richardson
1. 由$\int_1^2 dx/x$的$T_1 = 0.75$和$T_2 = 17/24$，把$(4T_2 - T_1)/3$算成分数，并与$S_2$比较。
2. 某方法的误差为$A(h) = A + c h + O(h^2)$。用$A(h)$和$A(h/2)$的哪种组合，误差可达$O(h^2)$？
3. 使用@eq:num-trapezoid-expansion计算$\int_1^2 dx/x$的修正值$T_2 - h^2/16$，并求其误差。
:::
