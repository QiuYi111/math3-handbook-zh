---
title: π-系统与Dynkin系统
---

我们常常只知道某个测度在少数一些集合上的值，例如区间，想要证明两个测度在所有$\sigma(\mathcal{C})$上相等。两个测度相等的集合族对补集和不交并是封闭的，但并不总是对交集封闭。本节研究具有这些封闭性质的集合族，首先以四个点的集合为例，并证明π-λ定理，这是解决此类问题的主要工具。

## 一个例子

设$X = \{1, 2, 3, 4\}$，$\mu = \delta_1 + \delta_3$，$\nu = \delta_2 + \delta_4$。每个测度在$\{1, 2\}$和$\{2, 3\}$上各取质量$1$，在$X$上取质量$2$。还能推出什么？如果两个测度在$E$和$X$上相等且取有限值，那么它们在$E^c$上相等，因为$\mu(E^c) = \mu(X) - \mu(E)$。如果它们在互不相交的$E$和$F$上相等，那么它们在$E \cup F$上相等。从$\{1, 2\}$和$\{2, 3\}$出发，这两条规则给出集合族
$$ \mathcal{D}_0 = \{\emptyset, \ X, \ \{1, 2\}, \ \{3, 4\}, \ \{2, 3\}, \ \{1, 4\}\} . $$
这些规则没有给出更多信息：$\mathcal{D}_0$中仅有的不相交对互为补集，其并为$X$，或者包含$\emptyset$。而$\mu$与$\nu$确实在这六个集合上一致。但$\mu(\{1\}) = 1$与$\nu(\{1\}) = 0$，因此它们在$\sigma(\{1, 2\}, \{2, 3\})$是整个幂集，因为这些原子是这四个点。族$\mathcal{D}_0$遗漏了交集$\{1, 2\} \cap \{2, 3\} = \{2\}$.

把$\{2\}$加入初始集合。现在两个测度还必须在$\{2\}$上相等，接着在$\{1\} = \{1, 2\} \setminus \{2\}$、在$\{3\}$、在$\{4\} = X \setminus \{1, 2, 3\}$上相等，即在所有集合上相等。对交集封闭的集合族，这两条规则能推出$\sigma$中的所有集合。本节余下部分证明这总是成立。

## 两类集合族

::: definition def:salg-pi-system (π-系统)
集合$X$的一族子集$\mathcal{P}$称为 **π-系**，如果当$A, B \in \mathcal{P}$时总有$A \cap B \in \mathcal{P}$。
:::

::: definition def:salg-dynkin (Dynkin 系统)
集合$X$的一族子集$\mathcal{D}$称为$X$上的 **Dynkin 系**，也叫 λ-系，如果

1. $X \in \mathcal{D}$;
2. 若$E \in \mathcal{D}$，则$E^c \in \mathcal{D}$；
3. 若$E_1, E_2, \dots \in \mathcal{D}$互不相交，则$\bigcup_{n=1}^\infty E_n \in \mathcal{D}$。
:::

$\mathbb{R}$中的区间$(a, b]$连同空集构成 π-系统，半直线$(-\infty, x]$也构成 π-系统。上面的集合族$\mathcal{D}_0$是 Dynkin 系统，但不是 π-系统。每个 σ-代数既是 π-系统又是 Dynkin 系统。Dynkin 系统对真差封闭：若$A \subseteq B$属于$\mathcal{D}$，则$B^c$和$A$互不相交，所以$B^c \cup A \in \mathcal{D}$，从而$B \setminus A = (B^c \cup A)^c \in \mathcal{D}$。

::: lemma lem:salg-pi-dynkin (既是 π-系统又是 Dynkin 系统的集合族)
既是 π-系统又是 Dynkin 系统的集合族是 σ-代数。
:::

::: proof
设$\mathcal{D}$同时是 π-系统和 Dynkin 系统，设$E_1, E_2, \dots \in \mathcal{D}$。由补集和交集可知，集合$F_1 = E_1$和$F_n = E_n \cap E_1^c \cap \dots \cap E_{n-1}^c$属于$\mathcal{D}$。它们互不相交，且并与$E_n$的并相同，如同@prop:salg-subadditive的证明中那样。所以$\bigcup_n E_n = \bigcup_n F_n \in \mathcal{D}$。
:::

Dynkin 系统的交集仍是 Dynkin 系统，由@lem:salg-intersection的证明可知。因此，每个家族$\mathcal{C}$都包含在一个最小的 Dynkin 系统$d(\mathcal{C})$中，即所有包含它的 Dynkin 系统的交集。在具体情形下，$d(\{\{1, 2\}, \{2, 3\}\}) = \mathcal{D}_0$。

## π-λ 定理

::: theorem thm:salg-pi-lambda (π-λ 定理)
设$\mathcal{P}$是π-系统，$\mathcal{D}$是定义在$X$上的Dynkin系统且满足$\mathcal{P} \subseteq \mathcal{D}$。则$\sigma(\mathcal{P}) \subseteq \mathcal{D}$。特别地，$d(\mathcal{P}) = \sigma(\mathcal{P})$。
:::

