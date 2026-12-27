---
title: 答案与解法
---

## 自我检测

::: answer chk:mnd-examples
1. $\mu_X([[b], [\,], [a, b], [a]]) = [b, a, b, a]$，以及 $\eta_X^\ast([b, a]) = [[b], [a]]$。
2. 集合$\{\{a\}\}$和集合$\{\varnothing, \{a\}\}$。
3. $\mu_X(2, (2, x)) = (4, x) = (1, x)$，因为 $4 = 1$ 在 $\mathbb{Z}/3$ 中。又因为 $\eta_{T(X)}(1, x) = (0, (1, x))$，$\mu_X$ 将其送回 $(1, x)$。
:::

::: answer chk:mnd-definition
1. $G F(X) = (X \times Y)^Y$，而 $\eta_X(x)$ 是函数 $y \mapsto (x, y)$。这就是@sec:mnd-programs的状态单子，其中 $S = Y$。
2. 第一个映射是单调的：对每个 $x$ 都有 $x \le c(x)$，且 $c(c(x)) = c(x)$，所以它是单子。第二个不单调，因为 $0 \le 1$，但 $c(0) = 2 > 1 = c(1)$。所以它不是函子。
3. $T(T(S))$的元素是自由群 $F(S)$ 的元素及其逆元构成的词。映射 $\mu_S$ 给出它在 $F(S)$ 中的乘积。它先把约化词依次拼接，再约化。指数为 $-1$ 的词按逆序书写，并取逆元。
:::

::: answer chk:mnd-algebras
1. 乘积 $x y = \max(x, y)$，单位 $0$。
2. 不对。无限集 $A \subseteq \mathbb{N}$ 在 $\mathbb{N}$ 中没有最大元素，也没有最小上界。由 @prop:mnd-power-set-algebras 可知，$a(A)$ 会是它的最小上界。
3. 设 $x_i$ 是闭集，$m$ 是它们的最大下界。则 $m \le x_i$ 对每个 $i$ 给出 $c(m) \le c(x_i) = x_i$，所以 $c(m) \le m$。结合 $m \le c(m)$，可得 $c(m) = m$。
:::

::: answer chk:mnd-kleisli
1. 恒等映射是 $\eta_X(x) = \{x\}$，即对角关系 $\{(x, x) : x \in X\}$。
2. $(g \circ_T f)(0) = g(0) \, g(0) = [0, 1, 0, 1]$，和 $(f \circ_T g)(0) = f(0) \, f(1) = [0, 0, 1, 1]$。
3. $K(G)$ 是 $G$ 的集合，配上一个映射：对由 $G$ 的元素及其逆元构成的词，在 $G$ 中计算其乘积。
:::

::: answer chk:mnd-beck
1. $T(a) = a + 1$。它把位于 $T(X)$ 中的内新点映射到 $a(\ast) = x_0$，并把外新点映射到 $T(X)$ 的新点。
2. 分裂余等化子由复合的四个等式给出。每个函子都保持这几个等式，而这些等式使它成为余等化子，不需要其他条件。一般的余等化子由泛性质给出，该性质涉及范畴中的所有态射。例如，在 $\mathsf{Grp}$ 中，$0$ 和 $n \mapsto 2n$ 在 $\mathbb{Z}$ 上的余等化子是 $\mathbb{Z} \to \mathbb{Z}/2$，但在 $\mathsf{Set}$ 中，相同映射的余等化子有无穷多个元素。
3. 不对。离散空间函子是 $U \colon \mathsf{Haus} \to \mathsf{Set}$ 的左伴随。至于 $\mathsf{Top}$，单子是恒等函数，且 $K = U$。这个 $K$ 不是满的：从带有通常拓扑的 $\mathbb{R}$ 到离散 $\mathbb{R}$ 的恒等映射不连续。
:::

::: answer chk:mnd-ultrafilter
1. $\widehat{A}$ 只有一个元素，即 $a$ 的主超滤子。
2. $\eta_{\mathbb{N}}$的像就是主超滤子。$n$的主超滤子包含$\{n\}$，而包含$\mathbb{N} \setminus \{n\}$的超滤子不包含$\{n\}$。
3. $(0, 1/n]$构成一个滤子基，因此根据超滤子引理，它们包含于某个超滤子$\mathcal{U}$中。若$\mathcal{U}$收敛于$x \in (0, 1]$，则$(x/2, 1]$和$(0, x/2]$都会属于$\mathcal{U}$，但二者互不相交。
:::

