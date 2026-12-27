---
title: 两个韦伊群
---

现在有两个群作用于$i\mathfrak{t}$。一个是由群$G$得到的$W = N(T)/T$。另一个由反射$s_\alpha$（其中$\alpha \in \Phi$）生成。A9把根系统的这个群称为韦伊群。由@thm:mtor-su2-root可知，第一个群包含第二个群。

镜面$\{ H \in i\mathfrak{t} : \alpha(H) = 0 \}$把$i\mathfrak{t}$切成若干块。$\{ H : \alpha(H) \ne 0 \text{ for all } \alpha \in \Phi \}$的连通分支称为$i\mathfrak{t}$的腔室。每个腔室由各数$\alpha(H)$的符号决定，所以它是凸的。若$G$是环面，则没有镜面，$i\mathfrak{t}$是唯一的腔室。

::: theorem thm:mtor-weyl-roots (两个韦伊群一致) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
设$T$是紧连通李群$G$的一个极大圆子群。

1. $W$由反射$s_\alpha$（其中$\alpha \in \Phi$）生成。
2. 对于$i\mathfrak{t}$的两个腔室$C$和$C'$，恰有一个$w \in W$满足$wC = C'$。所以腔室的个数是$|W|$。
3. $W$是平凡的，当且仅当$G$是环面。
:::

::: proof
*与A9比较。* 设$W'$是由$s_\alpha$生成的群。我们证明$W'$在腔室上传递作用。若$\Phi$为空，则只有一个腔室。否则，如@prop:mtor-roots-a9中那样取$\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$。所有根在$\mathfrak{z}$上都取$0$，且每个$\alpha^\vee$都在$i\mathfrak{t}_{\mathfrak{s}}$中，因为它是一个括号。所以$W'$保持$i\mathfrak{z}$的每个点不动，且每个腔室都是$i\mathfrak{z}$与$i\mathfrak{t}_{\mathfrak{s}}$的一个腔室之和。A9在$\mathfrak{s}_{\mathbb{C}}$的根所张成的实线性空间$E$中工作，使用@thm:rtsp-euclidean的标量积。属于$\gamma \in E$的是满足$\alpha(H) = (\gamma, \alpha)$（对所有$\alpha \in \Phi$）的$H \in i\mathfrak{t}_{\mathfrak{s}}$。这是一个同构，因为根张成$i\mathfrak{t}_{\mathfrak{s}}$的对偶空间（@thm:rtsp-euclidean，第一部分）。它把@def:rsys-chamber的腔室映到$i\mathfrak{t}_{\mathfrak{s}}$的腔室，并把$\alpha$关于$E$的反射映到$s_\alpha$。由@thm:wgrp-regular可知，群$W'$在腔室上传递。

