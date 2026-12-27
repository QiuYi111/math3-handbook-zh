---
title: 推导的寻找方法
---

如@sec:pnd-and-implies中那样自下而上寻找推导，对量词也适用。要推导$\forall x \, \varphi$，先推导$\varphi$，条件是没有任何使$x$自由出现的开放假设；需要的话，先给$x$改名。要推导$\exists x \, \varphi$，找出一个见证$t$，再推导$\varphi[t/x]$。假设$\exists x \, \varphi$最好尽早通过${\exists}\mathrm{E}$使用，这样它的见证在推导的其余部分就能用上。假设$\forall x \, \varphi$要晚些使用，通过${\forall}\mathrm{E}$配上目标所需的项来用。

## 否定律

F1 按量词的含义，已经证明了量词前有否定词的法则（@prop:negate-forall、@prop:negate-exists）。这里是它们作为可推导公式的形式。

::: proposition prop:fnd-quantifier-negation (量词的否定)
对每个公式$\varphi$和每个变量$x$：

1. $\neg \forall x \, \varphi \vdash \exists x \, \neg \varphi$;
2. $\exists x \, \neg \varphi \vdash \neg \forall x \, \varphi$;
3. $\neg \exists x \, \varphi \vdash \forall x \, \neg \varphi$;
4. $\forall x \, \neg \varphi \vdash \neg \exists x \, \varphi$.

第 2、3、4 部分都有不用反证法（RAA）的推导。
:::

