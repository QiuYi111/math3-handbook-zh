---
title: 集合论的语言
---

第1.1节的分离规则从集合$A$中截出$\{x \in A : P(x)\}$。它能使用哪些性质$P$？性质“$x$是某位在场的人能在十词内描述的集合”不是一个好性质，因为它的含义不固定。策梅洛要求“明确”的性质，却没有说明它们究竟是什么。集合论现在采用的答案是精确的：性质是一个小语言的公式。本节介绍这个语言。

## 公式

该语言有变量$x$、$y$、$z$、$a$、$b$、$A$、$B$等，它们代表集合。它在变量之间有两个符号$\in$和$=$，以及F1的逻辑符号。

::: definition def:zfc-formula (集合论公式)
集合论的公式由以下规则构造。

1. 对于变量$x$和$y$，字符串$x \in y$和$x = y$是公式。它们是原子公式。
2. 如果$\varphi$和$\psi$是公式，那么$\neg \varphi$、$(\varphi \wedge \psi)$、$(\varphi \vee \psi)$、$(\varphi \to \psi)$和$(\varphi \leftrightarrow \psi)$也是公式。
3. 如果$\varphi$是公式，$x$是变量，那么$\forall x \, \varphi$和$\exists x \, \varphi$是公式。
:::

::: lean def:zfc-formula
:::

一个变量在公式中是「自由」的，当它的某个出现未被量词所绑定，如F1第2.2节所述。我们用$\varphi(x)$表示一个公式，其中$x$可能是自由的，而用$\varphi(x, p_1, \dots, p_k)$表示其他自由变量，即「参数」。F2将这类公式作为对象进行研究。在这里，我们将其作为“性质”的精确形式使用，并按照F1的逻辑来解读它们。

本书中的其他符号都是缩写。每个符号代表一个只用$\in$和$=$的公式。

::: example ex:zfc-abbreviations (缩写词)
1. $x \subseteq y$代表$\forall z \, (z \in x \to z \in y)$。
2. $x = \emptyset$代表$\forall z \, \neg (z \in x)$，也就是说，$x$没有元素。
3. $z = \{x, y\}$代表$\forall w \, (w \in z \leftrightarrow (w = x \vee w = y))$。
4. $z = \bigcup x$代表$\forall w \, (w \in z \leftrightarrow \exists y \, (y \in x \wedge w \in y))$。
5. $z = \mathcal{P}(x)$代表$\forall w \, (w \in z \leftrightarrow w \subseteq x)$，其中$w \subseteq x$按第1项展开。
6. $\forall y \in x \; \varphi$代表$\forall y \, (y \in x \to \varphi)$，$\exists y \in x \; \varphi$代表$\exists y \, (y \in x \wedge \varphi)$。
:::

第3项的公式并未说明$\{x, y\}$存在。它说的是集合$z$成为$\{x, y\}$意味着什么。配对公理随后说明这样的$z$存在。同样地，诸如$\bigcup$或$\mathcal{P}$的每个符号，其意义也分两步给出。一个公式说明$z$何时是该集合，一个公理或定理说明恰好有一个这样的$z$存在。

这个语言很小，但足以表达F1的全部数学内容。本章其余部分和第二章将展示如何用它表达“$f$是从$A$到$B$的函数”和“$n$是自然数”。每个新词都是一个公式的缩写，公式很长，但你从不需要把它写出来。

## 类

含一个自由变量的公式$\varphi(x)$选出满足它的集合$x$。这些集合有时构成一个集合，有时不构成。

::: definition def:zfc-class (类)
**类**是形如$\{x : \varphi(x, p_1, \dots, p_k)\}$的汇集，其中$\varphi$是公式，$p_1, \dots, p_k$是固定的集合。陈述$a \in \{x : \varphi(x)\}$是$\varphi(a)$的缩写。如果存在集合$c$满足$\forall x \, (x \in c \leftrightarrow x \in C)$，类$C$就*是集合*。不是集合的类称为**真类**。
:::

::: lean def:zfc-class
:::

一个类是一种说话方式。当我们说“$a$属于类$C$”时，意思是$a$满足公式$C$。类不是理论中的对象，也没有变量取遍类。每一个集合$c$都是一个类，由公式$x \in c$给出。

::: example ex:zfc-classes (类)
1. 所有集合组成的类 $\mathbf{V} = \{x : x = x\}$。
2. 罗素类$\{x : x \notin x\}$。
3. 对某些$y$和$z\}$，由所有有一个或两个元素的集合组成的类$\{x : x = \{y, z\}$。
4. 对于集合$A$，类$\{x : x \in A \wedge x \notin x\}$。根据第1.3节的分离公理，它是一个集合。
:::

前两个类是真类。对罗素类来说，这就是罗素悖论。对$\mathbf{V}$来说，这是下文的@thm:zfc-no-universal-set。第三个类也是真类（@exr:zfc-singletons-proper）。所以，只有当公理给出一个具有相同元素的集合时，类才是集合。

我们用粗体表示类，如 $\mathbf{V}$。F1 的运算可以扩展到类上。对于类 $C$ 和 $D$，$C \subseteq D$ 表示 $C$ 中的每个集合都在 $D$ 中，而 $C \cap D$ 是由公式“$\varphi_C(x) \wedge \varphi_D(x)$”给出的类。定义在类上的函数，例如 $x \mapsto \{x\}$ 在 $\mathbf{V}$ 上，称为“类函数”。它由公式 $\psi(x, y)$ 给出，使得对于类中的每个 $x$，都恰好存在一个 $y$ 满足 $\psi(x, y)$。第1.5节中的替换公理使用了类函数。

::: pitfall
不要对类作量化。“对每个类$C$”不是这个语言的陈述，因为变量只代表集合。当定理涉及所有类时，它是一列定理，每个公式对应一个，称为*模式*。分离公理和替换公理就是这种意义上的模式。
:::

## 公理

理论ZFC是这种语言中的一列陈述。每个陈述称为公理，集合论的定理是从公理出发，用F1的逻辑推出的陈述。接下来四节按以下顺序给出公理：

1. 外延性与分离公理（第1.3节）；
2. 配对、并集和幂集（第1.4节）；
3. 无穷公理与替换公理（第1.5节）；
4. 基础公理与选择公理（第1.6节）。

这个理论的对象是集合，别的都不是。不存在不是集合的数、点或函数。第二章把所有这些都构建为集合。这使得理论很小，也使得F1中的每个对象都是集合，其元素是集合，其元素又是集合，如此一直向下到$\emptyset$。

::: check chk:zfc-language
1. 将$x \cap y = \emptyset$用$\in$和$=$表示为一个公式。
2. 把“$x$恰好有一个元素”写成一个公式。
3. $\{x : x \in x\}$是一个类吗？它是一个集合吗？请分别给出理由；第二个问题要用第1.6节的基础公理说明。
:::
