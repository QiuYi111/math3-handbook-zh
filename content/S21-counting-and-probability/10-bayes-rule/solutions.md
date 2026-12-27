---
title: 答案与解法
---

## 自我检测

::: answer chk:bay-test
1. 假阳性率是$1 - 0.9 = 0.1$，或10%。
2. 在10000人中，有500人患病：400人的检测结果为阳性，100人的检测结果为阴性。其余9500人健康：950人的检测结果为阳性，8550人的检测结果为阴性。总共1350人的检测结果为阳性，8650人的检测结果为阴性。
3. $P(I \mid T) = \frac{400}{1350} = \frac{8}{27} \approx 0.30$和$P(I \mid T^{c}) = \frac{100}{8650} = \frac{2}{173} \approx 0.012$。
:::

::: answer chk:bay-rule
1. $P(B) = 0.7 \cdot 0.2 + 0.1 \cdot 0.8 = 0.22$，以及$P(A \mid B) = \frac{0.14}{0.22} = \frac{7}{11}$。
2. $\frac{0.99 \cdot 0.01}{0.99 \cdot 0.01 + 0.01 \cdot 0.99} = \frac{1}{2}$。即使检测这么好，阳性结果也只给出对半开的机会。
3. 分母中的$0.05 \cdot 0.99 = 0.0495$项，即从“健康”到“阳性”的路径。
:::

::: answer chk:bay-causes
1. $P(\text{not faulty}) = 1 - 0.021 = 0.979$，经过工厂3的路径概率为$0.2 \cdot 0.95 = 0.19$。所以答案是$\frac{0.19}{0.979} = \frac{190}{979} \approx 0.19$。
2. 每个盒子被选中的概率是$\frac{1}{3}$，且$P(\text{gold} \mid \text{box } 1) = 1$、$P(\text{gold} \mid \text{box } 2) = \frac{1}{2}$、$P(\text{gold} \mid \text{box } 3) = 0$。另一枚硬币是金色当且仅当抽中的是盒子1，且$P(\text{box } 1 \mid \text{gold}) = \frac{\frac{1}{3}}{\frac{1}{3} + \frac{1}{6}} = \frac{2}{3}$。
3. $P(H \mid C_1) = \frac{1}{3}$、$P(H \mid C_2) = P(H \mid C_3) = \frac{1}{2}$和$P(H \mid C_4) = 0$。分母是$\frac{1}{4} \left( \frac{1}{3} + \frac{1}{2} + \frac{1}{2} \right) = \frac{1}{3}$。所以$P(C_1 \mid H) = \frac{1}{4}$和$P(C_2 \mid H) = \frac{3}{8}$。
:::

::: answer chk:bay-update
1. 几率是1比4和9比1。几率3比7对应的概率是$\frac{3}{10}$。
2. 阳性结果时，$\frac{0.8}{0.1} = 8$。阴性结果时，$\frac{0.2}{0.9} = \frac{2}{9}$。
3. 试验前的几率是5比95，即$\frac{1}{19}$。两次阳性结果后变为$\frac{1}{19} \cdot 8 \cdot 8 = \frac{64}{19}$，所以概率是$\frac{64}{83} \approx 0.77$。
:::

## 练习题

::: solution exr:bay-table
在10000人中，有200人患病：190人阳性，10人阴性。在9800名健康人群中，有980人阳性，8820人阴性。所以$P(I \mid T) = \frac{190}{190 + 980} = \frac{19}{117} \approx 0.16$和$P(I \mid T^{c}) = \frac{10}{10 + 8820} = \frac{1}{883} \approx 0.0011$。
:::

::: solution exr:bay-formula
$P(B) = 0.6 \cdot 0.3 + 0.2 \cdot 0.7 = 0.32$。$P(A \mid B) = \frac{0.18}{0.32} = \frac{9}{16}$。另外，$P(B^{c}) = 0.68$和$P(B^{c} \mid A) \cdot P(A) = 0.4 \cdot 0.3 = 0.12$，所以$P(A \mid B^{c}) = \frac{0.12}{0.68} = \frac{3}{17}$。
:::

::: solution exr:bay-words
敏感度是85%，特异度是92%，基础率是0.3%。然后
$$ P(I \mid T) = \frac{0.85 \cdot 0.003}{0.85 \cdot 0.003 + 0.08 \cdot 0.997} = \frac{0.00255}{0.08231} \approx 0.031. $$
大约每100个阳性结果中，有3个来自癌症患者。
:::