::: proof
第 3 部分中，假设$\varphi$，标号为 1。那么用项$x$应用${\exists}\mathrm{I}$得到$\exists x \, \varphi$，它与$\neg \exists x \, \varphi$矛盾：
$$ \dfrac{\dfrac{\dfrac{\neg \exists x \, \varphi \qquad \dfrac{[\varphi]^1}{\exists x \, \varphi}\ {\exists}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\neg \varphi}\ {\to}\mathrm{I}^1}{\forall x \, \neg \varphi}\ {\forall}\mathrm{I} $$
在${\forall}\mathrm{I}$处，开放假设为$\neg \exists x \, \varphi$，其中$x$被绑定。第一部分两次使用了反证法（RAA）的思想。假设$\neg \exists x \, \neg \varphi$并标注为2，由假设$\neg \varphi$标注为1通过反证法推导出$\varphi$：
$$ \dfrac{\dfrac{\neg \forall x \, \varphi \qquad \dfrac{\dfrac{\dfrac{[\neg \exists x \, \neg \varphi]^2 \qquad \dfrac{[\neg \varphi]^1}{\exists x \, \neg \varphi}\ {\exists}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\varphi}\ \mathrm{RAA}^1}{\forall x \, \varphi}\ {\forall}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\exists x \, \neg \varphi}\ \mathrm{RAA}^2 $$
在${\forall}\mathrm{I}$处，前提的开放假设是$\neg \exists x \, \neg \varphi$，它们之后由$\mathrm{RAA}^2$消去，此外没有别的，因为$\mathrm{RAA}^1$已经消去了$\neg \varphi$。变量$x$在$\neg \exists x \, \neg \varphi$中被绑定。第2部分和第4部分是@exr:fnd-negation-laws。
:::

::: lean prop:fnd-quantifier-negation
:::

## 量词的交换

::: proposition prop:fnd-exchange (量词的交换)
对每个公式$\varphi$及所有变量$x$和$y$，$\exists x \, \forall y \, \varphi \vdash \forall y \, \exists x \, \varphi$。
:::

::: proof
尽早使用假设，由${\exists}\mathrm{E}$及特征变量$x$：
$$ \dfrac{\dfrac{\exists x \, \forall y \, \varphi \qquad \dfrac{\dfrac{[\forall y \, \varphi]^1}{\varphi}\ {\forall}\mathrm{E}}{\exists x \, \varphi}\ {\exists}\mathrm{I}}{\exists x \, \varphi}\ {\exists}\mathrm{E}^1}{\forall y \, \exists x \, \varphi} \ {\forall}\mathrm{I} $$
步骤${\forall}\mathrm{E}$和${\exists}\mathrm{I}$使用了项$y$和$x$。在${\exists}\mathrm{E}$处，$x$在结论$\exists x \, \varphi$中被绑定，而且该副推导没有其他开放假设。在${\forall}\mathrm{I}$处，$y$在开放假设$\exists x \, \forall y \, \varphi$中被绑定。
:::

::: lean prop:fnd-exchange
:::

逆命题$\forall y \, \exists x \, \varphi \vdash \exists x \, \forall y \, \varphi$在$\varphi = R(x, y)$时并不成立。试着推导它。由假设出发，用${\forall}\mathrm{E}$作用于$y$得到$\exists x \, R(x, y)$，再用${\exists}\mathrm{E}$得到假设$R(x, y)$。要得到$\forall y \, R(x, y)$，步骤${\forall}\mathrm{I}$作用于$y$时，需要一个$y$在其中不自由的假设，而$R(x, y)$不是这样的假设。见证项$x$依赖于$y$。搜索失败并不能证明什么，但@fig:fnd-exchange的结构可以说明：根据@sec:fnd-soundness的可靠性定理，不存在这样的推导。

::: figure fig:fnd-exchange {fig=f2-fnd-exchange width=0.8}
一个包含两个元素$a$和$b$的结构，其中$R$是相等关系：每个元素都有一条指向自身的箭头，没有指向另一个元素的箭头。对每个$y$，都存在一个满足$R(x, y)$的$x$，即$x = y$，因此$\forall y \, \exists x \, R(x, y)$为真。不存在一个$x$能对$y$的两个值都使$R(x, y)$成立，所以$\exists x \, \forall y \, R(x, y)$为假。
:::

## 饮料公式

::: proposition prop:fnd-drinker (饮料公式)
对于每个一元关系符号 $D$，$\vdash \exists x \, (D(x) \to \forall y \, D(y))$。
:::

把$D(x)$读作“$x$喝酒”，论域是酒吧里的人。这个公式说的是：存在一个人，如果这个人喝酒，那么所有人都喝酒。它听起来是假的，但它却是有效的，推导过程说明了其中的原因。

::: proof
由排中律（@prop:pnd-excluded-middle），得到$\vdash \forall y \, D(y) \vee \neg \forall y \, D(y)$，再由${\vee}\mathrm{E}$把证明分成@fig:fnd-drinker的两种情况。如果$\forall y \, D(y)$成立，那么每个人都可以作为见证项：${\to}\mathrm{I}$给出$D(x) \to \forall y \, D(y)$，不需要消去任何假设，${\exists}\mathrm{I}$使用项$x$。如果$\neg \forall y \, D(y)$成立，由@prop:fnd-quantifier-negation的第1部分得到$\exists y \, \neg D(y)$，再由${\exists}\mathrm{E}$选出不喝酒的人$y$。对这个$y$，假设$D(y)$给出$\bot$，再根据${\bot}\mathrm{E}$得到$\forall y \, D(y)$，所以${\to}\mathrm{I}$给出$D(y) \to \forall y \, D(y)$，并由${\exists}\mathrm{I}$使用项$y$。在${\exists}\mathrm{E}$处，$y$在结论中被绑定，该副推导唯一其他开放假设由${\to}\mathrm{I}$消去。
:::

::: lean prop:fnd-drinker
:::

::: figure fig:fnd-drinker {fig=f2-fnd-drinker width=0.95}
饮者公式推导的两种情况。左：如果每个人都喝酒，任取一个$x$。右：如果并非每个人都喝酒，取一个不喝酒的$y$；那么$D(y)$为假，蕴含式成立。标为(1)的步骤是@prop:fnd-quantifier-negation的第1部分。下面标为${\vee}\mathrm{E}$的步骤借助关于$\forall y \, D(y)$的排中律，把两棵推导树连接起来。
:::

这个推导并没有指出哪一位饮酒者。在一个情形中见证项是$x$，在另一个情形中是$y$，而我们无法判断是哪一个情形成立。这个证明使用了两次RAA，一次在排中律内部，一次在@prop:fnd-quantifier-negation的第1部分内部，而@exr:fnd-drinker-intuitionistic表明任何推导都无法不用它。由于论域非空，第一个情形中有可取的元素。

## 从群的公理出发的推导

推导可以把公理当作开放假设来使用。取语言$\{\cdot, e\}$，它有一个二元函数符号和一个常项符号，再取群的公理：

- (G1) $\forall x \, \forall y \, \forall z \, ((x \cdot y) \cdot z = x \cdot (y \cdot z))$;
- (G2) $\forall x \, (x \cdot e = x \wedge e \cdot x = x)$;
- (G3) $\forall x \, \exists y \, (x \cdot y = e \wedge y \cdot x = e)$.

::: proposition prop:fnd-group-identity (单位元是唯一的)
$\mathrm{G2} \vdash \forall y \, (\forall x \, (y \cdot x = x) \to y = e)$.
:::

::: proof
在F1中，证明只有一行：$y = y \cdot e = e$。写成推导：
$$ \dfrac{\dfrac{\dfrac{\dfrac{\dfrac{\mathrm{G2}}{y \cdot e = y \wedge e \cdot y = y}\ {\forall}\mathrm{E}}{y \cdot e = y}\ {\wedge}\mathrm{E} \qquad \dfrac{[\forall x \, (y \cdot x = x)]^1}{y \cdot e = e}\ {\forall}\mathrm{E}}{y = e}\ {=}\mathrm{E}}{\forall x \, (y \cdot x = x) \to y = e}\ {\to}\mathrm{I}^1}{\forall y \, (\forall x \, (y \cdot x = x) \to y = e)}\ {\forall}\mathrm{I} $$
${\forall}\mathrm{E}$的两步使用了项$y$和$e$。步骤${=}\mathrm{E}$中，$t = y \cdot e$、$u = y$和$\varphi$作用于公式$x = e$，使得$\varphi[t/x]$就是$y \cdot e = e$，而$\varphi[u/x]$就是$y = e$。在${\forall}\mathrm{I}$处，开放假设是语句G2。
:::

::: lean prop:fnd-group-identity
:::

这个推导只用到了G2，而且只用到G2中的$x \cdot e = x$这部分。一个推导恰好能说明一个证明需要哪些公理。@exr:fnd-inverse-unique用同样的方式推出逆元是唯一的。

## 重命名

绑定变量的名称无关紧要，这些规则能够体现这一点。

::: proposition prop:fnd-renaming (重命名绑定变量)
设$y$为一个不在$\varphi$中出现的变量。则$\forall x \, \varphi \vdash \forall y \, \varphi[y/x]$与$\forall y \, \varphi[y/x] \vdash \forall x \, \varphi$成立，同样地，$\exists$也成立。
:::

例如，$\forall x \, P(x) \vdash \forall y \, P(y)$的推导是先用${\forall}\mathrm{E}$取项$y$，然后对$y$做${\forall}\mathrm{I}$。一般情形的证明见@exr:fnd-renaming。有了@prop:fnd-renaming和@prop:pnd-move-assumption，就可以在公式内部重命名绑定变量，因此${\forall}\mathrm{E}$、${\exists}\mathrm{I}$和${=}\mathrm{E}$中“可代入”的条件不再有代价：先重命名，再代入。

::: check chk:fnd-practice
1. 推导$\forall x \, \forall y \, R(x, y) \vdash \forall x \, R(x, x)$和$\exists x \, R(x, x) \vdash \exists x \, \exists y \, R(x, y)$。
2. 在推导@prop:fnd-quantifier-negation的第一部分时，假设$[\neg \varphi]^1$中包含$x$这个自由变量。为何步骤${\forall}\mathrm{I}$满足其条件？
3. 如果将 G2 替换为 $\forall x \, (x \cdot e = x)$，会改变 @prop:fnd-group-identity 推导过程中的哪一个公理以及哪一步骤？
:::
