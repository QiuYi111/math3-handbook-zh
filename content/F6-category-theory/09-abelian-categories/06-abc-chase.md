---
title: 图追踪
---

本节对模证明五引理、蛇引理和 3×3 引理。证明沿着交换图中的元素追踪，这种方法称为图追踪。@sec:abc-embedding 表明这些引理在每个阿贝尔范畴中都成立。

## 追元素

**图追踪** 通过追踪元素来证明关于行正合的模交换图的命题。每一步使用三种做法之一：应用一个映射并利用交换方块，利用正合性找出原像，或利用映射是单射或满射。五引理是第一个例子。

::: theorem thm:abc-five (五引理)
设 $R$ 为一个环，考虑 $R$-模的交换图
$$ \begin{array}{ccccccccc} A_1 & \xrightarrow{f_1} & A_2 & \xrightarrow{f_2} & A_3 & \xrightarrow{f_3} & A_4 & \xrightarrow{f_4} & A_5 \\ \downarrow a_1 & & \downarrow a_2 & & \downarrow a_3 & & \downarrow a_4 & & \downarrow a_5 \\ B_1 & \xrightarrow{g_1} & B_2 & \xrightarrow{g_2} & B_3 & \xrightarrow{g_3} & B_4 & \xrightarrow{g_4} & B_5 \end{array} $$
其两行为正合行。

1. 若$a_2$和$a_4$是单射，且$a_1$是满射，则$a_3$是单射。
2. 若$a_2$和$a_4$是满射，且$a_5$是单射，则$a_3$是满射。
3. 若$a_1$是满射，$a_2$和$a_4$是同构，且$a_5$是单射，则$a_3$是同构。
:::

::: proof
对第 1 部分，令 $x \in A_3$ 且 $a_3(x) = 0$。则 $a_4(f_3(x)) = g_3(a_3(x)) = 0$，所以由 $a_4$ 是单射得 $f_3(x) = 0$。由 $A_3$ 处正合，对某个 $y \in A_2$ 有 $x = f_2(y)$。则 $g_2(a_2(y)) = a_3(f_2(y)) = 0$，所以由 $B_2$ 处正合，对某个 $z' \in B_1$ 有 $a_2(y) = g_1(z')$。由于 $a_1$ 是满射，对某个 $z \in A_1$ 有 $z' = a_1(z)$。则 $a_2(f_1(z)) = g_1(a_1(z)) = a_2(y)$，所以由 $a_2$ 是单射得 $f_1(z) = y$。因此 $x = f_2(f_1(z)) = 0$，且 $a_3$ 是单射。

第 2 部分是对偶追踪，由 @exr:abc-prove-five 完成。第 3 部分由第 1 部分和第 2 部分推出，因为模的双射同态是同构。
:::

::: lean thm:abc-five
:::

@fig:abc-five 展示了第 1 部分中追踪的六个步骤。

::: figure fig:abc-five {fig=f6-abc-five width=0.95}
五项引理，以及证明中间映射是单射的图追迹法。左图：两行五个对象的精确序列和四个交换平方。若$a_1$是满射，则$a_2$和$a_4$是同构，$a_5$是单射，那么$a_3$是同构。右图：从$x$在$A_3$中追迹$a_3$的单射，通过$a_3(x) = 0$。第一步是$a_3(x) = 0$。第二步：$a_4(f_3(x)) = g_3(a_3(x)) = 0$，因此$f_3(x) = 0$，因为$a_4$是单射。第三步：由$A_3$处的精确性得$x = f_2(y)$。第四步：$g_2(a_2(y)) = a_3(x) = 0$，因此由$B_2$处的精确性得$a_2(y) = g_1(z')$。第五步：$z' = a_1(z)$，因为$a_1$是满射。第六步：$a_2(f_1(z)) = g_1(z') = a_2(y)$，因此$y = f_1(z)$，因为$a_2$是单射，且$x = f_2(f_1(z)) = 0$。程序在所有满足假设的$73728$个图上验证该引理，当每个对象是$\mathbb{Z}/12$，每个映射是$\mathbb{Z}/12$中的某个元素的乘法时。
:::

下面给出三个实例。

1. *短五引理。* 取 $A_1 = A_5 = B_1 = B_5 = 0$。对于短正合序列的映射 $0 \to A \to B \to C \to 0$，若两端映射是同构，则中间映射是同构。
2. *分裂。* 设 $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ 是短正合的，且 $r \colon B \to A$ 满足 $r f = 1_A$。则 $(r, g) \colon B \to A \oplus C$ 是到分裂序列的映射，且在 $A$ 和 $C$ 上是恒等。由短五引理，它是同构，这是分裂引理（@thm:modh-split）的一部分。
3. *有限群。* 程序包中的测试 `TestFive` 找出 $\mathbb{Z}/12$ 上四种乘法的 $72$ 个正合行。它从两个这样的行画出 $40000$ 个图，以 $\mathbb{Z}/12$ 的单位作为外侧纵向映射，并取随机中间映射。满足第 3 部分假设的交换图有 $182$ 个，其中每个图中的 $a_3$ 都是单位 $1, 5, 7, 11$ 之一。

该引理还表明某些映射不存在。序列 $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ 和 $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ 有相同的外侧项。两端为恒等的交换映射若存在，由短五引理将是同构。中间群不同构，所以这样的映射不存在。

## 蛇引理

两个短正合序列之间的映射，会给出三个纵向映射在核之间以及在余核之间的映射。蛇引理把这两个短序列合成一个六项的正合序列。连接映射 $\delta$ 从最后一个核指向第一个余核，在图中它弯曲如蛇。

::: theorem thm:abc-snake (蛇引理)
设$R$为一个环，考虑一个$R$-模的交换图
$$ \begin{array}{cccccccc} & & A & \xrightarrow{i} & B & \xrightarrow{p} & C & \to 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c \\ 0 \to & & A' & \xrightarrow{i'} & B' & \xrightarrow{p'} & C' \end{array} $$
其两行正合。则存在同态 $\delta \colon \ker c \to \operatorname{coker} a$，使得
$$ \ker a \to \ker b \to \ker c \xrightarrow{\delta} \operatorname{coker} a \to \operatorname{coker} b \to \operatorname{coker} c $$
是精确的，其中其他映射来自$i$、$p$、$i'$和$p'$。如果$i$是单射，则$\ker a \to \ker b$是单射。如果$p'$是满射，则$\operatorname{coker} b \to \operatorname{coker} c$是满射。
:::