::: answer chk:mnd-programs
1. $T(f)(m) = m \gg\!= (\eta \circ f)$。对于 $f(x) = x + 1$，它把 $[1, 2]$ 映射到 $[2] \, [3] = [2, 3]$。
2. 第一次取号（tick）返回 $3$，并把状态设为 $4$。第二次返回 $4$，并把状态设为 $5$。
3. `safeDiv 7 2`是`some 3`，且`safeDiv 3 0`是`none`，所以`twoSteps 7 2 0 = none`。
:::

## 练习题

::: solution exr:mnd-maybe-laws
写出 $T(X) = \{a, \ast\}$、$T(T(X)) = \{a, \ast, \ast'\}$ 和 $T(T(T(X))) = \{a, \ast, \ast', \ast''\}$，每个新点都加在外面。然后写出 $\eta_X(a) = a$。$\mu_X$ 保持 $a$ 和 $\ast$，把 $\ast'$ 映射到 $\ast$。映射 $\eta_{T(X)}$ 是包含映射，$T(\eta_X)$ 把 $a \mapsto a$ 和 $\ast \mapsto \ast'$ 映射过去。因此 $\mu_X \circ \eta_{T(X)}$ 和 $\mu_X \circ T(\eta_X)$ 是 $\{a, \ast\}$ 的恒等映射。

映射 $\mu_{T(X)}$ 保持 $a$ 和 $\ast$，把 $\ast'$ 和 $\ast''$ 映射到 $\ast'$。映射 $T(\mu_X)$ 保持 $a$，把 $\ast$ 和 $\ast'$ 映射到 $\ast$，把 $\ast''$ 映射到 $\ast'$。与 $\mu_X$ 复合的两个复合映射，都把 $a$ 映射到 $a$，并把三个新点映射到 $\ast$。

对于 $f \colon \{a, b\} \to \{a\}$，$T(f) \circ \mu_{\{a, b\}}$ 和 $\mu_{\{a\}} \circ T(T(f))$ 都把 $a$ 和 $b$ 映射到 $a$，并把两个新点映射到 $\ast$。
:::

::: solution exr:mnd-maybe-algebras
单位律 $a \circ \eta_X = 1$ 表示：对每个 $x \in X$，都有 $a(x) = x$。所以 $a$ 由 $x_0 = a(\ast)$ 给出，且 $X$ 非空。反之，设 $a$ 是 $X$ 上的恒等映射，满足 $a(\ast) = x_0$。结合律在 $X$ 上成立。在内新点处，$\mu_X$ 先给出 $\ast$，再给出 $x_0$；而 $T(a)$ 先给出 $a(\ast) = x_0$，再给出 $x_0$。在外新点处，两条路径都先给出 $\ast$，再给出 $x_0$。映射 $f$ 是态射 $(X, a) \to (Y, b)$，当且仅当 $f \circ a = b \circ T(f)$。在 $X$ 上这总成立；在 $\ast$ 处，它表示 $f(x_0) = y_0$。
:::

::: solution exr:mnd-ab-monad
单子把 $S$ 映射到有限形式和 $\sum n_s e_s$ 的集合 $\mathbb{Z}^{(S)}$，把映射 $f$ 映射到 $\sum n_s e_s \mapsto \sum n_s e_{f(s)}$。单位是 $\eta_S(s) = e_s$。余单位 $\varepsilon_A$ 把 $\sum n_a e_a$ 映射到 $\sum n_a a$，并在 $A$ 中计算，因此 $\mu_S$ 把 $\sum n_v e_v$（其中 $v$ 是 $\mathbb{Z}^{(S)}$ 的元素）映射到 $\mathbb{Z}^{(S)}$ 中的和 $\sum n_v v$。这里 $\mu_S(2 e_u + 3 e_v) = 2(e_x - e_y) + 3 e_y = 2 e_x + e_y$。
:::

::: solution exr:mnd-two-point
由 @prop:mnd-closure-operator 可知，单子是单调映射 $c$，满足 $x \le c(x)$ 和 $c(c(x)) = c(x)$。于是 $c(1) = 1$，且 $c(0)$ 是 $0$ 或 $1$。两种选择都是单调且幂等的。前一种是恒等映射。后一种满足 $c(0) = c(1) = 1$，其唯一的代数是 $1$，因为 $c(0) \not\le 0$。
:::

