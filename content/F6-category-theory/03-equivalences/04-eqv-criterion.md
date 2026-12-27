---
title: 一个准则
---

要验证该定义，必须构造逆等价$G$和两个自然同构。本节说明，只要$F$具有两个性质就够了。随后，$G$、$\eta$和$\varepsilon$便可由选择得到。

## 到同构意义下每个对象的可达性

::: definition def:eqv-essentially-surjective (本质满射)
若函子$F \colon \mathcal{C} \to \mathcal{D}$使$\mathcal{D}$的每个对象$Y$都同构于某个对象$X$在$\mathcal{C}$中的像$F(X)$，则称该函子**本质满射**。
:::

::: lean def:eqv-essentially-surjective
:::

在对象上满射的函子具有这一性质，$M \colon \mathrm{Mat}_K \to \mathsf{FinVect}_K$也是如此，尽管它在对象上不满射：每个$V$都同构于$K^{\dim V}$。由集合$\{0, \dots, n - 1\}$构成的$\mathsf{FinSet}$的满子范畴的包含函子也具有这一性质。$\mathsf{Ab}$在$\mathsf{Grp}$中的包含函子不具有这一性质，因为$S_3$不同构于任何阿贝尔群。

完全忠实函子也反映同构。

::: lemma lem:eqv-reflect (完全忠实函子反映同构)
设$F$完全忠实，$f \colon X \to X'$是使$F(f)$成为同构的态射。则$f$是同构。因此$F(X) \cong F(X')$蕴含$X \cong X'$。
:::

