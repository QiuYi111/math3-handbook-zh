---
title: 理想与型
---

理想 $\mathfrak{p}_2$ 上的范数在 @sec:qfld-opening 中给出了型 $2x^2 + 2xy + 3y^2$。本节中，每个理想都给出一个型，每个型也都来自一个理想。然后我们数型的个数。

## 型及其类

一个形式是$f(x, y) = ax^2 + bxy + cy^2$的多项式，带有$a, b, c \in \mathbb{Z}$。我们将其写作$[a, b, c]$。它的判别式是$b^2 - 4ac$。如果$\gcd(a, b, c) = 1$，则称为原始的。从
$$ 4a f(x, y) = (2ax + by)^2 - (b^2 - 4ac)y^2 $$ {#eq:qfld-complete-square}
我们看到，负判别式的形式取同一符号的值。如果这个符号是正的，即满足 $a > 0$，则称为*正定*。正判别式的形式则取正负两种值。

如果 $d$ 是基本判别式，那么每个判别式为 $d$ 的型都是本原的。如果素数 $p$ 同时整除 $a$、$b$ 和 $c$，那么 $d/p^2 = (b/p)^2 - 4(a/p)(c/p)$ 模 $4$ 等于 $0$ 或 $1$。当 $p$ 为奇数时，这与 $p^2 \nmid d$ 矛盾。当 $p = 2$ 时，这与 $d/4 = m \equiv 2, 3 \pmod 4$ 矛盾。

我们可以用行列式为 $1$ 的整数矩阵变换变量。如果存在这样的矩阵，两个型 $f$ 和 $g$ 就称为*真等价*的，记作 $f \sim g$。
$$ g(x, y) = f(px + qy, rx + sy), \qquad p, q, r, s \in \mathbb{Z}, \quad ps - qr = 1 . $$ {#eq:qfld-equivalence}
这些矩阵构成群 $\mathrm{SL}_2(\mathbb{Z})$，所以真等价是等价关系。一个*型类*就是真等价下的一个类。判别式乘以 $(ps - qr)^2 = 1$，等价型取相同的值。经常用到两步变换：
$$ [a, b, c] \sim [a, b + 2ak, ak^2 + bk + c], \qquad [a, b, c] \sim [c, -b, a] . $$ {#eq:qfld-steps}
第一步把 $x$ 换成 $x + ky$，第二步把 $(x, y)$ 换成 $(-y, x)$。如果也允许行列式 $-1$，那么 $[a, b, c]$ 和 $[a, -b, c]$ 总是等价的。下面的群结构就会丢失。

## 从理想到型

设 $\mathfrak{a}$ 是 $\mathcal{O}_K$ 的非零分式理想。令 $\operatorname{N}\mathfrak{a} = \operatorname{N}(n\mathfrak{a})/n^2$，其中 $n$ 是正整数，且 $n\mathfrak{a} \subseteq \mathcal{O}_K$。由 @thm:idfn-norm-multiplicative，这不依赖于 $n$，并且范数保持乘性。由 @prop:idfn-norm-principal，我们有 $\operatorname{N}(\lambda\mathcal{O}_K) = \lvert \operatorname{N}(\lambda) \rvert$。

设 $\alpha, \beta$ 是 $\mathfrak{a}$ 在 $\mathbb{Z}$ 上的一组基。由 @prop:nrmd-change 和 @prop:idfn-norm-determinant，乘以 $n$ 后，有 $(\alpha\beta' - \alpha'\beta)^2 = \operatorname{disc}(\alpha, \beta) = (\operatorname{N}\mathfrak{a})^2 d$。因此 $\alpha'\beta - \alpha\beta' = \pm\operatorname{N}\mathfrak{a}\sqrt d$。如果这个符号为 $+$，就称这组基是*定向的*。当 $d < 0$ 时，这意味着 $\beta/\alpha$ 位于上半平面。$(\alpha, \beta)$ 和 $(\alpha, -\beta)$ 中恰有一个是定向的；两组定向基相差一个 $\mathrm{SL}_2(\mathbb{Z})$ 中的矩阵。定向基对应的型为
$$ f_{\mathfrak{a}}(x, y) = \frac{\operatorname{N}(\alpha x + \beta y)}{\operatorname{N}\mathfrak{a}} . $$ {#eq:qfld-form-of-ideal}

::: example ex:qfld-form-of-ideal (以有理整数为基元素的理想)
由 @prop:idfn-quadratic-ideals，$\mathcal{O}_K$ 的每个理想都是一个有理数倍的
$$ \mathfrak{a} = \mathbb{Z}a + \mathbb{Z}\frac{b + \sqrt d}{2}, \qquad a \geq 1, \quad b^2 - d = 4ac \text{ with } c \in \mathbb{Z} , $$ {#eq:qfld-standard-ideal}
其中 $b$ 是模 $2a$ 的一个数，且 $\operatorname{N}\mathfrak{a} = a$。这组基是定向的，因为 $\alpha'\beta - \alpha\beta' = a\sqrt d$。它对应的型为
$$ \frac1a\Bigl(a^2x^2 + abxy + \frac{b^2 - d}{4}y^2\Bigr) = ax^2 + bxy + cy^2 . $$
所以 $[a, b, c]$ 和理想 @eq:qfld-standard-ideal 相互对应。对 $\mathcal{O}_K$，取 $a = 1$ 和 $b = 0$，或取 $1$。相应的型是*主型* $x^2 - \frac d4y^2$ 或 $x^2 + xy + \frac{1 - d}{4}y^2$。
:::

哪些理想给出等价的型？范数为负的元素 $\lambda$ 会改变 @eq:qfld-form-of-ideal 中的符号，所以通常的类群太大了。如果 $\mathfrak{a} = \lambda\mathfrak{b}$ 且 $\operatorname{N}(\lambda) > 0$，两个理想属于同一个*窄类*。我们用 $[\mathfrak{a}]^+$ 表示窄类。

::: definition def:qfld-narrow (窄类群)
**窄类群** $\operatorname{Cl}^+(K)$ 是 $\mathcal{O}_K$ 的非零分式理想构成的群，模掉由满足 $\operatorname{N}(\lambda) > 0$ 的主理想 $\lambda\mathcal{O}_K$ 构成的子群。它的阶是 $h^+(d)$，而 $\operatorname{Cl}(K)$ 的阶是 $h(d)$，即类数。
:::

::: lean def:qfld-narrow
:::

当 $d < 0$ 时，每个非零元素的范数都为正，所以 $\operatorname{Cl}^+(K) = \operatorname{Cl}(K)$。当 $d > 0$ 时，群 $\operatorname{Cl}(K)$ 是 $\operatorname{Cl}^+(K)$ 的商群。我们在 @prop:qfld-narrow 中比较它们。在两种情形下，$[\mathfrak{a}']^+$ 都是 $[\mathfrak{a}]^+$ 的逆元，因为 $\mathfrak{a}\mathfrak{a}' = (\operatorname{N}\mathfrak{a})$（@lem:idfn-conjugate）和 $\operatorname{N}(\operatorname{N}\mathfrak{a}) > 0$。

::: theorem thm:qfld-forms (理想的窄类就是型类) {lean="none: Mathlib has no binary quadratic forms with their classes under the changes of variables of determinant 1"}
设 $d$ 是基本判别式。映射 $\mathfrak{a} \mapsto f_{\mathfrak{a}}$ 是 $\operatorname{Cl}^+(K)$ 到判别式为 $d$ 的型类之间的双射；其中当 $d < 0$ 时，只取正定型的类。
:::

::: proof
*这个型是整系数的，判别式为 $d$。* 它的系数是 $\alpha\alpha'$、$\alpha\beta' + \alpha'\beta$、$\beta\beta'$ 分别除以 $\operatorname{N}\mathfrak{a}$。这三个数是有理数，且都在 $\mathfrak{a}\mathfrak{a}' = \operatorname{N}\mathfrak{a} \cdot \mathcal{O}_K$ 中，所以这些商都是整数。判别式是 $(\alpha\beta' - \alpha'\beta)^2/(\operatorname{N}\mathfrak{a})^2 = d$。当 $d < 0$ 时，它的值都为正。

*这个类是良定义的。* 另一组定向基给出真等价的型。如果 $\operatorname{N}(\lambda) > 0$，那么 $\lambda\alpha, \lambda\beta$ 是 $\lambda\mathfrak{a}$ 的基。它是定向的，因为 $\alpha'\beta - \alpha\beta'$ 乘以了 $\operatorname{N}(\lambda)$。@eq:qfld-form-of-ideal 的分子和分母都乘以了 $\operatorname{N}(\lambda)$，所以型不变。

*满射。* 设 $f = [a, b, c]$ 的判别式为 $d$。如果 $d > 0$ 且 $a < 0$，选取互素的整数 $p, r$，使得 $f(p, r) > 0$，再把它们补成行列式为 $1$ 的矩阵。新的第一个系数是 $f(p, r)$。因此可以假设 $a > 0$，而 @ex:qfld-form-of-ideal 给出一个型为 $f$ 的理想。

*单射。* 设 $\mathfrak{a}$ 和 $\mathfrak{b}$ 的型等价。变换基之后，它们在定向基 $\alpha, \beta$ 和 $\gamma, \delta$ 下对应同一个型 $[a, b, c]$。令 $\theta = \beta/\alpha$。由 $\operatorname{N}(\alpha x + \beta y) = \operatorname{N}(\alpha)(x + \theta y)(x + \theta'y)$ 和 $\operatorname{N}(\alpha) = a\operatorname{N}\mathfrak{a}$ 得 $\theta + \theta' = b/a$。由定向性得 $\theta - \theta' = \operatorname{N}\mathfrak{a}\sqrt d/\operatorname{N}(\alpha) = \sqrt d/a$。因此
$$ \frac\beta\alpha = \theta = \frac{b + \sqrt d}{2a} , $$ {#eq:qfld-root}
而 $\delta/\gamma$ 是同一个数。因此 $\mathfrak{b} = \gamma(\mathbb{Z} + \mathbb{Z}\theta) = \lambda\mathfrak{a}$，其中 $\lambda = \gamma/\alpha$。它的范数是 $\operatorname{N}(\gamma)/\operatorname{N}(\alpha) = \operatorname{N}\mathfrak{b}/\operatorname{N}\mathfrak{a} > 0$。
:::

$\mathfrak{a}'$ 的类属于 $[a, -b, c]$，因为 $\alpha', -\beta'$ 是 $\mathfrak{a}'$ 的一组定向基。这个型是 $[a, b, c]$ 的*相反型*，取相同的值。下面的引理说明这些值的含义。

::: lemma lem:qfld-values (形式的值是理想的范数。) {lean="none: the lemma uses the binary quadratic forms attached to ideals, which Mathlib does not have"}
设 $n$ 为正整数。形式 $f_{\mathfrak{a}}$ 取值为 $n$，当且仅当狭义类 $\mathfrak{a}$ 包含一个范数为 $n$ 的 $\mathcal{O}_K$ 的理想。
:::

::: proof
由于$f_{\mathfrak{a}}$和$f_{\mathfrak{a}'}$取相同的值，我们可以寻找类$\mathfrak{a}'$中的一个理想$\mathfrak{c}$。若$n = f_{\mathfrak{a}}(x, y)$，令$\xi = \alpha x + \beta y$。于是$\xi \in \mathfrak{a}$，因此$\xi\mathcal{O}_K = \mathfrak{a}\mathfrak{c}$，其中$\mathfrak{c}$是$\mathcal{O}_K$的一个理想。这里$\operatorname{N}(\xi) = n\operatorname{N}\mathfrak{a} > 0$，所以$\operatorname{N}\mathfrak{c} = n$，且$\mathfrak{c}$属于逆类。反之，若$\mathfrak{a}\mathfrak{c} = \xi\mathcal{O}_K$，其中$\operatorname{N}(\xi) > 0$且$\operatorname{N}\mathfrak{c} = n$，则$\xi \in \mathfrak{a}$，且$f_{\mathfrak{a}}$取值为$\operatorname{N}(\xi)/\operatorname{N}\mathfrak{a} = n$。
:::

对于素数$p$，这个结论是精确的。若$p$不分裂，则判别式为$d$的任何形式都不取$p$为值。若作为理想有$p = \mathfrak{p}\mathfrak{p}'$或$p = \mathfrak{p}^2$，则取值为$p$的形式属于$\mathfrak{p}$和$\mathfrak{p}'$这两个类。这两个类互为逆类。

## 约化形式

设 $d < 0$。我们现在从每一类中选取一种形式。

::: theorem thm:qfld-reduced (负判别式的情形下的约化形式) {lean="none: Mathlib has no reduction theory of positive definite binary quadratic forms"}
设$d < 0$为基本判别式。每个判别式为$d$的正定形式类中，恰好包含一个形式$[a, b, c]$，使其满足
$$ \lvert b \rvert \leq a \leq c, \qquad \text{and } b \geq 0 \text{ if } \lvert b \rvert = a \text{ or } a = c . $$ {#eq:qfld-reduced}
它满足 $a \leq \sqrt{\lvert d \rvert/3}$。所以类数 $h(d)$ 有限，且等于这些 *约化形式* 的个数。
:::

::: proof
*存在性。* 在类中取一个形式 $[a, b, c]$，使$a$尽可能小。由@eq:qfld-steps的第一步，可以在不改变$a$的情况下得到$-a < b \leq a$。由第二步，$c$也是首项系数，因此$c \geq a$。若$a = c$且$b < 0$，则第二步给出$[a, -b, a]$。所以所有条件都成立。

*界。* 我们有 $\lvert d \rvert = 4ac - b^2 \geq 4a^2 - a^2 = 3a^2$。对于每个$a$，只有有限个$b$，而$c$由$a$和$b$决定。

*唯一性。* 设$f = [a, b, c]$满足@eq:qfld-reduced。当$x, y$和$0$都不同时，令$\mu = \min(\lvert x \rvert, \lvert y \rvert)$。则
$$ f(x, y) \geq a x^2 - \lvert b \rvert\lvert xy \rvert + cy^2 \geq (a - \lvert b \rvert + c)\mu^2 \geq c . $$ {#eq:qfld-minima}
为说明第二步，令 $\lvert x \rvert \geq \lvert y \rvert$。则 $ax^2 - \lvert b \rvert\lvert xy \rvert \geq (a - \lvert b \rvert)x^2 \geq (a - \lvert b \rvert)y^2$。另一种情形相同，只需把$a$换成$c$。因此 $a$是 $f$在非零向量处的最小值，而不在轴 $y = 0$上的向量处的值至少为 $c$，且$f(0, 1) = c$。

设$g = [a_1, b_1, c_1]$是该类中的另一个形式，也满足@eq:qfld-reduced。最小值相同，所以$a_1 = a$。若$a < c$，则取值为$a$的向量只有$\pm(1, 0)$。所以$g$取值为$a$的向量也只有这两个，因此$c_1 > a$。@eq:qfld-equivalence的矩阵把$(1, 0)$映到$\pm(1, 0)$，所以对某个$k$有$g(x, y) = f(x + ky, y)$，且$b_1 = b + 2ak$。$b$和$b_1$都在区间$-a < b \leq a$内，所以$b_1 = b$且$g = f$。若$a = c$，则$c_1 = a$也成立，否则交换$f$和$g$后的第一种情形会给出$c > a$。于是$b_1^2 = d + 4a^2 = b^2$，且两者都$\geq 0$。所以$g = f$。
:::

一个形式多次取到某个值？那些不改变 $f_{\mathfrak{a}}$ 的 $\mathrm{SL}_2(\mathbb{Z})$ 矩阵，把一个定向基$\mathfrak{a}$变成另一个有相同形式的基。由@eq:qfld-root，这两个基相差一个因子$\lambda$，其中$\lambda\mathfrak{a} = \mathfrak{a}$且$\operatorname{N}(\lambda) = 1$。所以这些矩阵对应范数为$1$的单位。当$d < 0$时有$w = 2$个；而$d = -4$时有$w = 4$个，$d = -3$时有$w = 6$个。由@lem:qfld-values的证明，$f_{\mathfrak{a}}(x, y) = p$的解来自$\mathfrak{p}$和$\mathfrak{p}'$。所以分裂素数$p$被两个相反的类各取$w$次，或被一个阶至多为$2$的类取$2w$次。例如$29 = x^2 + 5y^2$有四个解$(\pm 3, \pm 2)$，而$3 = 2x^2 + xy + 3y^2$有两个解$(0, \pm 1)$。

存在性的证明是一个算法。把$b$移到$-a < b \leq a$中；若$c < a$，交换$a$和$c$；重复进行。第一个系数每次都变小，所以过程会结束。@fig:qfld-reduction显示判别式为$-83$的形式$[31, 45, 17]$。

::: figure fig:qfld-reduction {fig=t2-qfld-reduction width=0.95}
从$[31, 45, 17]$到$[3, -1, 7]$过程中各形式的根$\tau = (-b + \sqrt d)/(2a)$。平移把$\tau$移到带形$\lvert \operatorname{Re}\tau \rvert \leq \frac12$中，交换是映射$\tau \mapsto -1/\tau$，它把圆盘内的一点提升。过程在阴影区域内停止。
:::

::: algorithm alg:qfld-class-number (负判别式的类数) {lean="none: the algorithm counts reduced forms, and Mathlib has no reduction theory of binary quadratic forms"}
输入：基本判别式$d < 0$；对第一个函数来说，也可以输入正定形式。输出：给定形式所在类中的约化形式；所有约化形式的列表，其长度为$h(d)$。

```go file=examples/T2/quadratic/quadratic.go region=classnumber
// Reduce returns the reduced form that is properly equivalent to the positive
// definite form f.
func Reduce(f Form) Form {
    a, b, c := f.A, f.B, f.C
    for {
        k := floorDiv(a-b, 2*a) // now -a < b + 2ak <= a
        b, c = b+2*a*k, c+k*b+a*k*k
        if a <= c {
            break
        }
        a, b, c = c, -b, a
    }
    if a == c {
        b = abs(b)
    }
    return Form{a, b, c}
}

// Reduced returns the reduced forms of the fundamental discriminant d < 0.
// Their number is the class number.
func Reduced(d int64) []Form {
    var fs []Form
    for a := int64(1); 3*a*a <= -d; a++ {
        for b := -a + 1; b <= a; b++ {
            if (b*b-d)%(4*a) != 0 {
                continue
            }
            c := (b*b - d) / (4 * a)
            if a < c || a == c && b >= 0 {
                fs = append(fs, Form{a, b, c})
            }
        }
    }
    return fs
}
```
:::

::: example ex:qfld-class-numbers (小类数)
对于$d = -20$，需要$a \leq \sqrt{20/3} < 3$且$b$为偶数。形式$[1, 0, 5]$和$[2, 2, 3]$是约化的。当$a = 2$时，$b = 0$数$c = 20/8$不是整数。所以$h(-20) = 2$。

对于$d = -23$，需要$a \leq 2$且$b$为奇数。当$a = 1$时，有$[1, 1, 6]$。当$a = 2$时，有$[2, 1, 3]$和$[2, -1, 3]$。所以$h(-23) = 3$。最后两个形式互为相反，它们不是恰当等价的（@fig:qfld-shapes）。

对于$d = -163$，需要$a \leq 7$且$b$为奇数，并满足$\lvert b \rvert \leq a$。当$b = \pm 1, \pm 3, \pm 5, \pm 7$时，乘积$ac = (b^2 + 163)/4$为$41$、$43$、$47$或$53$。这些都是素数，所以$a = 1$，唯一的形式是$[1, 1, 41]$。所以$h(-163) = 1$。同理，$h(-19) = 1$，因为$b = \pm 1$时有$a \leq 2$和$ac = 5$。

该程序找出$h(-47) = 5$、$h(-56) = 4$、$h(-71) = 7$和$h(-104) = 6$。最后一个数与@prop:idfn-class-26一致。
:::

::: figure fig:qfld-shapes {fig=t2-qfld-shapes width=0.95}
$d = -23$的三个类。左图是约化形式区域内约化形式的根$\tau$，并用对应格点图中的字母标出。右图是$[1, 1, 6]$、$[2, 1, 3]$和$[2, -1, 3]$的格点$\mathbb{Z} + \mathbb{Z}\tau$。第二个和第三个互为镜像。
:::

::: pitfall pit:qfld-proper (不计方向的计数)
形式$[2, 1, 3]$和$[2, -1, 3]$取相同的值，变换$y \mapsto -y$把其中一个变为另一个。若把它们算作一个，就得到$2$，而不是$h(-23) = 3$。这里数$2$不是群的阶。但$[2, 2, 3]$和$[2, -2, 3]$是恰当等价的，由平移$x \mapsto x - y$可知。所以约化形式列表中只有其中一个。
:::

::: check chk:qfld-forms
1. 求理想$\mathbb{Z}3 + \mathbb{Z}(1 + \sqrt{-26})$对应的形式。它是约化的吗？
2. 证明$[3, 4, 6]$与$[3, -4, 6]$不属于同一类，而$[5, 4, 5]$与$[5, -4, 5]$属于同一类。
3. 哪些正整数$n \leq 10$是$[2, 1, 3]$的值？求$n = 4$时，在其类中找一个范数为$4$的理想。
:::