::: solution exr:mnd-kleisli-partial
对于部分函数 $f \colon X \to Y$，映射 $L(f) = \varepsilon_{F(Y)} \circ F(f)$ 是映射 $X + 1 \to Y + 1$：它在定义 $f$ 的地方与 $f$ 一致，并把其他点和 $\ast$ 映射到 $\ast$。部分函数 $f$ 是 $L(f)$ 到 $X$ 的限制，所以 $L$ 是忠实的。带基点的集合之间的映射 $g \colon X + 1 \to Y + 1$ 把 $\ast$ 映射到 $\ast$，所以它是部分函数 $L$，该部分函数在 $x$ 处有定义，且 $g(x) \ne \ast$。所以 $L$ 是满的。带基点的集合 $(Y, y_0)$ 与 $L(Y \setminus \{y_0\})$ 同构，同构映射在 $Y \setminus \{y_0\}$ 上恒等，并把 $y_0$ 映射到 $\ast$。所以 $L$ 是本质满的，并由 @thm:eqv-criterion 构成等价。对每个 $X + 1$，一次性固定新点 $\ast$，且 $\ast \ne 0$。于是 $L$ 不是同构：$L(X)$ 的基点总是 $\ast$，所以带基点的集合 $(\mathbb{N}, 0)$ 不具有 $L(X)$ 的形式。
:::

::: solution exr:mnd-power-set-algebras
单位律成立，因为 $\sup \{x\} = x$。再看结合律：设 $\mathcal{A}$ 是一族子集。元素 $u$ 是 $\bigcup \mathcal{A}$ 的上界，当且仅当它是每个 $A \in \mathcal{A}$ 的上界，即对每个 $A \in \mathcal{A}$，都有 $u \ge \sup A$。所以 $\sup \bigcup \mathcal{A} = \sup \{\sup A : A \in \mathcal{A}\}$。两个构造互逆，因为在完备格中，$\sup \{x, y\} = y$ 当且仅当 $x \le y$。

两个这样的代数之间的映射$f$是态射，当且仅当$f(\sup A) = \sup f(A)$对每个$A$成立，这意味着$f$保持所有最小上界。这样的映射是单调的：由$x \le y$可得$f(y) = f(\sup \{x, y\}) = \sup \{f(x), f(y)\} \ge f(x)$。
:::

::: solution exr:mnd-action-algebras
单位律说明 $a(e, x) = x$。结合律在 $(g, (h, x))$中表示为 $a(g h, x) = a(g, a(h, x))$，因为 $\mu$得出 $(g h, x)$，而 $T(a)$得出 $(g, a(h, x))$。这些是作用的公理。一个态射满足 $f(a(g, x)) = b(g, f(x))$，即 $f(g x) = g f(x)$。

设$F(X) = G \times X$，其作用为$g (h, x) = (g h, x)$。从$G$-集合$\varphi \colon G \times X \to Y$出发的映射满足$\varphi(g, x) = g \varphi(e, x)$，因此由映射$x \mapsto \varphi(e, x)$确定，且每一个映射$X \to Y$都如此得到。所以$F$是遗忘函子的左伴随，单位为$\eta_X(x) = (e, x)$。余单位是作用映射$G \times Y \to Y$，因此$\mu_X(g, (h, x)) = (g h, x)$。

$\mathbb{Z}/2$ 在 $\{0, 1, 2\}$ 上的作用由 $1$ 的像给出，这是一个带有 $p^2 = 1$ 的排列 $p$。共有 $4$ 种：恒等排列和三个对换。
:::

::: solution exr:mnd-ab-monadic
自由阿贝尔群$\mathbb{Z}^{(S)}$是$U$（@ex:adj-free-three）的左伴随。设$f, g \colon A \to B$是阿贝尔群同态，$e \colon B \to C$、$s$和$t$是$U(f)$与$U(g)$的分裂余等化子。如同证明@prop:mnd-grp-monadic中一样，$c + c' = e(s(c) + s(c'))$满足$e(b) + e(b') = e(b + b')$，并使$C$成为群，$e$成为同态。该群是阿贝尔群，因为$e(b) + e(b') = e(b + b') = e(b' + b) = e(b') + e(b)$，且$e$是满射。满足$h \circ f = h \circ g$的同态$h$的分解为$h \circ s$，由同样的计算可知它是同态。若$U(q)$是同态$q$的余等化子，则满足$\varphi \circ q = e$的双射$\varphi$是同态。因此，$U$生成$U$-分裂对的余等化子，且由@thm:mnd-beck可知$U$是单态的。
:::

