---
title: 模型、有效性与推论
---

满足性说的是一个结构何时使一个公式为真。本节把它转成第1章为命题逻辑引入的概念：用模型代替满足赋值，用有效公式代替重言式，以及推论。本节还说明句子集合如何描述结构类，例如序或等价关系。

## 模型与推论

::: definition def:fol-model (模型)
设$\Gamma$是语言$\mathcal{L}$中一组句子的集合。当对每个$\sigma \in \Gamma$都有$\mathfrak{A} \models \sigma$时，$\mathcal{L}$结构$\mathfrak{A}$称为$\Gamma$的**模型**，记作$\mathfrak{A} \models \Gamma$。当集合$\Gamma$有模型时，称它是*可满足的*。
:::

::: lean def:fol-model
:::

公理写成句子，它们的模型就是遵守这些句子的结构。对于带自由变量的公式$\varphi$，当每个赋值都满足$\varphi$时，我们也写作$\mathfrak{A} \models \varphi$。如果$\operatorname{FV}(\varphi) = \{x_1, \dots, x_n\}$成立，这恰好等价于$\mathfrak{A} \models \forall x_1 \cdots \forall x_n \, \varphi$，因此公理的自由变量按全称量词来理解，正如代数定律的通常写法$x + y = y + x$。

::: definition def:fol-consequence (推论与有效性)
设$\Gamma$为一组公式，$\varphi$是$\mathcal{L}$中的一个公式。若对每个$\mathcal{L}$-结构$\mathfrak{A}$以及每个$\mathfrak{A}$的赋值$s$，都有：当$\mathfrak{A} \models \gamma[s]$对每个$\gamma \in \Gamma$成立时，$\mathfrak{A} \models \varphi[s]$成立，则称$\varphi$是$\Gamma$的*推论*，记作$\Gamma \models \varphi$。若$\varnothing \models \varphi$成立，即每个结构在任意赋值下都满足$\varphi$，则称公式$\varphi$是**有效的**，记作$\models \varphi$。若$\varphi \models \psi$且$\psi \models \varphi$成立，则两个公式$\varphi$和$\psi$*逻辑等价*。
:::

::: lean def:fol-consequence
:::

对于句子，$\Gamma \models \sigma$表示：每个$\Gamma$的模型都是$\sigma$的模型。符号$\models$现在有三种用法：$\mathfrak{A} \models \varphi[s]$左边是结构，$\Gamma \models \varphi$左边是公式集合，$\models \varphi$左边为空。看左边的部分就能区分它们。有效公式相当于重言式，逻辑等价也把F1的逻辑等价推广到了含量词的公式。

@prop:plf-consequence-unsat和@prop:plf-semantic-deduction的证明可以逐字照搬，只需把真值赋值换成结构及其赋值。因此，$\Gamma \models \varphi$成立当且仅当没有结构和赋值满足$\Gamma \cup \{\neg \varphi\}$；$\Gamma \cup \{\varphi\} \models \psi$成立当且仅当$\Gamma \models \varphi \to \psi$成立。要证明$\Gamma \not\models \varphi$，我们给出一个*反模型*：一个满足$\Gamma$而不满足$\varphi$的结构和赋值。

## 公理及其模型

以下是一些公理组。书写时带自由变量，都把自由变量看作受全称量词约束。

1. 严格序的公理，在语言$\{<\}$中为：反自反性$\neg (x < x)$和传递性$(x < y \wedge y < z) \to x < z$。*严格全序*还满足三分律$(x < y \vee x = y) \vee y < x$，*稠密序*还满足$x < y \to \exists z \, (x < z \wedge z < y)$。
2. 等价关系的公理，在语言$\{E\}$中为：$E(x, x)$、$E(x, y) \to E(y, x)$和$(E(x, y) \wedge E(y, z)) \to E(x, z)$。
3. 群的公理，在语言$\{e, \cdot\}$中为：$(x \cdot y) \cdot z = x \cdot (y \cdot z)$、$x \cdot e = x \wedge e \cdot x = x$和$\exists y \, (x \cdot y = e \wedge y \cdot x = e)$。

第一组的模型恰好是严格序。第二组的模型恰好是带有等价关系的集合，等价关系的含义见@def:equivalence-relation。第三组的模型恰好是群。只用到公理、关于严格序的定理，就是这些公理的推论。例如，严格序的公理推出$x < y \to \neg (y < x)$：若在一个模型中$a < b$且$b < a$，则由传递性得$a < a$，而反自反性排除了这种情况。

严格序的公理推不出三分律。反模型是论域$\{0, 1\}$上的空关系：它反自反且传递，而$0$和$1$不可比较。这是证明一条公理不能从其他公理推出的通用方法：给出一个模型，使其他公理成立，而它不成立。

## 有效公式

::: proposition prop:fol-valid-examples (一些有效的公式)
对所有公式$\varphi$和$\psi$，每个变量$x$和$y$，以及每个项$t$，以下公式都是有效的：

1. 每一个由永真式$\theta(p_1, \dots, p_n)$通过将每个$p_i$替换为一个公式$\varphi_i$所得到的公式；
2. $\forall x \, \varphi \to \exists x \, \varphi$;
3. $\neg \forall x \, \varphi \leftrightarrow \exists x \, \neg \varphi$ 和 $\neg \exists x \, \varphi \leftrightarrow \forall x \, \neg \varphi$；
4. $\exists x \, \forall y \, \varphi \to \forall y \, \exists x \, \varphi$;
5. $\forall x \, (\varphi \to \psi) \to (\forall x \, \varphi \to \forall x \, \psi)$;
6. $\varphi \to \forall x \, \varphi$，当 $x \notin \operatorname{FV}(\varphi)$；
7. $t = t$.
:::

