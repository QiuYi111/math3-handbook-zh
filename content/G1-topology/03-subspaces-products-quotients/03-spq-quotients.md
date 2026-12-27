---
title: 商空间
---

集合$X$上的等价关系$\sim$给出由等价类组成的商集$X/{\sim}$，以及把每个点映到其等价类的映射$q \colon X \to X/{\sim}$（@def:quotient-set）。若$X$是拓扑空间，就赋予$X/{\sim}$使$q$连续的最细拓扑。

::: definition def:spq-quotient (商拓扑)
设$X$是带等价关系$\sim$的拓扑空间，设$q \colon X \to X/{\sim}$是商映射。$X/{\sim}$上的**商拓扑**是$q$的最终拓扑：一个由等价类组成的集合$V$是开集，当且仅当$q^{-1}(V)$在$X$中是开集。
:::

::: lean def:spq-quotient
:::

集合$q^{-1}(V)$是$V$中所有类的并集。因此，$X/{\sim}$中的开集是由若干等价类组成的族，它们的并在$X$中是开集。通常已给定空间$Y$及一个到它上的满射，我们想知道$Y$是否是这样的商空间。

::: definition def:spq-quotient-map (商映射)
拓扑空间之间满射 $f \colon X \to Y$ 称为 **商映射**，如果对每个 $V \subseteq Y$，集合 $V$ 在 $Y$ 中是开集，当且仅当 $f^{-1}(V)$ 在 $X$ 中是开集。
:::

::: lean def:spq-quotient-map
:::

商映射是连续的，且$Y$具有$f$的最终拓扑。若$f$是商映射，且$x \sim x'$表示$f(x) = f(x')$，则把$x$的类映到$f(x)$的双射$X/{\sim} \to Y$是同胚。因此$Y$是$X$按关系“有相同像”得到的商空间。最终拓扑也给出万有性质，这次适用于在各等价类上取常值的映射。

::: theorem thm:spq-quotient-universal (从商空间出发的映射)
设$f \colon X \to Y$为商映射，设$g \colon X \to Z$连续，且在每个集合$f^{-1}(y)$上取常值。则存在唯一映射$h \colon Y \to Z$满足$h \circ f = g$，且$h$连续。若$g$也是商映射，且$g(x) = g(x')$当且仅当$f(x) = f(x')$，则$h$是同胚。
:::

::: lean thm:spq-quotient-universal
:::

@exr:spq-quotient-universal证明了该定理。要使用它，我们需要一些方法来判断一个映射是否是商映射，接下来的判据涵盖了多种情形。

::: proposition prop:spq-closed-surjection (开满射或闭满射)
一个连续的满射$f \colon X \to Y$，若是开映射或闭映射，则是商映射。
:::

::: proof
设$f^{-1}(V)$是开集。因为$f$是满射，所以$f(f^{-1}(V)) = V$。若$f$是开集，则$V$是开集。若$f$是闭集，则$f(X \setminus f^{-1}(V)) = Y \setminus V$是闭集，所以$V$同样是开集。反过来也成立，因为$f$是连续的。
:::

::: lean prop:spq-closed-surjection
:::

在N3中，从紧致度量空间$K$到度量空间的连续映射是闭映射。$K$的闭子集是紧致的（@prop:cpt-closed-subset），它的像是紧致的（@thm:mcont-compact-image），而紧致集是闭集（@prop:cpt-closed-bounded）。第五章证明这对一般的紧空间同样成立。

::: proposition prop:spq-circle (圆周作为商空间)
让$\sim$在$[0, 1]$上将$0$粘贴到$1$且仅粘贴这些部分。那么$[0, 1]/{\sim}$同胚于圆$S^1$。
:::