::: solution exr:mnd-comonad-product
对于余单位法则，$\varepsilon_{T(X)}(\delta_X(x, a)) = \varepsilon_{T(X)}((x, a), a) = (x, a)$和$T(\varepsilon_X)((x, a), a) = (\varepsilon_X(x, a), a) = (x, a)$。对于余结合法则，$T(\delta_X) \circ \delta_X$和$\delta_{T(X)} \circ \delta_X$都将$(x, a)$映射到$(((x, a), a), a)$。

记$c(x) = (c_1(x), \varphi(x))$。余单位律说明$c_1(x) = x$，因此对映射$\varphi \colon X \to A$有$c(x) = (x, \varphi(x))$。于是余结合律对每个$\varphi$成立，因为两边都将$x$映射到$((x, \varphi(x)), \varphi(x))$。

设$\Sigma \colon \mathsf{Set}/A \to \mathsf{Set}$将映射$p \colon Y \to A$送到$Y$，设$R(X)$为投影$X \times A \to A$。从$p$到$R(X)$的$A$上的映射是一对$(u, p)$和$u \colon Y \to X$，即$\mathsf{Set}(\Sigma(p), X) \cong (\mathsf{Set}/A)(p, R(X))$和$\Sigma \dashv R$。余单子$\Sigma R$将$X$送到$X \times A$，以投影为余单位。
:::

