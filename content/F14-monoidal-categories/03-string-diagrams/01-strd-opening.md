---
title: 一幅图，两个公式
---

取四个态射$f_i \colon A_i \to B_i$（$i = 1, 2, 3, 4$），并把四个方框并排画出来。一个公式按某种次序依次应用各个方框。这样得到$4! = 24$个公式，其中一个是
$$ (1 \otimes 1 \otimes 1 \otimes f_4) \circ (1 \otimes 1 \otimes f_3 \otimes 1) \circ (1 \otimes f_2 \otimes 1 \otimes 1) \circ (f_1 \otimes 1 \otimes 1 \otimes 1) . $$
由交换律，这24个都等于$f_1 \otimes f_2 \otimes f_3 \otimes f_4$。图中方框没有先后次序。

但这张图代表一个态射吗？它还有四件事没有确定。

1. *次序。* 两个并排的方框可以按两种次应用。
2. *括号。* 三条线$A$、$B$、$C$可以表示$(A \otimes B) \otimes C$或$A \otimes (B \otimes C)$。
3. *单位。* 单位对象$I$不画出来。态射$f \colon A \to I$是下面没有线的方框，而$g \colon I \to B$是上面没有线的方框。
4. *曲线。* 在纸上，一条线是曲线。公式中没有曲线。

第三点有个惊喜。把$f \colon A \to I$放在$g \colon I \to B$上面，图是$g \circ f$。现在如果把$g$提到$f$上面，它必须从线$A$的左边或右边通过：
$$ g \circ f , \qquad (1_B \otimes f) \circ (g \otimes 1_A) , \qquad (f \otimes 1_B) \circ (1_A \otimes g) . $$ {#eq:strd-three-orders}
忽略单位映射，两个方框有三个公式。所以我们需要一个规则，也能说明没有线的方框。

@sec:strd-diagrams和@sec:strd-interchange处理次序，@sec:strd-value加上括号和单位，@sec:strd-isotopy处理曲线。接下来三节用图。我们按照@sec:f14-how-to-use的约定读图：$f$在$g$上面表示$g \circ f$，$f$在$g$左边表示$f \otimes g$。