证明显示$d(\mathcal{P})$是一个π-系统，分两步，如@fig:salg-pi-lambda所示。然后$d(\mathcal{P})$由@lem:salg-pi-dynkin构成一个σ-代数。

::: figure fig:salg-pi-lambda {fig=n6-salg-pi-lambda width=0.95}
π-λ 定理证明中的集族。π 系 $\mathcal{P}$ 包含于最小的 Dynkin 系 $d(\mathcal{P})$ 中，而后者又包含于每个包含 $\mathcal{P}$ 的 Dynkin 系 $\mathcal{D}$ 中。两步即可证明 $d(\mathcal{P})$ 对交运算封闭，因此它是 σ-代数，进而等于 $\sigma(\mathcal{P})$。
:::

::: proof
记$d = d(\mathcal{P})$。

步骤1. 固定$B \in \mathcal{P}$，令$\mathcal{D}_B$为包含$A$且满足$A \cap B \in d$的集合族。它包含$\mathcal{P}$，因为$\mathcal{P}$是π-系统。它是一个Dynkin系统。首先，$X \cap B = B \in d$。接着，若$A \in \mathcal{D}_B$，则$A^c \cap B = B \setminus (A \cap B)$是$d$中两个成员的真差集，因此属于$d$。最后，若$A_n \in \mathcal{D}_B$互不相交，则$\left(\bigcup_n A_n\right) \cap B = \bigcup_n (A_n \cap B)$是$d$中若干成员的不相交并集。由于$d$是包含$\mathcal{P}$的最小Dynkin系统，故有$d \subseteq \mathcal{D}_B$。所以对所有$A \cap B \in d$和$A \in d$，有$B \in \mathcal{P}$。

步骤 2。固定$A \in d$，令$\mathcal{D}^A$为满足$C \cap A \in d$的集合$C$组成的集合族。由步骤 1，它包含$\mathcal{P}$。把步骤 1 中的$B$换成$A$，同样的论证说明它是 Dynkin 系统。所以$d \subseteq \mathcal{D}^A$，即对所有$A, C \in d$，$C \cap A \in d$。

所以$d$是 π-系统，由@lem:salg-pi-dynkin知它是 σ-代数。它包含$\mathcal{P}$，所以$\sigma(\mathcal{P}) \subseteq d \subseteq \mathcal{D}$。由于$\sigma(\mathcal{P})$本身是包含$\mathcal{P}$的 Dynkin 系统，还有$d \subseteq \sigma(\mathcal{P})$。
:::

**π-λ 定理**有一个应用模式。要证明所有集合族$\sigma(\mathcal{P})$都具有某个性质，只需证明具有该性质的集合构成一个 Dynkin 系统，并且一个 π-系统$\mathcal{P}$中的集合都具有该性质。第一部分通常很容易，因为补集和不相交并集在测度下表现良好。下一节使用此模式证明测度的唯一性，后续章节如第7章关于乘积测度的内容也再次使用了它。

## 在有限集合上检验规则

在有限集合上，可数不相交并集是有限并集，而有限个不相交集合的并集可以两两构造。因此，一个包含$X$且对补集封闭的集合族，在对任意两个不相交成员的并集封闭时，是一个Dynkin系统。当它对任意两个成员的并集封闭时，它是代数，因而也是σ-代数。

::: algorithm alg:salg-classify (一个有限族遵循哪些闭包规则)
1. 给定一个有限集合$X$的子集族$\mathcal{F}$
2. 对$\mathcal{F}$中的每一对$A, B$，检验$A^c$、$A \cap B$和$A \cup B$是否属于$\mathcal{F}$
3. $\mathcal{F}$是π系统，如果所有交集都满足
4. $\mathcal{F}$是Dynkin系统，如果$X \in \mathcal{F}$成立且所有补集都成立，并且所有与$A \cap B = \emptyset$的并集也都成立。
5. $\mathcal{F}$是σ-代数，如果$X \in \mathcal{F}$成立，并且所有补集和所有并集都成立。
:::

```go file=examples/N6/sigma/sigma.go region=classify
pi, compl, disj, union := true, true, true, true
for a := range in {
    if !in[full&^a] {
        compl = false
    }
    for b := range in {
        if !in[a&b] {
            pi = false
        }
        if !in[a|b] {
            union = false
            if a&b == 0 {
                disj = false
            }
        }
    }
}
dynkin := in[full] && compl && disj
algebra := in[full] && compl && union
```

程序包的检验确认：$\mathcal{D}_0$是 Dynkin 系统但不是 π-系统，$\sigma(\{1, 2\}, \{2, 3\})$有$16$个元素。当有$m$个元素时，该检验需要$m^2$次查找。

::: check chk:salg-pi-lambda
1. $\mathbb{R}$中满足$a \le b$的区间$[a, b]$组成的集合族是 π-系统吗？添加一个集合，使它成为 π-系统。
2. 设 $X = \{1, 2, 3, 4\}$。求 $d(\{\{1, 2\}, \{1, 3\}\})$，并验证它不是 σ-代数。
3. 证明：对两个元素之并封闭的 Dynkin 系是 σ-代数。
:::