*只有$e$保持一个腔室。* 这是新的一步。设$u \in W$满足$uC = C$，其中$C$是腔室，并设$m$是$u$的阶。取$v_0 \in C$，并令
$$ v = \frac1m\big( v_0 + uv_0 + \dots + u^{m-1}v_0 \big) . $$ {#eq:mtor-average}
因为$C$是凸的，所以$v \in C$。因此$uv = v$，且对所有$\alpha \in \Phi$有$\alpha(v) \ne 0$。设$S$是$\{ \exp(isv) : s \in \mathbb{R} \}$的闭包。它是$T$中的一个环面。$G$中的一个元素与$S$可交换，当且仅当它与所有$\exp(isv)$可交换。所以$Z_G(S)$的李代数由满足$[v, X] = 0$的$X \in \mathfrak{g}$组成。由@eq:mtor-root-spaces可知，它的复化是$\mathfrak{t}_{\mathbb{C}}$，因为对$v$而言没有根取$0$。所以$Z_G(S)$的李代数是$\mathfrak{t}$。由@thm:mtor-centralizer可知，群$Z_G(S)$是连通的，因此$Z_G(S) = T$。设$u = nT$。则$n\exp(isv)n^{-1} = \exp(is\,uv) = \exp(isv)$，所以$n \in Z_G(S) = T$。这意味着$u = e$。

*第一、二、三部分。* 设$w \in W$，设$C$为一个腔室。群$W$置换根，所以$wC$是一个腔室。存在$w' \in W'$满足$w'wC = C$。由上一步$w'w = e$，所以$w = w'^{-1} \in W'$。这是第一部分。第二部分由这两步推出。若$G$不是环面，则存在根$\alpha$，且$s_\alpha \ne e$在$W$中。
:::

所以A9关于韦伊群的结果对$W$成立。选取一个腔室$C$。在$C$上为正的根是正根$\Phi^+$，其中不能写成两个正根之和的根构成一组基$\{\alpha_1, \dots, \alpha_\ell\}$。反射$s_{\alpha_1}, \dots, s_{\alpha_\ell}$生成$W$（@thm:wgrp-generated）。$W$在$i\mathfrak{t}$中的每个轨道与闭腔室$\overline{C}$恰好交于一点（@prop:wgrp-fundamental-domain）。

::: example ex:mtor-weyl-orbit (一个点的轨道)
设$G = SU(3)$，且设$H = \operatorname{diag}(a, b, c)$满足$a + b + c = 0$。轨道$WH$由对角矩阵组成，这些矩阵的对角元相同，只是顺序不同。若$a, b, c$互不相同，则轨道有六个点。若恰有两个相等，则$H$位于一个镜面上，轨道有三个点。对于$H = 0$，轨道只有一个点。@fig:mtor-weyl展示了一个轨道和三个镜面。它的六个点分别位于六个腔室中。

群$SO(5)$在平面中有四条镜面$\theta_1 = 0$、$\theta_2 = 0$、$\theta_1 = \theta_2$和$\theta_1 = -\theta_2$，所以它有八个腔室。它们对应第8.1节中角度的八种变化。$W$是正方形的对称群。
:::

::: figure fig:mtor-weyl {fig=g12-mtor-weyl width=0.6}
平面$i\mathfrak{t}$是$SU(3)$的平面，带有由三对根给出的镜面。六个点是某个$H$在$W$作用下的像。阴影腔室是$\theta_1 > \theta_2 > \theta_3$。虚线六边形连接相邻顶点，它的每条边都垂直于一条镜面。
:::

::: example ex:mtor-inverse (与它们的逆元共轭的元素)
由@prop:mtor-conjugate-in-t可知，$T$中的元素$t$和$t^{-1}$在$G$中共轭，当且仅当对某个$w \in W$有$wt = t^{-1}$。对于拓扑生成元$t$，这表示$w$在$i\mathfrak{t}$上作用为$-1$。所以，$G$中的每个元素都与其逆元共轭，当且仅当$-1$属于$W$。对于$SO(5)$和$Sp(n)$，由于所有符号都可以改变，这一结论成立。对于$SU(3)$则不成立：没有置换能把$\operatorname{diag}(3, -1, -2)$变成$\operatorname{diag}(-3, 1, 2)$。
:::

同样的证明对李代数中的元素也成立。设 $H, H' \in i\mathfrak{t}$，且 $\operatorname{Ad}(g)H = H'$。使用 $\{ \exp(isH) \}$ 的闭包，即备注中 @prop:mtor-conjugate-in-t 之后的 $M$。则存在某个 $w \in W$，使 $wH = H'$ 成立。由 @prop:mtor-maximal 和 @thm:mtor-conjugacy，每个 $X \in \mathfrak{g}$ 都共轭于 $\mathfrak{t}$ 中的一个元素。因此，$G$ 在 $\mathfrak{g}$ 上的轨道对应于闭室 $\overline{C}$ 的点。

::: check chk:mtor-weyl-roots
1. $SO(4)$有多少个室？列出其韦伊群的元素。
2. $SU(3)$ 的韦伊群作用下，点 $\operatorname{diag}(1, 1, -2)$ 的轨道有多少个点？$W$ 中哪些元素保持这个点不变？
3. 对于 $G = SU(2) \times SU(2) \times U(1)$，求 $W$ 并描述各个室。
:::