::: proof
映射$i$将$\ker a$送入$\ker b$，因为$b(i(x)) = i'(a(x))$。同样，映射$p$将$\ker b$送入$\ker c$。映射$i'$将$\operatorname{im} a$送入$\operatorname{im} b$，因此诱导出$\operatorname{coker} a \to \operatorname{coker} b$，而$p'$诱导出$\operatorname{coker} b \to \operatorname{coker} c$。

定义$\delta$，令$z \in \ker c$。由于$p$是满射，存在$y \in B$使得$z = p(y)$。则$p'(b(y)) = c(p(y)) = c(z) = 0$，所以由在$B'$处的正合性，存在$x \in A'$使得$b(y) = i'(x)$。这个$x$是唯一的，因为$i'$是单射。令$\delta(z) = x + \operatorname{im} a$。若$y_1$是$z$的另一个提升，则$p(y - y_1) = 0$，所以存在$w \in A$使得$y - y_1 = i(w)$。于是$b(y - y_1) = b(i(w)) = i'(a(w))$，因此$x$的两个取值之差属于$a(w) \in \operatorname{im} a$。所以$\delta(z)$与提升的选取无关。若$y$将$z$提升，且$y_1$将$z_1$提升，则$y + y_1$将$z + z_1$提升，且$r y$将$r z$提升，因此$\delta$是同态。

在$\ker c$处正合：对于$y \in \ker b$，我们可以用$y$提升$p(y)$，然后$b(y) = 0$给出$x = 0$，因此$\delta(p(y)) = 0$。反之，设$\delta(z) = 0$，则$x = a(w)$对某个$w \in A$成立。于是$b(y - i(w)) = i'(x) - i'(a(w)) = 0$，因此$y - i(w) \in \ker b$，且$p(y - i(w)) = p(y) = z$。

在$\operatorname{coker} a$处正合：$\delta(z)$所在的类映射到$\operatorname{coker} b$中$i'(x) = b(y)$所在的类，其结果为$0$。反之，设$x \in A'$，且对某个$y \in B$有$i'(x) = b(y)$。则$c(p(y)) = p'(b(y)) = p'(i'(x)) = 0$，因此$z = p(y) \in \ker c$，且由定义得$\delta(z) = x + \operatorname{im} a$。在$\ker b$和$\operatorname{coker} b$处的正合性，以及后两个结论，都是同类的追图法，@exr:abc-prove-snake给出了这些追图。详细的追图过程如下。
:::

::: lean thm:abc-snake
:::

@fig:abc-snake展示了$\delta$的构造，以及$\delta$是同构的一个例子。

::: figure fig:abc-snake {fig=f6-abc-snake width=0.95}
蛇引理：精确行之间的映射通过竖直映射的核与余核，给出一个六项正合列。左图：行$A \to B \to C \to 0$和$0 \to A' \to B' \to C'$，竖直映射为$a$、$b$、$c$。连接映射$\delta \colon \ker c \to \operatorname{coker} a$把$z$提升为$B$中的$y$，将$y$经$b$送入$A'$的像，并取$\operatorname{coker} a$中原像所在的类。右图：两行均为$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$，竖直映射为$0$、$2$和$0$。六个群各有$2$个元素，且$\delta$是同构。程序检查了方块可交换、各行正合，检查了$\delta$与提升的选取无关，并检查了该序列在四个中间位置的正合性。
:::

下面给出三个例子。

