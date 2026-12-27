---
title: 二元二次型
---

高斯在“格”还没有名字的时候，就借助形式$ax^2 + bxy + cy^2$[@gauss1801]给它们分了类。这些是二元A1的二次型，系数为整数。

::: definition def:cmul-form (二元二次型)
**二元二次型**是多项式$f(x, y) = ax^2 + bxy + cy^2$，其中$a, b, c \in \mathbb{Z}$，写作$[a, b, c]$。它的*判别式*是$D = b^2 - 4ac$。当$\gcd(a, b, c) = 1$时，该型是*本原的*；当$a > 0$且$D < 0$时，它是*正定的*。
:::

判别式满足$D \equiv b^2 \equiv 0$或$1 \pmod 4$。正定形式在$(x, y) \neq (0, 0)$处只取正值，因为$4af(x, y) = (2ax + by)^2 - Dy^2$。从现在起，所有形式都是本原且正定的。这样的形式有根
$$ \tau_f = \frac{-b + \sqrt{D}}{2a} \in \mathbb{H} , \qquad f(x, y) = a(x - \tau_f y)(x - \bar\tau_f y) = a|x - \tau_f y|^2 $$ {#eq:cmul-tau-f}
其中$x$和$y$为实数。该形式由$D$和$\tau_f$决定，因为$\operatorname{Im}\tau_f = \sqrt{|D|}/(2a)$和$\operatorname{Re}\tau_f = -b/(2a)$。反过来，虚二次$\tau \in \mathbb{H}$恰好有一个方程$a\tau^2 + b\tau + c = 0$，满足$a > 0$和$\gcd(a, b, c) = 1$。所以$\tau = \tau_f$恰好对应一个形式。

## 等价形式

对模群$\mathrm{SL}_2(\mathbb{Z})$（@def:ell-modular-group）中的$g = \begin{pmatrix} p & q \\ r & s \end{pmatrix}$，令
$$ (f \circ g)(x, y) = f(px + qy, \ rx + sy) . $$
形式$f \circ g$有相同的判别式，因为$\det g = 1$，且它是本原的，因为$f = (f \circ g) \circ g^{-1}$。若对某个$g$有$f' = f \circ g$，则两个形式是*等价的*。这是等价关系，因为$(f \circ g) \circ h = f \circ (gh)$。由@eq:cmul-tau-f，
$$ (f \circ g)(x, y) = a|(p - \tau_f r)x - (\tau_f s - q)y|^2 , \qquad \tau_{f \circ g} = \frac{s\tau_f - q}{-r\tau_f + p} = g^{-1}\tau_f . $$ {#eq:cmul-tau-action}
下面两个变换生成约化过程。其中$S$和$T$如N5中所定义，
$$ f \circ S = [c, -b, a] , \quad \tau \mapsto -1/\tau ; \qquad f \circ T^k = [a, \ b + 2ak, \ ak^2 + bk + c] , \quad \tau \mapsto \tau - k . $$ {#eq:cmul-moves}

::: definition def:cmul-reduced (简化形式)
本原正定形式$[a, b, c]$是**约化二元二次型**，当$|b| \le a \le c$，并且当$|b| = a$或$a = c$时$b \ge 0$。
:::

因为$|\tau_f|^2 = c/a$，不等式$|b| \le a$即$|\operatorname{Re}\tau_f| \le 1/2$，而$a \le c$即$|\tau_f| \ge 1$。所以$f$约化当且仅当$\tau_f$位于@prop:ell-fundamental-domain的基本域$F$中，不在其右边界$\operatorname{Re}\tau = 1/2$上，也不在其弧的右半部分上。记这个集合为$F'$。

::: theorem thm:cmul-reduced-unique (约化形式)
每一个原始正定形式都等价于且仅等价于一个约化形式。
:::

::: proof
存在性。由@prop:ell-fundamental-domain的第一个结论（该结论在N5中证明），存在$g \in \mathrm{SL}_2(\mathbb{Z})$使$g\tau_f \in F$。由@eq:cmul-tau-action，形式$f \circ g^{-1}$有根$g\tau_f$。若这个根的实部为$1/2$，变换$\tau \mapsto \tau - 1$把它移到左边界。若它位于弧上且实部为正，变换$\tau \mapsto -1/\tau = -\bar\tau$把它移到弧的左半部分。结果是根位于$F'$的形式，即约化形式。

唯一性。设$f$和$f'$是约化的且等价。则$\tau_f$和$\tau_{f'}$位于$F'$中且等价。由@prop:ell-fundamental-domain的第二个结论（N5引自[@serre1973，第七章]），$F$中不同的等价点位于边界上，相差$T^{\pm1}$或$S$。映射$T^{\pm1}$连接两条边，$S$连接弧上的$\tau$和$-\bar\tau$。在每种情况下，两个点中有一个在$F'$之外，除非它们重合。所以$\tau_f = \tau_{f'}$，并且$f = f'$，因为两者的判别式都是$D$。
:::

@exr:cmul-reduced-unique-proof证明了唯一性，而无需引用上述结论。

## 约化

利用@eq:cmul-moves中的两个变换，存在性证明变成了算法。

::: algorithm alg:cmul-reduce (形式的约化)
输入：一个正定形式$[a, b, c]$。
1. 循环：
2. | $k \gets \lfloor (a - b)/(2a) \rfloor$; $(b, c) \gets (b + 2ak, \ ak^2 + bk + c)$
3. | 若$a > c$：$(a, b, c) \gets (c, -b, a)$，并重复循环
4. | 若$a = c$且$b < 0$：$b \gets -b$
5. | 返回 $[a, b, c]$
:::

第二步是变换$T^k$，$k$的选取使$b$落入$(-a, a]$。第三步是变换$S$，第四步是在满足$a = c$的形式上做$S$。第三步的每次交换都把$a$换成更小的正整数$c$，所以循环会结束。结束时$-a < b \le a \le c$，且当$a = c$时$b \ge 0$，所以该形式是约化的。程序包`examples/T4/cm`实现了这一过程。

```go file=examples/T4/cm/forms.go region=reduce
// Reduce returns the reduced form equivalent to a positive definite form f.
func Reduce(f Form) Form {
    a, b, c := f.A, f.B, f.C
    for {
        k := floorDiv(a-b, 2*a) // b + 2ak lies in (-a, a]
        b, c = b+2*a*k, c+b*k+a*k*k
        if a > c {
            a, b, c = c, -b, a
            continue
        }
        if a == c && b < 0 {
            b = -b
        }
        return Form{a, b, c}
    }
}

```

取$[21, 34, 14]$，判别式为$34^2 - 4 \cdot 21 \cdot 14 = 1156 - 1176 = -20$。

1. 这里 $k = \lfloor -13/42 \rfloor = -1$，所以 $b = 34 - 42 = -8$ 和 $c = 21 - 34 + 14 = 1$。形式 $[21, -8, 1]$ 有 $a > c$，交换后得到 $[1, 8, 21]$。
2. 现在$k = \lfloor -7/2 \rfloor = -4$，所以$b = 8 - 8 = 0$和$c = 16 - 32 + 21 = 5$。形式$[1, 0, 5]$是约化的。

根的变化如同@fig:cmul-reduction所示。同样地，$[3, 4, 3]$变为$[3, -2, 2]$，再变为$[2, 2, 3]$，后者被化简。

::: figure fig:cmul-reduction {fig=t4-cmul-reduction width=0.85}
$[21, 34, 14]$（实线）和$[3, 4, 3]$（虚线）的约化，判别式都是$-20$，以根的路径表示。实线路径从$-0.810 + 0.106i$经$0.190 + 0.106i$和$-4 + 2.236i$到$\sqrt{-5}$。虚线路径从$-0.667 + 0.745i$经$0.333 + 0.745i$到$(-1 + \sqrt{-5})/2$。两条路径都终止于$F$（阴影部分）。
:::

## 类数

::: proposition prop:cmul-h-small (约化形式很少)
设$D < 0$。判别式为$D$的约化形式$[a, b, c]$满足$3a^2 \le |D|$，因此只有有限多个。判别式为$-3$的唯一约化形式是$[1, 1, 1]$，判别式为$-4$的唯一约化形式是$[1, 0, 1]$。判别式为$-20$的约化形式是$[1, 0, 5]$和$[2, 2, 3]$。
:::

::: proof
由$|b| \le a \le c$得$|D| = 4ac - b^2 \ge 4a^2 - a^2 = 3a^2$。对每个$a$，$b$至多有$2a$个取值，且$c = (b^2 - D)/(4a)$。这里$b \equiv D \pmod 2$。对$D = -3$和$D = -4$，需要$a = 1$和$b \in \{0, 1\}$。这给出$[1, 1, 1]$和$[1, 0, 1]$。对$D = -20$，$a \le 2$且$b$为偶数。对$a = 1$，$b = 0$且$c = 5$。对$a = 2$，$b \in \{0, 2\}$，且$b = 0$给出$c = 20/8$，它不是整数，而$b = 2$给出$c = 3$。
:::

::: definition def:cmul-class-number (类数)
设$D < 0$且$D \equiv 0, 1 \pmod 4$。**判别式$D$的类数**，记作$h(D)$，是判别式为$D$的本原约化形式的个数。
:::

由@thm:cmul-reduced-unique，$h(D)$是判别式为$D$的本原正定形式的类数。所以$h(-3) = h(-4) = 1$且$h(-20) = 2$。

@fig:cmul-fundamental-domain展示了对$-100 \le D \le -3$的所有约化形式的根。

::: figure fig:cmul-fundamental-domain {fig=t4-cmul-fundamental-domain width=0.8}
判别式$-100 \le D \le -3$的132个本原约化型$\tau_f$的根，位于基本域$F$（阴影部分）内。标记表示$a$，从1到5。有38个根位于左边界上，11个位于弧上。
:::

@fig:cmul-class-numbers的图像 $h(D)$ $-2000 \le D \le -3$。其中恰好有13个这样的判别式具有类数1：
$$ D = -3, -4, -7, -8, -11, -12, -16, -19, -27, -28, -43, -67, -163 . $$ {#eq:cmul-class-one-list}
图示及至$|D| = 5000$的搜索未发现其他情况。第10.4节说明这样的判别式根本不存在。

::: figure fig:cmul-class-numbers {fig=t4-cmul-class-numbers width=0.95}
判别式$-2000 \le D \le -3$的1000个判别式的类数$h(D)$相对于$|D|$的图。满足$h(D) = 1$的13个判别式用圈标出，最后一个在$|D| = 163$处。最大值为$h(-1991) = 56$。
:::

::: check chk:cmul-forms
1. 用@alg:cmul-reduce化简$[5, 8, 4]$。
2. $[2, -2, 3]$是约化型吗？找出与它等价的约化型。
3. 求$h(-8)$。
:::
