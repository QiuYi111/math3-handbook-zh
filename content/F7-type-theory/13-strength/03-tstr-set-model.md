---
title: 集合模型
---

@sec:tstr-ways的第二种方法把类型解释为集合。本节证明这样的模型是可靠的，检查 Lean 的各条公理在其中是否成立，并在有限集上计算该模型。

## 类型作为集合

::: definition def:tstr-set-model (集合模型)
类型理论的**集合模型**为每个上下文$\Gamma$给出一个环境集合$[\![\Gamma]\!]$，为每个类型$A$在$\Gamma$中对每个$\gamma \in [\![\Gamma]\!]$给出一个集合$[\![A]\!]\gamma$，并为每个项$\Gamma \vdash t : A$给出一个成员$[\![t]\!]\gamma \in [\![A]\!]\gamma$。定义相等的项必须具有相等的值。Π 类型、λ 抽象和应用都解释为
$$ [\![\Pi x{:}A.B]\!]\gamma = \prod_{a \in [\![A]\!]\gamma} [\![B]\!](\gamma, a) , \qquad [\![\lambda x{:}A.\,t]\!]\gamma = \bigl( a \mapsto [\![t]\!](\gamma, a) \bigr) , \qquad [\![f\,u]\!]\gamma = [\![f]\!]\gamma\,\bigl([\![u]\!]\gamma\bigr) , $$ {#eq:tstr-pi}
其中乘积是满足以下条件的全部函数$g$构成的集合：定义域为$[\![A]\!]\gamma$，且对每个$a$都有$g(a) \in [\![B]\!](\gamma, a)$。
:::

::: lean def:tstr-set-model
:::

在 Lean 的集合模型中，`Nat`是集合$\mathbb{N}$，$\bot$是$\emptyset$。命题是至多含一个成员的集合，所以`Prop`是包含两个真值的集合$\{\emptyset, \{\emptyset\}\}$，每个证明的值都是$\emptyset$。同一命题的所有证明值都相同，这验证了证明无关性（@prop:univ-irrelevance）。余域为命题的 Π 类型也是命题，但@eq:tstr-pi的乘积是函数集合，不是真值。因此 Carneiro 的读法是：若每个$[\![B]\!](\gamma, a)$都非空，就读作$\{\emptyset\}$；否则读作$\emptyset$。他还把指向命题的每个 λ 以及每个证明的应用都赋值为$\emptyset$[@carneiro2019]。`Type u`是不可达基数处累积层次的第$V_{\kappa_u}$层，见@sec:univ-sizes。@fig:tstr-set-model展示了 Π 类型的读法。

::: figure fig:tstr-set-model {fig=f7-tstr-set-model width=1.0}
集合模型中的一个依赖类型。类型$A$是含三个成员的集合，每个成员$a$上方对应集合$B(a)$。类型$\Pi x{:}A.B$的成员是一个函数，它为每个成员选出一个点$g(a)$∈$B(a)$，图中画成穿过各列的一条路径。这里$|\Pi x{:}A.B| = 2 \cdot 3 \cdot 2 = 12$。
:::

## 简单类型的可靠性

对于简单类型演算，模型需要为基类型$o$准备一个集合$X$。于是$[\![o]\!] = X$，而$[\![A \to B]\!]$是从$[\![A]\!]$到$[\![B]\!]$的全部函数之集。关于$\Gamma$的一个环境$\rho$为$\Gamma$中的每个变量$x : A$指派一个成员$\rho(x) \in [\![A]\!]$。项的值定义如下
$$ [\![x]\!]\rho = \rho(x) , \qquad [\![\lambda x{:}A.\,M]\!]\rho = \bigl( a \mapsto [\![M]\!]\rho[x \mapsto a] \bigr) , \qquad [\![M\,N]\!]\rho = [\![M]\!]\rho\,\bigl([\![N]\!]\rho\bigr) . $$ {#eq:tstr-stlc-value}

::: theorem thm:tstr-set-model (集合模型的可靠性)
设$X$为一个集合，设$\rho$为$\Gamma$的环境。在单纯类型演算的→片段中：

1. 若$\Gamma \vdash M : A$，则$[\![M]\!]\rho \in [\![A]\!]$；
2. 若$\Gamma \vdash M : A$且$M =_{\beta\eta} N$，则$[\![M]\!]\rho = [\![N]\!]\rho$。
:::

::: proof
第一部分通过推导的归纳法进行证明。变量的值是$\rho(x) \in [\![A]\!]$。对于类型为$A \to B$的$\lambda x{:}A.M$，归纳假设给出对每个$a \in [\![A]\!]$都有$[\![M]\!]\rho[x \mapsto a] \in [\![B]\!]$，因此其值是从$[\![A]\!]$到$[\![B]\!]$的函数。对于$M\,N$，在$[\![A \to B]\!]$中的一个函数作用于$[\![A]\!]$的一个成员时，结果是$[\![B]\!]$的一个成员。

对于第二部分，我们先对$M$归纳证明代换引理$[\![M[x := N]]\!]\rho = [\![M]\!]\rho[x \mapsto [\![N]\!]\rho]$。对变量$x$，两边都是$[\![N]\!]\rho$；对另一个变量，两边都是$\rho(y)$。对应用，由归纳假设，两边都是各自各部分值的应用。对于$\lambda y{:}B.M_1$（其中$y$是新变量），两边都是把$b$映到$[\![M_1]\!]\rho[x \mapsto [\![N]\!]\rho][y \mapsto b]$的函数。这两个函数在每个$b$处取值相同，因此作为集合相等。

那么根部的 β 步为$[\![(\lambda x{:}A.M)\,N]\!]\rho = [\![M]\!]\rho[x \mapsto [\![N]\!]\rho] = [\![M[x := N]]\!]\rho$；根部的 η 步为$[\![\lambda x{:}A.\,M\,x]\!]\rho = (a \mapsto [\![M]\!]\rho\,(a)) = [\![M]\!]\rho$，因为$x$在$M$中不自由出现。项内部的步骤只改变其中的一部分，而这一部分的值通过按步骤位置的归纳保持不变，以根部情形为基例。整个项的值由各部分的值算出，而 λ 下的步骤会按同一等式在各自变量处改变该函数。所以每一步都保持值不变，$=_{\beta\eta}$也是如此，它是双向步骤组成的链。
:::

::: lean thm:tstr-set-model
:::

因此，当$X = \emptyset$时，带有基类型$o$的 → 片段没有类型为$o$的闭项，因为它的值会是$\emptyset$中的成员。当$X$非空时，值不同的项不满足 βη 相等。@exr:tstr-set-model-sums加入积类型和和类型。

## 集合模型中的公理

::: proposition prop:tstr-axioms-sound (Lean的公理在集合模型中成立) {lean="none: the set model of Lean is not defined in Lean"}
在 Lean 的集合模型中，`propext`、`Classical.choice`和`Quot.sound`的类型都有成员。因此，若集合模型存在，则带有这三条公理的 Lean 是一致的。
:::

::: proof
类型`a = b`有成员，当且仅当$[\![a]\!] = [\![b]\!]$。类型`propext : (a ↔ b) → a = b`是指向命题的 Π 类型。按上面的解释，$[\![a \leftrightarrow b]\!]$非空，当且仅当$[\![a]\!]$和$[\![b]\!]$同为空或同为非空。二者各自是$\emptyset$或$\{\emptyset\}$，因此这时它们相等，且$[\![a = b]\!] = \{\emptyset\}$。所以类型`propext`的值为$\{\emptyset\}$，其成员为$\emptyset$。

对于`Classical.choice : Nonempty α → α`，集合$[\![\mathrm{Nonempty}\,\alpha]\!]$等于$\{\emptyset\}$，当且仅当$[\![\alpha]\!]$非空。全集$V_{\kappa_u}$是一个集合，所以由 ZFC 的选择公理，存在函数$F$，对每个非空$A \in V_{\kappa_u}$选出成员$F(A) \in A$。把`Classical.choice`解释为这样的函数：它把$A$和证明$\emptyset$映到$F(A)$。对于`Quot.sound`，把`Quot r`解释为包含$r$的最小等价关系的各等价类之集，见@thm:lkern-quot-sound。若$r\,a\,b$成立，则$a$和$b$属于同一个等价类，这正是`Quot.sound`所说的。

使用这三条公理的$\bot$的闭项，其值应在$[\![\bot]\!] = \emptyset$中。
:::

## 有限模型

当集合$X$有限时，简单类型演算的模型是有限的，程序可以计算它。若$|X| = k$，则$|[\![o]\!]| = k$且$|[\![A \to B]\!]| = |[\![B]\!]|^{|[\![A]\!]|}$。当集合有两个元素时，$o \to o$有$2^2 = 4$个成员，而$(o \to o) \to o \to o$有$4^4 = 256$个。@fig:tstr-finite显示了这四个函数。

::: figure fig:tstr-finite {fig=f7-tstr-finite width=1.0}
$X = \{0, 1\}$上的模型。左侧是$o \to o$的四个成员：两个常值函数、恒等函数和交换函数，各自画成从$X$到$X$的箭头。右侧是数码$0$到$5$在四个函数处的值。$1$、$3$和$5$三行相同，用同一种底色；$2$和$4$两行相同，用另一种底色。
:::

::: algorithm alg:tstr-finite-model (有限集合模型) {lean="none: the algorithm needs a normalizer for the terms of the arrow fragment and a test of equal values, which are not yet in Lean"}
输入：数$k \ge 1$、上下文$\Gamma$，以及 → 片段中的项$\Gamma \vdash M : A$。输出：$M$的正规形，并检验$M$与其正规形是否具有相同的值。

1. 列出每种类型的成员：$X = \{0, \ldots, k - 1\}$对应$o$，以及$A \to B$对应从$A$列表到$B$列表的每一个数值表。
2. 用@eq:tstr-stlc-value计算$M$的值：每个 λ 对应一个 Go 函数。
3. 用第2章的步骤（@thm:stlc-weak-normalization）对$M$进行归一化。
4. 对$\Gamma$的每个环境$\rho$，比较$M$与其正规形的值。两个函数在其定义域的每个成员处取值相同，就视为相等。
:::

```go file=examples/F7/tstr/model.go region=tstr-eval
// Eval gives the value of a term of the → fragment. The list env holds the
// values of the bound variables, the innermost last, and rho holds the
// values of the free variables.
func (s Model) Eval(m *stlc.Tm, env []Value, rho map[string]Value) Value {
    switch m.Kind {
    case ulc.Var:
        return env[len(env)-1-m.Index]
    case ulc.Free:
        return rho[m.Name]
    case ulc.Lam:
        return Fun(func(x Value) Value {
            return s.Eval(m.Body, append(env[:len(env):len(env)], x), rho)
        })
    }
    return s.Eval(m.Fun, env, rho).(Fun)(s.Eval(m.Arg, env, rho))
}
```

对第 2 章中的项，`tstr -k 2 -sound`打印类型、规范化所需的步数和正规形。每个项都通过了第 4 步的检验。

```text
I         o → o               0 steps  λx.x
K         o → o → o           0 steps  λx.λy.x
S K I     o → o               5 steps  λz.z
twice f   o → o               1 step   λx.f(fx)
2         (o → o) → o → o     0 steps  λf.λx.f(fx)
add 2 1   (o → o) → o → o     6 steps  λf.λx.f(f(fx))
mult 2 2  (o → o) → o → o     6 steps  λf.λx.f(f(f(fx)))
2 2       (o → o) → o → o     5 steps  λx.λx'.x(x(x(xx')))
2 2 2     (o → o) → o → o    24 steps  λx.λx'.x(x(x(x(x(x(x(x(x(x(x(x(x(x(x(xx')))))))))))))))
```

模型是可靠的，但有限模型不能区分所有正规形。第 2 章的数码$\overline{n}$的值为$f \mapsto f^n$。命令`tstr -k 2 -table 5`对$o \to o$中的每个$f$打印$f^n$，列表写作$f(0)\,f(1)$：

```text
     00 10 01 11
  0  01 01 01 01
  1  00 10 01 11
  2  00 01 01 11
  3  00 10 01 11
  4  00 01 01 11
  5  00 10 01 11
```

$1$、$3$和$5$的行相等，$2$和$4$的行也相等。因此$\overline{2}$和$2\,2\,2$具有相同的值，尽管它们的正规形式$\overline{2}$和$\overline{16}$不同。

::: proposition prop:tstr-finite-model (有限模型中的数码)
设$|X| = k$且$m < n$。在$X$上的模型中，数码$\overline{m}$和$\overline{n}$的值相同，当且仅当$m \ge k - 1$且每个$1, \ldots, k$都整除$n - m$。
:::

::: proof
设$f : X \to X$和$x \in X$。序列$x, f(x), f^2(x), \ldots$在至多$k - d \le k - 1$步后进入一个长度为$d \le k$的循环。若$m \ge k - 1$且$d$整除$n - m$，则$f^m(x)$位于该循环中，且$f^n(x) = f^{n-m}(f^m(x)) = f^m(x)$。因此，对每个$f$有$f^m = f^n$。

反之，设$X = \{0, \ldots, k - 1\}$。若$m < k - 1$，取$f(x) = \min(x + 1, k - 1)$。则$f^m(0) = m$且$f^n(0) = \min(n, k - 1) \ne m$。若某个$d \le k$不整除$n - m$，则取$f$，它把$0, 1, \ldots, d - 1$沿一个循环移动，并固定其余各点。于是$f^m(0) \ne f^n(0)$。
:::

::: lean prop:tstr-finite-model
:::

当$k = 3$时，该规则凭借循环$0 \mapsto 1 \mapsto 2 \mapsto 0$区分了$\overline{2}$与$\overline{4}$。在无限集上，该模型能区分所有数码（@exr:tstr-infinite-faithful）。

::: check chk:tstr-set-model
1. 为什么$[\![\mathrm{Prop}]\!] = \{\emptyset, \{\emptyset\}\}$会使一个命题在模型中的所有证明都相等？
2. 根据@prop:tstr-finite-model，使$\overline{0}$与$\overline{n}$在单元素集合上取值相同的最小$n > 0$是什么？
:::