1. *乘法。* 设两行均为 $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$，且每个竖直映射为奇整数的乘法 $n$。在 $\mathbb{Z}/2$ 上该映射为 $1$，其余六个群中除 $\operatorname{coker} a = \operatorname{coker} b = \mathbb{Z}/n$ 外均消失。该序列说明 $\mathbb{Z}/n \to \mathbb{Z}/n$ 是同构，且它是乘法由 $2$ 给出，其在模 $n$ 下可逆。
2. *模$6$的整数。* 在`TestSnakeZ6`中，两行都是$0 \to \mathbb{Z}/2 \to \mathbb{Z}/6 \to \mathbb{Z}/3 \to 0$，且每个竖直映射都是乘以$k$。当$k = 2$时，六个群的阶为$2, 2, 1, 2, 2, 1$；当$k = 3$时，它们的阶为$1, 3, 3, 1, 3, 3$。
3. *阶。* 在以$0$开头和结尾的有限群正合列中，各群阶的交错乘积为$1$。对于有限群的短正合行，六项序列以$0$开头和结尾。因此，$|\operatorname{coker} b| / |\ker b|$等于$a$和$c$相应比值的乘积。

该软件包通过尝试所有提升来计算有限群的$\delta$。

::: algorithm alg:abc-snake (有限群上的连接映射)
1. 令$z \in \ker c$，并将$d$置为空。
2. 对每个满足$p(y) = z$的$y \in B$
3. | 求满足$i'(x) = b(y)$的$x \in A'$；若不存在，则失败
4. | 令$e$为$x$在$A' / \operatorname{im} a$中的类
5. | 若$d$非空且$d \ne e$，则失败；否则令$d = e$
6. 返回 $d$
:::

::: lean alg:abc-snake
:::

第3步搜索$A'$，因此代价为$O(|B| \, |A'|)$次求值，再加上第4步中每个类的$O(|\operatorname{im} a|)$次加法。一次未失败的运行会检查$\delta(z)$是否与提升的选取无关。下面是循环体。

```go file=examples/F6/abelian/abelian.go region=snake
y := s.B.Src.Element(i)
if s.C.Src.Index(s.P.Apply(y)) != s.C.Src.Index(z) {
    continue // y is not a lift of z
}
by := s.B.Apply(y) // P2(b(y)) = c(P(y)) = c(z) = 0
x := -1            // the unique x in A2 with I2(x) = b(y)
for j := 0; j < s.I2.Src.Order(); j++ {
    if s.I2.Dst.Index(s.I2.Apply(s.I2.Src.Element(j))) == s.B.Dst.Index(by) {
        x = j
    }
}
if x < 0 {
    return 0, fmt.Errorf("abelian: b(y) is not in the image of I2")
}
cls := coset(s.A.Dst, imA, s.A.Dst.Element(x)) // δ(z) = x + im a
```

## 三三引理

::: lemma lem:abc-three-by-three (三三引理) {lean="none: the proof is three diagram chases on modules with nine objects and twelve maps, or the snake lemma moved over from modules, over 150 lines in all"}
考虑一个$R$-模的交换图，它有三行$0 \to A_1 \to A_2 \to A_3 \to 0$、$0 \to B_1 \to B_2 \to B_3 \to 0$和$0 \to C_1 \to C_2 \to C_3 \to 0$，并且对$j = 1, 2, 3$，各列$0 \to A_j \to B_j \to C_j \to 0$都是正合的。若前两行正合，则第三行也正合。
:::

::: proof
将@thm:abc-snake应用于从第一行到第二行的映射，竖直映射为$\alpha_j \colon A_j \to B_j$。每个$\alpha_j$都是单射，因此其核为$0$，其余核为$B_j \to C_j$。余核之间的映射就是第三行中的映射$C_1 \to C_2 \to C_3$，因为图可交换且$B_j \to C_j$是满射。六项序列为$0 \to 0 \to 0 \to C_1 \to C_2 \to C_3$，并且在$C_2$处正合。在$C_1$处的正合性说明$C_1 \to C_2$是单射，因为它的核是$\ker \alpha_3 = 0$的像。映射$B_2 \to B_3$是满射，因此$C_2 \to C_3$是满射。所以$0 \to C_1 \to C_2 \to C_3 \to 0$正合。
:::

例如，设前两行均为$0 \to \mathbb{Z} \xrightarrow{i_1} \mathbb{Z}^2 \xrightarrow{p_2} \mathbb{Z} \to 0$，且每个映射$\alpha_j$都是乘以$2$。对$n = 1, 2, 1$，各列为$0 \to \mathbb{Z}^{n} \xrightarrow{2} \mathbb{Z}^{n} \to (\mathbb{Z}/2)^{n} \to 0$，引理表明$0 \to \mathbb{Z}/2 \to (\mathbb{Z}/2)^2 \to \mathbb{Z}/2 \to 0$正合。

::: check chk:abc-chase
1. 在五引理中，第1部分没有用到哪个假设？
2. 对蛇图，两行均为$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$，竖直映射为$0$、$0$、$0$，计算$\delta$。
3. 对于行$0 \to \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0 \to 0$和竖直映射$3$、$3$、$0$，写出六项序列。
:::