::: solution exr:mnd-from-adjunction
设$\delta_Y = F(\eta_{G(Y)})$。$\eta$在$G(h)$处的自然性给出$\eta_{G(Y')} \circ G(h) = G F G(h) \circ \eta_{G(Y)}$，作用$F$可得$\delta$是自然的。第一个余单位律$\varepsilon_{F G(Y)} \circ F(\eta_{G(Y)}) = 1$是$X = G(Y)$处的第一个三角恒等式。第二个是$F G(\varepsilon_Y) \circ F(\eta_{G(Y)}) = F(G(\varepsilon_Y) \circ \eta_{G(Y)}) = 1$，由第二个三角恒等式得到。对余结合律，$\eta$在态射$\eta_{G(Y)}$处的自然性给出$G F(\eta_{G(Y)}) \circ \eta_{G(Y)} = \eta_{G F G(Y)} \circ \eta_{G(Y)}$。作用$F$得$F G(\delta_Y) \circ \delta_Y = \delta_{F G(Y)} \circ \delta_Y$。

对于自由幺半群伴随，$F G(M) = U(M)^\ast$是元素为$M$的自由幺半群。余单位$\varepsilon_M$将一个词展开，而$\delta_M = F(\eta_{U(M)})$将每个字母$(m)$替换为单字母词$((m))$。因此$\delta_M((m_1)(m_2)) = ((m_1))((m_2))$是一个长度为$2$的词，其字母是长度为$1$的词。
:::

::: solution exr:mnd-list-monoids
单位律成立，因为单个元素的乘积就是该元素。设$L = [w_1, \dots, w_k]$是列表的列表。那么$a(\mu_M(L))$是$w_i$的连接之积。由归纳法可得一般结合律，据此它等于$a(w_i)$的乘积，其中空列表贡献单位元。即$a(T(a)(L))$。因此$(M, a)$是代数。

从幺半群出发，代数给出$a([\,]) = e$和$a([x, y]) = x y$，即同一个幺半群。从代数出发，幺半群给出取乘积的映射，由@thm:mnd-list-monoids的证明可知它就是$a$。按该证明中态射的对应关系，将$M$送到$(M, a)$、将$h$送到$h$的函子$\mathsf{Mon} \to \mathsf{Set}^T$是范畴的同构。它是比较函子，因为$K(M) = (U(M), U(\varepsilon_M))$和$U(\varepsilon_M)$会乘出列表。
:::

::: solution exr:mnd-initial-terminal
设$\varphi(h) = G(h) \circ \eta_X$是伴随关系中的双射$\mathcal{D}(F(X), Y) \to \mathcal{C}(X, G(Y))$，其逆为$f \mapsto \varepsilon_Y \circ F(f)$。因此，$L$在每个同态集合上都是$\varphi^{-1}$。它将恒等态射映射为恒等态射，因为$L(\eta_X) = \varepsilon_{F(X)} \circ F(\eta_X) = 1$。对于$f \colon X \to T(Y)$和$g \colon Y \to T(Z)$，$\varepsilon$在$\varepsilon_{F(Z)}$和$F(g)$处的自然性给出
$$ L(g \circ_T f) = \varepsilon_{F(Z)} \circ F G(\varepsilon_{F(Z)}) \circ F G F(g) \circ F(f) = \varepsilon_{F(Z)} \circ F(g) \circ \varepsilon_{F(Y)} \circ F(f) = L(g) \circ L(f) . $$
接下来，$G(L(f)) = G(\varepsilon_{F(Y)}) \circ G F(f) = \mu_Y \circ T(f) = G_T(f)$，并利用三角恒等式得到$L(F_T(f)) = \varepsilon_{F(Y)} \circ F(\eta_Y) \circ F(f) = F(f)$。

设$L'$为另一个这样的函子。则$L'(X) = L'(F_T(X)) = F(X)$。对于$f \colon X \to T(Y)$，态射$L'(f) \colon F(X) \to F(Y)$具有$\varphi(L'(f)) = G_T(f) \circ \eta_X = \mu_Y \circ \eta_{T(Y)} \circ f = f$，由$\eta$的自然性可知。由于$\varphi$是双射，故$L'(f) = \varphi^{-1}(f) = L(f)$。

由于$L$在同态集上是$\varphi^{-1}$，因此它是全忠实函子。它的像落在$\mathcal{D}$中由对象$F(X)$组成的全子范畴内，并达到其中每个对象。所以由@thm:eqv-criterion可知，$L$是该子范畴上的等价。
:::

::: solution exr:mnd-beck
设$G = U^T$，并设$\mathcal{C}$中有$f, g \colon (A, \alpha) \to (B, b)$及分裂余等化子$e$、$s$、$t$。记$c = e \circ b \circ T(s)$。利用$s \circ e = g \circ t$，等式$b \circ T(g) = g \circ \alpha$，然后$e \circ g = e \circ f$，等式$f \circ \alpha = b \circ T(f)$和$f \circ t = 1$：
$$ c \circ T(e) = e \circ b \circ T(g) \circ T(t) = e \circ g \circ \alpha \circ T(t) = e \circ f \circ \alpha \circ T(t) = e \circ b \circ T(f \circ t) = e \circ b . $$
单位律是$c \circ \eta_C = e \circ b \circ \eta_B \circ s = e \circ s = 1$。对结合律，$T(T(e))$是分裂满射，且在它之后$c \circ \mu_C$和$c \circ T(c)$都等于$e \circ b \circ T(b)$，这由等式$c \circ T(e) = e \circ b$和$(B, b)$的法则可得。所以$(C, c)$是代数，且$e$是代数态射。由于$T(e)$是满射，$c$是唯一这样的结构。

设$h \colon (B, b) \to (Z, z)$是代数态射，满足$h \circ f = h \circ g$。在$\mathcal{C}$中，有$h = k \circ e$，其中$k = h \circ s$。则$k \circ c \circ T(e) = h \circ b = z \circ T(h) = z \circ T(k) \circ T(e)$，消去$T(e)$得$k$是代数态射。所以$e$是$\mathcal{C}^T$中的余等化子。若代数态射$q \colon (B, b) \to (Y, y)$的$U^T(q)$是余等化子，设$\varphi \colon Y \to C$是满足$\varphi \circ q = e$的同构。则$q$是分裂满射，同样的消去表明$\varphi$是代数态射。所以$q$是$\mathcal{C}^T$中的余等化子。因此$U^T$生成$U^T$-分裂对的余等化子。

对单态的$G = U^T \circ K$，$\mathcal{D}$中的$G$-分裂对$f, g$给出$U^T$-分裂对$K(f), K(g)$。其生成的余等化子$q \colon K(B) \to (C, c)$同构于$K(q')$，其中$q' \colon B \to Y$是态射，因为$K$是满的且本质满射。于是$q'$是余等化子，因为等价反映余等化子，且$G(q')$同构于$e$。同样，$G$反映这些余等化子，因为$U^T$和$K$都如此。
:::

::: solution exr:mnd-chaus
集合$\widehat{A}$覆盖$\beta X$和$\widehat{A} \cap \widehat{B} = \widehat{A \cap B}$，因此构成一个基。对$\mathcal{U} \ne \mathcal{V}$，存在$A \in \mathcal{U}$使$X \setminus A \in \mathcal{V}$成立，且$\widehat{A}$与$\widehat{X \setminus A}$是不相交的邻域。所以$\beta X$是豪斯多夫空间。假设基本集$\widehat{A_i}$覆盖$\beta X$但没有有限子覆盖。那么$X \setminus A_i$的每个有限交都非空，所以这些集合构成滤子基；由@thm:club-ultrafilter-exists可知，它包含在超滤子$\mathcal{U}$中。这个$\mathcal{U}$不在任何$\widehat{A_i}$中，矛盾。所以$\beta X$是紧致的。

设$f \colon X \to K$，其中$K$是紧致的豪斯多夫空间，令$\bar f(\mathcal{U}) = \lim f(\mathcal{U})$。则$\bar f(\eta_X(x)) = f(x)$。为证连续性，设$V$是开集，且$\bar f(\mathcal{U}) \in V$。由于$K$是正则的，存在开集$W$，使$\bar f(\mathcal{U}) \in W$且$\overline{W} \subseteq V$。于是$A = f^{-1}(W) \in \mathcal{U}$。对每个$\mathcal{U}' \in \widehat{A}$，闭集$\overline{W}$包含于$f(\mathcal{U}')$，所以$\lim f(\mathcal{U}') \in \overline{W} \subseteq V$。因此$\widehat{A} \subseteq \bar f^{-1}(V)$。每个非空基本集$\widehat{A}$包含一个主超滤子，所以$\eta_X(X)$是稠密的；而到豪斯多夫空间的两个连续映射若在其上相等，则必相等。所以$\eta_X$是万有箭头，且$X \mapsto \beta X$是遗忘函子（@thm:adj-universal-arrows）的左伴随。

单子把$X$送到集合$\beta X$，并带有单位$\eta_X$。在$K$处的余单位扩展了恒等映射，所以它是$\mathcal{U} \mapsto \lim \mathcal{U}$；而$\mu_X(\mathfrak{U})$是$\mathfrak{U}$在$\beta X$中的极限。设$\mathcal{V} = \{A : \widehat{A} \in \mathfrak{U}\}$。点$\mathcal{V}$的基本邻域是满足$A \in \mathcal{V}$的$\widehat{A}$，它们都属于$\mathfrak{U}$。因此$\mathfrak{U}$收敛于$\mathcal{V}$，而$\mu_X$是超滤子单子的乘法。在有限集$X$上，空间$\beta X$是带有离散拓扑的$X$，所以该单子在双射$\eta_X$的意义下是恒等单子。
:::

::: solution exr:mnd-manes
集合$\varnothing$和$X$是闭集，任意多个闭集的交集仍是闭集。若$A \cup B \in \mathcal{U}$，则$A \in \mathcal{U}$或$B \in \mathcal{U}$，所以当$A$和$B$是闭集时，$a(\mathcal{U}) \in A \cup B$成立。因此闭集构成一个拓扑。

设$c(A) = \{a(\mathcal{U}) : A \in \mathcal{U}\}$。它包含$A$（由主超滤子可知），并且每个包含$A$的闭集都包含$c(A)$。我们来证明$c(A)$是闭集。设$c(A) \in \mathcal{U}$。对$B \in \mathcal{U}$，集合$B \cap c(A)$非空，因此由$\beta X$组成的集合$S_B = \widehat{A} \cap a^{-1}(B)$也非空。集合$S_B$对有限交封闭，因此包含于$\beta X$上的某个超滤子$\mathfrak{U}$中。于是$\beta a(\mathfrak{U}) \supseteq \mathcal{U}$，所以$\beta a(\mathfrak{U}) = \mathcal{U}$；又因为$\widehat{A} \in \mathfrak{U}$，所以$A \in \mu_X(\mathfrak{U})$。由结合律，$a(\mathcal{U}) = a(\mu_X(\mathfrak{U})) \in c(A)$。因此$c(A)$是$A$的闭包。

若$a(\mathcal{U}) = x$且$O$是包含$x$的开集，则$X \setminus O$是闭集且不包含$a(\mathcal{U})$，所以$X \setminus O \notin \mathcal{U}$且$O \in \mathcal{U}$。因此$\mathcal{U}$收敛于$a(\mathcal{U})$。反之，设$\mathcal{U}$收敛于$x$。则对每个$B \in \mathcal{U}$都有$x \in c(B)$，因此对每个$B \in \mathcal{U}$，集合$\widehat{B} \cap a^{-1}(\{x\})$都非空，它们都包含于某个超滤子$\mathfrak{U}$中。于是$\beta a(\mathfrak{U}) = \eta_X(x)$且$\mu_X(\mathfrak{U}) = \mathcal{U}$，由结合律得$a(\mathcal{U}) = a(\eta_X(x)) = x$。因此每个超滤子都收敛，而且恰好收敛于点$a(\mathcal{U})$。由@thm:fil-compact-ultrafilters可知该空间是紧致的。有两个极限的滤子包含于有两个极限的超滤子中，因此由@thm:fil-closure-filters可知该空间是 Hausdorff 空间。

在紧豪斯多夫空间中，由@thm:fil-closure-filters和@lem:fil-ultra-cluster可知，$x \in \overline{A}$当且仅当存在包含$A$的超滤子收敛于$x$。因此闭集由$\lim$决定，拓扑是唯一的。最后，设$f \colon (X, a) \to (Y, b)$是代数之间的态射，且$B \subseteq Y$是闭集。若$f^{-1}(B) \in \mathcal{U}$，则$B \in \beta f(\mathcal{U})$，所以$f(a(\mathcal{U})) = b(\beta f(\mathcal{U})) \in B$。因此$f^{-1}(B)$是闭集，且$f$是连续的。
:::

::: solution exr:mnd-moggi
记$i_x(y) = (x, y)$，则$t(x, w) = T(i_x)(w)$。对$g \colon Y \to Y'$，有$(1 \times g) \circ i_x = i_x \circ g$，所以$T(1 \times g)(t(x, w)) = t(x, T(g)(w))$。对$h \colon X \to X'$，有$(h \times 1) \circ i_x = i_{h(x)}$，所以$T(h \times 1)(t(x, w)) = t(h(x), w)$。由$\eta$的自然性，$t(x, \eta_Y(y)) = \eta(i_x(y)) = \eta(x, y)$。由$\mu$的自然性，$t(x, \mu_Y(W)) = \mu(T(T(i_x))(W))$。公理的另一边，即在$(x, W)$处的$\mu \circ T(t) \circ t_{X, T(Y)}$，是$\mu(T(t(x, -))(W)) = \mu(T(T(i_x))(W))$。

设$t'$关于$X$是自然的，且$t'_{1, Y}(\ast, w) = T(i_\ast)(w)$。对$x \in X$，令$p_x \colon \{\ast\} \to X$选出$x$。在$p_x$处的自然性给出$t'(x, w) = T(p_x \times 1)(T(i_\ast)(w)) = T(i_x)(w)$。

对$m \colon X \to T(Y)$和$f \colon X \times Y \to T(Z)$，程序`do let y ← m x; f x y`表示映射
$$ x \mapsto \mu_Z\bigl(T(f)(t(x, m(x)))\bigr) . $$
强度把上下文$x$带入计算$m(x)$，使得$f$可以同时使用$x$和$y$。对列表单子来说，它是把$m(x)$的各个条目$y$对应的列表$f(x, y)$拼接起来。
:::

::: solution exr:mnd-compute
`Algebras(Power{}, 3)`返回$6$个映射。由@prop:mnd-power-set-algebras可知，$\{0, 1, 2\}$上的代数是一个完备格，其中$a = \sup$。有$3$个元素的格有最小元$\sup \varnothing$和最大元$\sup X$，第三个元素位于二者之间，因此它是一条链。由$3$个元素组成的链就是那$3! = 6$种序。maybe 单子有$3$个代数，每个对应一种基点的选择。单子$\mathbb{Z}/3 \times -$有$3$个代数，每个对应一个同态$\mathbb{Z}/3 \to S_3$：平凡同态，以及把$1$映到$3$-轮换的另外两个同态。
:::

::: solution exr:mnd-lean
Mathlib 用函子`F ⋙ G`、单位`adj.unit`和作用于`F.obj X`处余单位的乘法`G`构造出`adj.toMonad`。因此两个陈述都由定义成立：

```lean
import Mathlib.CategoryTheory.Monad.Adjunction
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) : adj.toMonad.obj X = G.obj (F.obj X) :=
  rfl

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) :
    adj.toMonad.μ.app X = G.map (adj.counit.app (F.obj X)) :=
  rfl
```
:::