::: proof
固定一个结构 $\mathfrak{A}$ 和一个赋值 $s$。

1. 定义真值赋值$v$：当$\mathfrak{A} \models \varphi_i[s]$时，令$v(p_i) = 1$；否则，令$v(p_i) = 0$。对$\theta$作归纳（如同@lem:plf-substitution-values中那样），可知$\mathfrak{A}$在$s$下满足替换后的公式，当且仅当$\overline{v}(\theta) = 1$。由于$\theta$是永真式，所以$\overline{v}(\theta) = 1$。
2. 如果$\mathfrak{A} \models \varphi[s(x \mid a)]$对每个$a \in A$成立，那么存在某个$a$，因为$A$不是空集。
3. @def:fol-satisfaction的第4、6、7条把第一个公式变成“并非对每个$a$，在$s(x \mid a)$下$\varphi$都成立”，把第二个公式变成“存在某个$a$，在$s(x \mid a)$下$\varphi$不成立”。根据F1的否定律（@prop:negate-forall），这两个说法相同。第二个公式也一样，只需换成@prop:negate-exists。
4. 这是F1的@prop:exists-forall-implies-forall-exists，应用于谓词“$\mathfrak{A} \models \varphi[s(x \mid a)(y \mid b)]$”的$a$和$b$。
5. 假设$\mathfrak{A}$在$s$下满足$\forall x \, (\varphi \to \psi)$和$\forall x \, \varphi$。对每一个$a$，在$s(x \mid a)$下，$\varphi \to \psi$和$\varphi$均成立，因此在$s(x \mid a)$下，$\psi$成立。
6. 若$\mathfrak{A} \models \varphi[s]$，则对每个$a$有$\mathfrak{A} \models \varphi[s(x \mid a)]$，由@thm:fol-coincidence可知，因为$s$与$s(x \mid a)$在$\operatorname{FV}(\varphi)$上一致。
7. $t^{\mathfrak{A}}[s] = t^{\mathfrak{A}}[s]$.
:::

第1部分的公式是*重言有效的*：它们的有效性来自命题逻辑，不需要任何关于量词的事实。例如，$\forall x \, R(x) \vee \neg \forall x \, R(x)$是重言有效的，它是在$p \vee \neg p$中用$\forall x \, R(x)$替换$p$得到的实例。公式$\forall x \, R(x) \to R(c)$由@cor:fol-instance可知是有效的，但不是重言有效的：它的命题形式$p \to q$的相应实例不是重言式。

第4部分的逆命题不成立。在空语言中，$\forall y \, \exists x \, (x = y)$在每个结构中都为真，见证元素是$x = y$，而$\exists x \, \forall y \, (x = y)$只在单元素结构中为真。因此，双元素结构是$\forall y \, \exists x \, (x = y) \to \exists x \, \forall y \, (x = y)$的反模型。第6部分需要它的附加条件：在双元素结构中，当赋值满足$s(x) = c^{\mathfrak{A}}$时，$x = c \to \forall x \, (x = c)$不成立。

## 计算元素个数

空语言仍然可以谈论元素的个数。对$n \geq 1$，令
$$
\lambda_n = \exists x_1 \, \exists x_2 \cdots \exists x_n \bigwedge_{1 \leq i < j \leq n} \neg (x_i = x_j) ,
$$
其中大合取是$\binom{n}{2}$个公式$\neg (x_i = x_j)$的合取，按从左向右结合，并且$\lambda_1 = \exists x_1 \, \neg \bot$。

::: proposition prop:fol-at-least-n (用句子来计数)
对每个结构$\mathfrak{A}$和每个$n \geq 1$：

1. $\mathfrak{A} \models \lambda_n$ 当且仅当 $A$ 至少有 $n$ 个元素；
2. $\mathfrak{A} \models \lambda_n \wedge \neg \lambda_{n + 1}$ 当且仅当 $A$ 恰好有 $n$ 个元素；
3. $\mathfrak{A}$是$\{\lambda_n : n \geq 1\}$的一个模型当且仅当$A$是无限的。
:::

::: proof
由@def:fol-satisfaction的第7条，应用$n$次可知：$\mathfrak{A} \models \lambda_n$当且仅当存在$a_1, \dots, a_n \in A$满足每个$\neg (x_i = x_j)$，即对$i < j$有$a_i \neq a_j$。这样的元素存在，当且仅当$A$至少有$n$个元素。第2部分和第3部分由第1部分推出。
:::

::: lean prop:fol-at-least-n
:::

所以，“这个宇宙恰好有$n$个元素”和“这个宇宙是无限的”可以用一阶逻辑表达，前者由一个句子表达，后者则需要无穷多条句子。第八章表明，“这个宇宙是有限的”无法由任何一组句子来表达。

有了关系符号，句子可以刻画更细的类别。在论域$\{0, 1, \dots, n - 1\}$上，严格全序公理的模型是$n!$个严格全序，每个对应一种把元素从小到大排列的方式。examples/F2/fol中的函数`CountModels`对$n$个元素上的每个关系运行@alg:fol-eval，统计$n = 1, \dots, 5$时的$1$、$2$、$6$、$24$和$120$个模型。对$n = 5$，它跳过含有序对$(a, a)$的关系，因为这些关系不满足反自反性。@exr:fol-count-models以同样的方式计算其他公理的模型数。

::: check chk:fol-models
1. 给出$\forall x \, \exists y \, R(x, y) \to \exists y \, \forall x \, R(x, y)$的一个反例。
2. $\exists x \, (R(x) \to \forall y \, R(y))$ 是否成立？（尝试以下情况：某些元素不满足 $R$，或所有元素都满足。）
3. 写一个空语言的句子，它恰好在至多含两个元素的结构中为真。
:::