::: solution exr:bay-odds-convert
$\frac{1}{2}$给出1比1，$\frac{3}{4}$给出3比1，$0.01$给出1比99。几率1比4给出$\frac{1}{5}$，5比2给出$\frac{5}{7}$。
:::

::: solution exr:bay-bags
$P(\text{red} \mid A) = \frac{3}{5}$和$P(\text{red} \mid B) = \frac{1}{5}$，每个袋子以概率$\frac{1}{2}$。因此$P(A \mid \text{red}) = \frac{\frac{3}{10}}{\frac{3}{10} + \frac{1}{10}} = \frac{3}{4}$。
:::

::: solution exr:bay-forecast
$\frac{0.9 \cdot 0.2}{0.9 \cdot 0.2 + 0.1 \cdot 0.8} = \frac{0.18}{0.26} = \frac{9}{13} \approx 0.69$.
:::

::: solution exr:bay-machines
通向“有故障”的路径为$0.25 \cdot 0.05 = 0.0125$、$0.35 \cdot 0.04 = 0.014$和$0.40 \cdot 0.02 = 0.008$，总和为$0.0345$。所以概率分别为$\frac{125}{345} = \frac{25}{69} \approx 0.36$、$\frac{140}{345} = \frac{28}{69} \approx 0.41$和$\frac{80}{345} = \frac{16}{69} \approx 0.23$。
:::

::: solution exr:bay-clinic
（a）10人，来自@ex:bay-table的表格。（b）在10000名患者中，3000人患病：2700人阳性，300人阴性。在7000名健康患者中，350人阳性，6650人阴性。所以$P(I \mid T) = \frac{2700}{3050} = \frac{54}{61} \approx 0.89$和$P(I \mid T^{c}) = \frac{300}{6950} = \frac{6}{139} \approx 0.043$。在诊所里，阳性结果意味着的可能性大得多，阴性结果意味着的可能性小得多。
:::

::: solution exr:bay-rare
$$ P(I \mid T) = \frac{0.99 \cdot 0.0001}{0.99 \cdot 0.0001 + 0.01 \cdot 0.9999} = \frac{99}{99 + 9999} = \frac{99}{10\,098} = \frac{1}{102}. $$
将分子和分母同时乘以$10^6$得到整数。
:::

::: solution exr:bay-taxi
设$B$为“出租车是蓝色的”，$S$为“目击者说它是蓝色的”。则$P(S \mid B) = 0.8$和$P(S \mid B^{c}) = 0.2$成立。因此$P(B \mid S) = \frac{0.8 \cdot 0.15}{0.8 \cdot 0.15 + 0.2 \cdot 0.85} = \frac{0.12}{0.29} = \frac{12}{29} \approx 0.41$成立。出租车更可能是绿色的，尽管目击者80%的时间是正确的。
:::

::: solution exr:bay-what-specificity
（a）$P(I \mid T) \ge \frac{1}{2}$意味着经过“患病”的路径不小于经过“健康”的路径：$s \cdot 0.01 \ge 0.05 \cdot 0.99 = 0.0495$。这需要$s \ge 4.95$，但$s \le 1$。（b）设$f$为假阳性率。我们需要$0.9 \cdot 0.01 \ge f \cdot 0.99$，所以$f \le \frac{0.009}{0.99} = \frac{1}{110}$。特异度必须至少为$\frac{109}{110} \approx 99.1\%$。
:::

::: solution exr:bay-plus-minus
试验前的几率是$\frac{1}{19}$。阳性结果的似然比是8，阴性结果的似然比是$\frac{2}{9}$。所以试验后的几率是$\frac{1}{19} \cdot 8 \cdot \frac{2}{9} = \frac{16}{171}$，概率是$\frac{16}{187} \approx 0.086$。
:::

::: solution exr:bay-four-doors
只有车在门1后面时，换门才会输，其概率是$\frac{1}{4}$。在其他每种情况下，主持人必须把车留在最后那扇关着的门后。所以换门获胜的概率是$\frac{3}{4}$。用贝叶斯法则：设主持人让门4保持关闭。则$P(H \mid C_1) = \frac{1}{3}$，$P(H \mid C_4) = 1$和$P(H \mid C_2) = P(H \mid C_3) = 0$，所以$P(C_4 \mid H) = \frac{\frac{1}{4}}{\frac{1}{12} + \frac{1}{4}} = \frac{3}{4}$。
:::