::: proof
由于$F$是满的，存在$g \colon X' \to X$使$F(f)^{-1} = F(g)$。于是$F(g \circ f) = 1_{F(X)} = F(1_X)$，且$F$是忠实的，所以$g \circ f = 1_X$。同理可得$f \circ g = 1_{X'}$。对于第二个结论，同构$F(X) \to F(X')$是某个$f$的像$F(f)$，因为$F$是满的。
:::

::: lean lem:eqv-reflect
:::

## 判据

::: theorem thm:eqv-criterion (等价的判据)
函子$F \colon \mathcal{C} \to \mathcal{D}$是范畴等价的一部分，当且仅当它完全忠实且本质满射。
:::

::: proof
先设$(F, G, \eta, \varepsilon)$是等价。由$\varepsilon_Y$可知，每个$Y$都同构于$F(G(Y))$，所以$F$具有@def:eqv-essentially-surjective的性质。设$f, f' \colon X \to X'$且$F(f) = F(f')$。$\eta$的自然性给出$f = \eta_{X'}^{-1} \circ G(F(f)) \circ \eta_X$，$f'$也有同样的公式。因此$f = f'$，且$F$是忠实的。由@prop:eqv-inverse的对称性，$G$也是忠实的。现设$g \colon F(X) \to F(X')$，并设$f = \eta_{X'}^{-1} \circ G(g) \circ \eta_X$。由自然性得$G(F(f)) = \eta_{X'} \circ f \circ \eta_X^{-1} = G(g)$。由于$G$是忠实的，$F(f) = g$，所以$F$是满的。

反之，设$F$完全忠实，且$\mathcal{D}$的每个对象都同构于某个$F(X)$。对$\mathcal{D}$的每个对象$Y$，取$\mathcal{C}$的对象$G(Y)$和同构$\varepsilon_Y \colon F(G(Y)) \to Y$。对$g \colon Y \to Y'$，恰有唯一的$h \colon G(Y) \to G(Y')$，使态射$\varepsilon_{Y'}^{-1} \circ g \circ \varepsilon_Y \colon F(G(Y)) \to F(G(Y'))$为$F(h)$；令$G(g) = h$。这样定义的是@fig:eqv-criterion。于是
$$ F(G(g') \circ G(g)) = \varepsilon_{Y''}^{-1} \circ g' \circ \varepsilon_{Y'} \circ \varepsilon_{Y'}^{-1} \circ g \circ \varepsilon_Y = F(G(g' \circ g)) , $$
并且 $F(G(1_Y)) = 1 = F(1_{G(Y)})$。由于 $F$是忠实的，$G$是一个函子。由构造可知 $\varepsilon_{Y'} \circ F(G(g)) = g \circ \varepsilon_Y$，因此 $\varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}}$是自然同构。

对$\mathcal{C}$中的$X$，令$\eta_X \colon X \to G(F(X))$为满足$F(\eta_X) = \varepsilon_{F(X)}^{-1}$的唯一态射。由@lem:eqv-reflect可知它是同构。对$f \colon X \to X'$，$\varepsilon$在$F(f)$处的自然性给出
$$ F(G(F(f)) \circ \eta_X) = F(G(F(f))) \circ \varepsilon_{F(X)}^{-1} = \varepsilon_{F(X')}^{-1} \circ F(f) = F(\eta_{X'} \circ f) . $$
因为$F$是忠实的，$G(F(f)) \circ \eta_X = \eta_{X'} \circ f$，且$\eta$是自然的。
:::

::: lean thm:eqv-criterion
:::

::: figure fig:eqv-criterion {fig=f6-eqv-criterion width=0.7}
判据如何在态射$g \colon Y \to Y'$上定义$G$。用强调色标出所选同构$\varepsilon_Y$和$\varepsilon_{Y'}$。上面那个箭头$\varepsilon_{Y'}^{-1} \circ g \circ \varepsilon_Y$恰好在唯一一个$h$下等于$F(h)$，$G(g)$就是该$h$。程序取$\mathsf{B}S_2$在@fig:eqv-equivalence的群胚中的包含函子，按此方式构造$G$，并检验每个$h$存在且唯一，以及$G$是函子。
:::

## 选择

证明为$\mathcal{D}$的每个对象$Y$选取一个对象$G(Y)$和一个同构$\varepsilon_Y$。对小范畴，这是对一族非空集合使用选择公理；对大范畴（如$\mathsf{FinVect}_K$），这是对类作选择，本书允许，详见@thm:eqv-mat-vect证明之后的说明。不同的选择给出不同的函子$G$，而@exr:eqv-unique-inverse表明任意两个这样的函子都自然同构。因此逆等价在自然同构意义下唯一，这正是定义所能要求的。

该定理还说明，在作此选择之前，线性映射的矩阵没有不变的意义。由@prop:fnt-mat-vect可知，函子$M$完全忠实；每个空间$V$都同构于$K^{\dim V}$，因此@thm:eqv-criterion再次推出@thm:eqv-mat-vect，其中$G$由所选基构造。

## 检验判据

对于有限范畴之间的函子，两个性质都可以通过有限次检验来验证。完全忠实就是第 2 章的检验。对于第二个性质，$\mathcal{D}$的每个对象$y$都需要一个对象$x$和一个同构$F(x) \to y$。

::: algorithm alg:eqv-check (这个函子是等价吗？)
1. 检验$F$是否忠实且满，如第 2 章所述
2. 对于$\mathcal{D}$中的每一个对象$y$
3. | 在$\mathcal{C}$的对象$x$中搜索具有逆的态射$F(x) \to y$
4. | 若找不到，则$F$不是等价
5. $F$是等价，当且仅当它完全忠实，并且对每个$y$搜索都成功。
:::

::: lean alg:eqv-check
:::

```go file=examples/F6/equiv/equiv.go region=check
faithful, full := functors.FullFaithful(F)
fullyFaithful = faithful && full
essSurj = true
for y := 0; y < F.D.Objects; y++ {
    hit := false
    for x := 0; x < F.C.Objects && !hit; x++ {
        for _, f := range F.D.Hom(F.Ob[x], y) {
            if _, ok := F.D.Inverse(f); ok {
                hit = true // F(x) ≅ y
                break
            }
        }
    }
    if !hit {
        essSurj = false
    }
}
```

测试程序`TestTwoIsNotEquivalentToOne`把函子从$\mathsf{2}$映到$\mathsf{1}$。它到达每个对象，但不是满的：$\mathsf{2}$中从$1$到$0$的同态集为空，而像的同态集含恒等态射。因此由这个函子，$\mathsf{2}$和$\mathsf{1}$不是等价的；@exr:eqv-two-one表明没有任何函子能做到。

::: check chk:eqv-criterion
1. 每个集合是否都同构于某个群的底层集合？每个群是否都同构于某个自由群？这些答案对忘却函子$\mathsf{Grp} \to \mathsf{Set}$和自由群函子说明了什么？
2. 由$\mathsf{Ab}$中的有限阿贝尔群构成的满子范畴，到$\mathsf{Ab}$的包含函子是否是一个等价？
3. 设$F \colon \mathcal{C} \to \mathcal{D}$是满忠实函子，设$\mathcal{D}'$是$\mathcal{D}$中所有同构于某个$F(X)$的对象构成的满子范畴。证明$F$给出一个等价$\mathcal{C} \simeq \mathcal{D}'$。
:::