::: proof
映射$w(t) = (\cos 2\pi t, \sin 2\pi t)$从$[0, 1]$到$S^1$是连续的，且$w(t) = w(t')$当且仅当$t = t'$或$\{ t, t' \} = \{ 0, 1 \}$。区间$[0, 1]$是紧致的（@thm:cpt-heine-borel），所以$w$是闭映射，因此由@prop:spq-closed-surjection知它是商映射。对$q$和$w$应用@thm:spq-quotient-universal。
:::

同样的证明对正方形也成立。设$\sim$把$(s, 0)$与$(s, 1)$粘合，把$(0, t)$与$(1, t)$粘合；那么四个角落在同一个等价类中。映射$(s, t) \mapsto (w(s), w(t))$从$[0, 1]^2$到$S^1 \times S^1 \subseteq \mathbb{R}^4$连续且为闭映射，并且恰好粘合这些点。因此$[0, 1]^2/{\sim}$同胚于$S^1 \times S^1$。这就是环面$T^2$。空间中的环面@fig:spq-torus是它的另一个副本，用图中映射作同样的证明即可。

::: figure fig:spq-torus {fig=g1-spq-torus width=0.95}
环面分两步得到。（a）把正方形的边$a$粘合，将其卷成圆管，接缝$a$在上方，两个开口端$b$。（b）把两个端面的圆周粘合，圆管弯成环面。
:::

正方形的边以其他方式粘合，会得到其他曲面，如@fig:spq-gluing-words所示。我们沿正方形一圈读取各边，像$a b a^{-1} b^{-1}$这样的边字记录了粘合方式。一个字母表示一对需要粘合的边，粘合后箭头方向一致；指数$-1$表示箭头方向与读取方向相反。边字$a b a^{-1} b$给出克莱因瓶，边字$a b a b$给出射影平面。如果只把一对对边翻转后粘合，就得到莫比乌斯带，如@fig:spq-mobius所示。它只有一个面、一条边。

::: figure fig:spq-gluing-words {fig=g1-spq-gluing-words width=1}
四个正方形及其边字，从左下角开始沿正方形绕一圈读取。同字母的边按箭头方向一致粘合；灰色边保持自由。（a）环面，$a b a^{-1} b^{-1}$。（b）克莱因瓶，$a b a^{-1} b$。（c）射影平面，$a b a b$。（d）莫比乌斯带。
:::

::: figure fig:spq-mobius {fig=g1-spq-mobius width=0.6}
空间中的莫比乌斯带。它那条画得较粗的边是一个圆周，要绕两圈才闭合。细圆周沿带子的中线延伸。
:::

莫比乌斯带和环面位于$\mathbb{R}^3$。克莱因瓶和射影平面不嵌入$\mathbb{R}^3$，但证明需要本卷之外的工具。它们各自嵌入$\mathbb{R}^4$。

另一种粘合是把整个集合缩成一个点。对$A \subseteq X$，把$A$中所有点归为一类、其余每个点各自成一类，得到的关系给出空间$X/A$。区间$[0, 1]/\{ 0, 1 \}$就是@prop:spq-circle中的圆周。同样，把闭圆盘$D^2$的边界圆周缩成一点，得到球面：该映射
$$ g(r \cos\theta, r \sin\theta) = (\sin \pi r \cos\theta, \sin \pi r \sin\theta, -\cos \pi r) $$
把$D^2$映到$S^2$上，把边界圆周映到北极点，并在开圆盘上是单射。它连续且为闭映射，因此$D^2/S^1 \cong S^2$（@fig:spq-collapse）。

::: figure fig:spq-collapse {fig=g1-spq-collapse width=0.85}
（a）闭圆盘$D^2$，边界圆周$S^1$加粗。（b）映射$g$把以圆心为中心的各个圆周映到纬线圈，把整个边界圆周映到北极点$N$。因此$D^2/S^1$是球面。
:::

商空间可能表现得很差。$\mathbb{R}$的商空间可能具有平凡拓扑（@exr:spq-r-mod-q），两个商映射的乘积不一定是商映射。商空间的子空间也不一定具有商拓扑。万有性质在每种情形下都成立，难点在于证明给定的映射是商映射。

::: check chk:spq-quotients
1. 设$f \colon \mathbb{R} \to \{ 0, 1 \}$在$x < 0$时把$x$映为$0$，在$x \ge 0$时映为$1$。求$\{ 0, 1 \}$上使$f$成为商映射的拓扑。
2. 证明当$Y$非空时，投影$p_1 \colon X \times Y \to X$是商映射。
3. 空间$[0, 1]/[0, \tfrac12]$是什么？
:::