::: hint exr:bay-raise
对于（a），分子相加等于分母。对于（b），用@thm:cnd-swap的等式除以$P(A_j) \cdot P(B)$。
:::

::: solution exr:bay-raise
（a）$k$个答案的分母相同，分子相加得$P(B \mid A_1) P(A_1) + \dots + P(B \mid A_k) P(A_k)$，这正是分母。所以和为1。（b）由@thm:cnd-swap，$\frac{P(A_j \mid B)}{P(A_j)} = \frac{P(B \mid A_j)}{P(B)}$。左边大于1当且仅当右边大于1。所以证据$B$使某个原因更可能，当且仅当该原因使$B$比平均更可能。
:::

::: hint exr:bay-order
用两次@thm:bay-odds，并注意$L_1 L_2 = L_2 L_1$。对于这一对结果，利用独立性写出$P(T_1 \cap T_2 \mid I) = P(T_1 \mid I) \cdot P(T_2 \mid I)$。
:::

::: solution exr:bay-order
设$o$为试验前的几率。按先试验1后试验2的顺序，@thm:bay-odds在第一个结果后给出$L_1 o$，在第二个结果后给出$L_2 L_1 o$。按另一顺序则给出$L_1 L_2 o$。两个数相等，所以概率相等。对于这一对结果，患病者的独立性和健康者的独立性给出
$$ \frac{P(T_1 \cap T_2 \mid I)}{P(T_1 \cap T_2 \mid I^{c})} = \frac{P(T_1 \mid I) \, P(T_2 \mid I)}{P(T_1 \mid I^{c}) \, P(T_2 \mid I^{c})} = L_1 L_2. $$
:::

::: hint exr:bay-random-host
如果车在门3后面，而主持人打开了门3，那么门后就没有山羊。
:::

::: solution exr:bay-random-host
如果车在门1后面，他以概率$\frac{1}{2}$打开门3，且门3后总是有头羊：$P(G \mid C_1) = \frac{1}{2}$。如果车在门2后面，他以概率$\frac{1}{2}$打开门3，且门3后有头羊：$P(G \mid C_2) = \frac{1}{2}$。如果车在门3后面，事件$G$不可能发生：$P(G \mid C_3) = 0$。分母是$\frac{1}{3} \left( \frac{1}{2} + \frac{1}{2} + 0 \right) = \frac{1}{3}$，所以$P(C_1 \mid G) = P(C_2 \mid G) = \frac{\frac{1}{6}}{\frac{1}{3}} = \frac{1}{2}$。这种改变既无助又无害。
:::

::: hint exr:bay-blood
统计城市中具有某种血型的人数。
:::

::: solution exr:bay-blood
留有血型的人就是该血型的人。在其余199999人中，约有$\frac{199\,999}{1000} \approx 200$人也具有该血型。这名男子只是因为拥有该血型而被选中，因此他相当于从大约201名具有该血型的人中随机选取的一个人。他留下血样的概率约为$\frac{1}{201}$，而不是$1 - \frac{1}{1000}$。
:::

::: hint exr:bay-many-tests
每个阳性结果使几率乘以18。对于（b），几率$L^n o$无限增长，概率是$\frac{\text{odds}}{1 + \text{odds}}$。
:::

::: solution exr:bay-many-tests
（a）赛前的赔率是$\frac{1}{99}$，当赔率至少为999时，概率至少为0.999。经过$n$次阳性结果后，赔率变为$\frac{18^n}{99}$。对于$n = 3$来说，这是$\frac{5832}{99} \approx 59$，太小了。对于$n = 4$来说，是$\frac{104\,976}{99} \approx 1060$，足够了。因此需要4次阳性结果，此时概率约为0.9991。

(b) 设$o > 0$为事前赔率。在获得$n$个正向结果后，赔率为$L^n o$，概率为$p_n = \frac{L^n o}{1 + L^n o} = 1 - \frac{1}{1 + L^n o}$。由于$L > 1$，$L^n$趋于无穷大，因此$\frac{1}{1 + L^n o}$趋近于0，而$p_n$趋近于1。

(c) 设$L_{+}$和$L_{-}$分别为阳性和阴性结果的似然比，$o$为结果发生前的赔率。依据@thm:bay-odds依次对每种结果计算，结果发生后的赔率为$o \cdot L_{+}^{k} \cdot L_{-}^{m}$。结果的顺序无关紧要。
:::
