---
title: 答案与解法
---

## 自我检查

::: answer chk:lrmg-opening
1. $\sigma(\Pi) - \Pi = -2\sqrt2$具有估值$3$。
2. 和是 $2 + 4 + 2 = 8$。最小多项式是 $g(x) = (x + 1)^4 + 1$，所以 $g'(\Pi) = 4\zeta^3$ 也具有估值 $8$。这并非偶然，因为 $g'(\Pi)$ 是 $\Pi - \sigma_a(\Pi)$ 的乘积。
3. 是的。$3 \cdot 7 = 21 \equiv 5 \pmod 8$，所以$\sigma_3\sigma_7 = \sigma_5$。
:::

::: answer chk:lrmg-monogenic
1. 两个答案都是不对的。由于$(i\sqrt3)^2 = -3$，第一个环在$\mathbb{Z}_3$上具有秩$2$，而$\mathcal{O}_L$具有秩$4$。第二个环是$\mathbb{Z}_3[i]$，同样具有秩$2$。
2. 例如，$x = \zeta_3 + \sqrt2$。取$h(X) = X^2 + X + 1$，得$h(x) = 2 + \sqrt2(2\zeta_3 + 1)$，其赋值为$v_L = 1$。
3. 可以取$x$使$v_L(h(x)) = 1$。当$e = 1$时，@eq:lrmg-basis中只出现$j = 0$，因此类$\alpha$中的每个$a$都是生成元。
:::

::: answer chk:lrmg-lower
1. $G_0$是$L$在$\mathbb{Q}_2(\sqrt5)$上的群，阶为$2$。其非平凡元素将$\Pi = \sqrt3 - 1$映射到$-\sqrt3 - 1$。差的赋值为$v_L(2) = 2$。因此$G_{-1} = G$，$G_0 = G_1$的阶为$2$，且$G_2 = 1$。
2. $\mathcal{O}_L = \mathcal{O}_K[\Pi]$，所以$i_G(\sigma) = v_L(\sigma(\Pi) - \Pi) = v_L(a - 2\Pi)$。断裂点是$i_G(\sigma) - 1$。
3. $\Pi$只在$\mathcal{O}_{L_0}$上生成$\mathcal{O}_L$。对$L = \mathbb{Q}_3(i, \sqrt3)$，令$\sigma(i) = -i$，$\sigma(\sqrt3) = \sqrt3$。则对$\Pi = \sqrt3$有$\frac{\sigma(\Pi)}\Pi = 1$，但$\sigma \notin G_0$。
:::

::: answer chk:lrmg-quotients
1. $\frac{\sigma_4(\Pi)}\Pi - 1 = \frac{\zeta^4 - \zeta}\Pi = \frac{\zeta(\zeta^3 - 1)}\Pi$. 这里 $\zeta^3 - 1 = \Pi^3 + 3\Pi^2 + 3\Pi \equiv \Pi^3 \pmod{\Pi^4}$，因为 $v_L(3) = 6$。所以商是 $\Pi^2$ 模 $\Pi^3$，且 $\theta_2(\sigma_4) = 1$。
2. $\lvert G_0 \rvert = e = 20$，且$G_1$的阶为$5$，即$5$在$20$中的最高幂次。
3. $G_1$是奇数阶群中的$2$-群，因此$G_1 = 1$。于是$e = \lvert G_0 \rvert$是奇数，该扩张是驯分歧的。
:::

::: answer chk:lrmg-herbrand
1. $L/M$的群为$\{1, \sigma_5\}$，断裂点是$3$。因此当$u \leq 3$时$\varphi_{L/M}(u) = u$，当$u \geq 3$时$\varphi_{L/M}(u) = 3 + \frac{u - 3}2$。$G_1$的像的编号为$\varphi_{L/M}(1) = 1$，这就是$\mathbb{Q}_2(i)$的断裂点。
2. $\frac u{e'}$，因为当$t > 0$时$G_t = 1$。
3. 自同构$\sigma_2, \sigma_5, \sigma_8$的像为$s$，每个自同构都有$i_G = 1$。将和除以$e(L/M) = 3$得$1$。在$M$中，素元$\zeta_3 - 1$映射到$\zeta_3^{-1} - 1$。差的赋值为$1$，所以$i_{G/H}(s) = 1$。
:::

::: answer chk:lrmg-upper
1. 这些域是$\mathbb{Q}_2(\sqrt3)$和$\mathbb{Q}_2(\sqrt7)$。由于$21 \equiv 5 \pmod 8$，第三个域是$\mathbb{Q}_2(\sqrt5)$，断裂点为$-1$。
2. 当$-1 \leq v \leq 0$时$G^v = S_3$，当$0 < v \leq \frac32$时$G^v = A_3$，当$v > \frac32$时$G^v = 1$。
3. $\varphi(t) = \frac{9 + 3(t - 1)}9 = 1 + \frac{t - 1}3$是整数，所以$t \equiv 1 \pmod 3$。
:::

::: answer chk:lrmg-cyclotomic
1. 下断裂点是$0$和$4$，上断裂点是$0$和$1$。
2. $a - 1 = -2$给出$i_G(\sigma_{-1}) = 2$。当$n = 3$时，$\{1, \sigma_{-1}\}$的不变域是$\mathbb{Q}_2(\sqrt2)$，断裂点为$2$。
3. $G^{5/2} = G(3)$。这些是满足$a \equiv 1 \pmod{27}$的$a$模$81$，所以阶为$3$。
:::

::: answer chk:lrmg-norm-index
1. $\sqrt3$的范数是$-3$。该扩张是驯分歧的，因此范数为单位的元素，正是其在$\mathbb{F}_3^\times$中的类为平方元素的单位。这些就是$1 + 3\mathbb{Z}_3$中的元素。范数群是$\langle -3 \rangle \times (1 + 3\mathbb{Z}_3)$，指数为$2$。
2. $s(m) = \lfloor \frac{m + 4}3 \rfloor$的值为$1, 1, 2, 2, 2$。
3. 驯分歧情形：看$k^\times$的阶。野分歧情形：映射$x \mapsto x^p$在$k$上是满射，因为$k$有限；$x^p - \beta x$的像的指数为$p$，因为核有$p$个元素。
:::

::: answer chk:lrmg-computing
1. 这些点是$(1, 1)$和$(2, 0)$，因为$v_L(c_1) = \min(2 + 1 - 2, 2 + 2 - 2) = 1$。有一条边的斜率为$-1$，所以断裂点为$1$。根是$1 \pm \sqrt3$，域是$\mathbb{Q}_2(\sqrt3)$。
2. $c_n = a_n = 1$。$g(\Pi x + \Pi)$中$x$的系数是$\Pi g'(\Pi)$，所以$c_1 = \frac{g'(\Pi)}{\Pi^{n - 1}}$。
3. 由$\varphi(1) = 1$得$g_1 = g_0$，最后一段斜率给出$g_0 = 8$。于是$g_2 + g_3 = 8 \cdot \frac12 = 4$。各阶都是$2$的幂，且$g_2 \geq g_3$，所以列表为$8, 8, 2, 2, 1$。
:::

## 练习题

::: solution exr:lrmg-zeta-five
该扩张是次数为$p - 1$的全分歧扩张，且$\Pi = \zeta - 1$。当$a \neq 1$时，数$\zeta^{a - 1}$仍是$p$次本原单位根。因此$\sigma_a(\Pi) - \Pi = \zeta(\zeta^{a - 1} - 1)$的赋值为$1$。于是$G_{-1} = G_0 = G$且$G_1 = 1$。当$u \geq 0$时，赫尔布兰德函数为$\varphi(u) = \frac u{p - 1}$，即当$p = 5$时为$\frac u4$。当$p = 2$时，域为$\mathbb{Q}_2$，且$G = 1$。
:::

::: solution exr:lrmg-sqrt-three
$\sigma(\sqrt3) - \sqrt3 = -2\sqrt3$的赋值为$1$，所以断裂点为$0$。一般地，$G$的阶为$2$，所以当$p$为奇数时，$p$-群$G_1$是平凡的。该扩张是分歧的，所以$G_0 = G$。断裂点为$0$。
:::

::: solution exr:lrmg-phi-nine
$G_0, \dots, G_3$的阶为$6, 3, 3, 1$。所以$\varphi$的取值为$0$、$\frac12$、$1$和$\frac76$。当$0 < u < 2$时斜率为$\frac12$，当$u > 2$时斜率为$\frac16$。反函数在相应区间的斜率分别为$2$和$6$。因此$\psi(1) = 2$和$\psi(2) = 2 + 6 = 8$。数$8$是$\mathbb{Q}_3(\zeta_{27})$中的下一个下断裂点。
:::

::: solution exr:lrmg-norms-unramified
该扩张是次数为$2$的非分歧扩张。由@prop:lunr-norm-units可知，每个单位都是范数，且范数的赋值为偶数。因此范数群由类$1, 3, 5, 7$构成。数$2$不是范数。元素$2 + \sqrt5$的范数是$4 - 5 = -1$。
:::

::: solution exr:lrmg-subgroup-upper
$H$的下断裂点为$2$。子群的函数直到$2$都等于$u$，所以它的上断裂点也是$2$。因此当$v \leq 2$时$H^v = H$，当$v > 2$时$H^v = 1$。$G$的上断裂点为$0$和$1$，且当$0 < v \leq 1$时$G^v = H$。所以当$v \leq 1$时$H \cap G^v = H$，当$v > 1$时$1$。当$1 < v \leq 2$时，这两个群不同。

三次子域对应商群模$\{1, \sigma_8\}$。由@thm:lrmg-upper可知，$G^v$的像当$v \leq 1$时阶为$3$，当$v > 1$时阶为$1$。因此上断裂点为$1$。这个三次扩张的下断裂点为$\psi(1) = 1$，因为它的函数直到第一个正断裂点都等于$u$。
:::

::: solution exr:lrmg-biquadratic
1. 子域为$\mathbb{Q}_2(\sqrt2)$、$\mathbb{Q}_2(\sqrt3)$和$\mathbb{Q}_2(\sqrt6)$，断裂点为$2, 1, 2$。如同例@ex:lrmg-composite中那样，当$v \leq 1$时$G^v = G$。当$1 < v \leq 2$时，它是阶为$2$的群，不动域为$\mathbb{Q}_2(\sqrt3)$；当$v > 2$时，它是$1$。上断裂点为$1$和$2$。下断裂点为$\psi(1) = 1$和$\psi(2) = 1 + 2 = 3$。
2. 子域$\mathbb{Q}_2(\sqrt2)$、$\mathbb{Q}_2(\sqrt5)$、$\mathbb{Q}_2(\sqrt{10})$的断裂点为$2, -1, 2$。因此上断裂点为$-1$和$2$，且$G_0$的阶为$2$。于是直到$2$都有$\varphi(u) = u$，下断裂点相同。
3. 设断裂为$v_1 \leq v_2 \leq v_3$。对于$v > v_2$，由@thm:lrmg-upper可知，群$G^v$在两个不同二次域上平凡。它们生成$L$，因此$G^v = 1$。那么$G^v$在第三个域上也平凡，且$v_3 \leq v_2$。
:::

::: solution exr:lrmg-tame
设$p$为$k$的特征。当$p = 0$时，所有扩张都是温和的且$G_1 = 1$。现在设$p > 0$。该扩张是温和的，当且仅当$e = \lvert G_0 \rvert$与$p$互素。由@cor:lrmg-structure，$G_1$是$G_0$的 Sylow $p$-子群。所以这意味着$G_1 = 1$。

群$G_1$在$G$中正规。对于$M = L^{G_1}$，由@thm:lrmg-herbrand（取$u = 0$）可知，$M/K$的惯性群是$G_0/G_1$，即$G_0$的像。它的阶与$p$互素，所以$M/K$是温和的。设$M'/K$是$L$中的温和扩张，且$H' = \operatorname{Gal}(L/M')$。则$e(M'/K) = \frac{\lvert G_0 \rvert}{\lvert G_0 \cap H' \rvert}$与$p$互素。所以$G_0 \cap H'$包含$G_0$的一个 Sylow $p$-子群。这就是$G_1$，因为这样的子群只有一个。由$G_1 \subseteq H'$得到$M' \subseteq M$。
:::

::: solution exr:lrmg-artin-schreier
$t^{-m}$我们直接处理。由于$y^p - y$有极点，$v_L(y) < 0$，于是$v_L(y^p - y) = p\,v_L(y)$。所以$p\,v_L(y) = -m\,e(L/K)$。因为$p$不整除$m$，所以它整除$e(L/K) \leq [L : K] \leq p$。因此$L/K$是全分歧的，次数为$p$，且$v_L(y) = -m$。对于$m = 1$，元素$\frac1y$是一个素元。

选取整数$b, c$，满足$-mb + pc = 1$。则$\Pi = y^bt^c$是一个素元，且$p \nmid b$。对于$\sigma(y) = y + a$与$a \neq 0$，我们有
$$ \frac{\sigma(\Pi)}\Pi = \Bigl( 1 + \frac ay \Bigr)^b \equiv 1 + \frac{ab}y \pmod{\Pi^{m + 1}} . $$
这里$ab \neq 0$在$\mathbb{F}_p$中，所以$\frac{\sigma(\Pi)}\Pi - 1$的赋值为$m$。由@prop:lrmg-lower的第6部分，$\sigma \in G_m$且$\sigma \notin G_{m + 1}$。断裂为$m$。因此，在特征$p$中，次数为$p$的扩张的断裂无界。
:::

::: solution exr:lrmg-a5-s4
1. 群$A_5$是单群，且非阿贝尔群，因此不可解。由@cor:lrmg-solvable可知，它不可能出现。
2. $S_4$的正规子群是$1$、$V$、$A_4$和$S_4$，其中$V$的阶为$4$。商群$S_4/G_0$是循环群，因此$G_0$是$A_4$或$S_4$。群$G_1$是$S_4$的一个正规$p$-子群，所以$G_1$是$1$，或者它是$V$且具有$p = 2$。商群$G_0/G_1$是循环群。群$A_4$、$S_4$和$S_4/V \cong S_3$都不是循环群。因此$G_0 = A_4$、$G_1 = V$和$p = 2$。
3. 多项式$x^4 + 2x + 2$是 Eisenstein 多项式。因此它不可约，且$4$整除群$G$的阶。点$(0, 2), (1, 3), (3, 0)$给出$y^3 - 8y - 4$的 Newton 多边形，其中一条边的斜率为$-\frac23$。因此零点$y$的赋值为$\frac23$，次数为$3$，且$3$整除$G$的阶。群$S_4$中阶被$12$整除的子群是$A_4$和$S_4$。判别式为$16 \cdot 101$，其中$101 \equiv 5 \pmod 8$，所以它在$\mathbb{Q}_2$中不是平方。因此$G$不包含在$A_4$中，且$G = S_4$。平方类$5$与第2部分一致：$A_4 = G_0$的不动域是非分歧域$\mathbb{Q}_2(\sqrt5)$。
:::

::: solution exr:lrmg-psi-whole
对于$v = -1$和$v = 0$，我们有$\psi(v) = v$。设$v > 0$为整数，且$u = \psi(v)$。设$m$为满足$m < u \leq m + 1$的整数。由@eq:lrmg-herbrand-sum
$$ \lvert G_0 \rvert v = \lvert G_1 \rvert + \dots + \lvert G_m \rvert + (u - m)\lvert G_{m + 1} \rvert . $$
$G_{m + 1}$的阶整除$G_0, \dots, G_m$的阶。所以$u - m$是整数。对于$\mathbb{Q}_2(\zeta_8)$，我们有$\varphi(2) = \frac32$。$\psi$在$\varphi(t)$处的斜率为$[G_0 : G_t]$，且随$t$增大而增大。所以$\psi$是凸的。
:::

::: solution exr:lrmg-norm-squares
对于$x \in K^\times$，范数为$x^2$。并且$N(\sqrt d) = \sqrt d \cdot (-\sqrt d) = -d$。

域$\mathbb{Q}_2(i)$有$d = 7$和断裂$1$。所以范数群包含$1 + 4\mathbb{Z}_2$，从而包含类$1$和$5$。$1 + i$的范数为$2$。所以类$2$和$10$也属于它。指数为$2$，所以范数群由类$1, 2, 5, 10$组成。

$x + yi$的范数为$x^2 + y^2$。所以奇数$n$在$\mathbb{Q}_2$中是两个平方之和，当且仅当它属于类$1$或$5$，即当且仅当$n \equiv 1 \pmod 4$。
:::

::: solution exr:lrmg-commutator
我们有$v_L(a) \geq i$和$v_L(b) \geq j$。我们写成$b = \beta\Pi^j$，其中$\beta \in \mathcal{O}_L$。由于$\sigma \in G_i$，$\sigma(\beta) \equiv \beta \pmod{\Pi^{i + 1}}$。所以
$$ \sigma(b) = \sigma(\beta)\Pi^j(1 + a)^j \equiv b + jab \pmod{\Pi^{i + j + 1}} . $$
同理，$\tau(a) \equiv a + iab$。因此模$\Pi^{i + j + 2}$
$$ \sigma\tau(\Pi) - \tau\sigma(\Pi) = \Pi(1 + a)(1 + \sigma(b)) - \Pi(1 + b)(1 + \tau(a)) \equiv (j - i)ab\,\Pi . $$
设$\rho = \sigma\tau\sigma^{-1}\tau^{-1}$和$\Pi' = \tau\sigma(\Pi)$。这是一个素元，满足$\rho(\Pi') = \sigma\tau(\Pi)$和$\frac{\Pi'}\Pi \in U_L^{(1)}$。所以$\frac{\rho(\Pi')}{\Pi'} \equiv 1 + (j - i)ab \pmod{\Pi^{i + j + 1}}$。由@prop:lrmg-lower的第6部分，$\rho \in G_{i + j}$。由@thm:lrmg-quotients，我们可以用$\Pi'$计算$\rho$的类。$a\Pi^{-i}$的类是$\theta_i(\sigma)$，$b\Pi^{-j}$的类是$\theta_j(\tau)$。这给出该公式。
:::

::: solution exr:lrmg-breaks-congruent
设$j$为最大的断裂，所以$G_{j + 1} = 1$，并设$i \geq 1$为任意断裂。选取$\sigma \in G_i$满足$\sigma \notin G_{i + 1}$，以及$\tau \in G_j$满足$\tau \neq 1$。$\sigma$和$\tau$的交换子在$G_{i + j} \subseteq G_{j + 1} = 1$中。所以@exr:lrmg-commutator在$\ell$中给出$(j - i)\theta_i(\sigma)\theta_j(\tau) = 0$。两个因子$\theta_i(\sigma)$和$\theta_j(\tau)$都非$0$。因此$p$整除$j - i$。每个断裂$\geq 1$都与最大的断裂同余，所以任意两个断裂都同余。

对于$\mathbb{Q}_p(\zeta_{p^n})$，断裂$\geq 1$是满足$m \geq 1$的数$p^m - 1$，且它们全都$\equiv -1 \pmod p$。
:::

::: solution exr:lrmg-quaternion
1. $G_0, \dots, G_4$的阶为$8, 8, 2, 2, 1$。所以上编号断裂为$\varphi(1) = 1$和$\varphi(3) = \frac{8 + 2 + 2}8 = \frac32$。四元数群不是阿贝尔群，所以该定理不适用。
2. 四元数群的所有子群都正规。三个阶为$4$的子群给出$K$的三个二次扩张，而$\{\pm1\}$给出它们的复合域，其群为$\mathbb{Z}/2 \times \mathbb{Z}/2$。对于$v \leq 1$，$G^v = G$的像是整个商群。对于$v > 1$，它是平凡的，因为$G^v \subseteq \{\pm1\}$。所以这四个域中的每一个，在上编号和下编号中都只有一个断裂$1$。对于$L$，下编号的断裂为$1$和$3$。
3. $G_1/G_2$有$4$个元素，且同构于$\ell$的一个子群。由于$L/K$是全分歧的，$\ell = k$。所以$K = \mathbb{Q}_2$不可能。
:::

::: solution exr:lrmg-norm-tame
设$w \in U_L^{(n)}$满足$n \geq 1$。$w$的所有共轭都在$U_L^{(n)}$中，所以$N(w)$在$U_L^{(n)} \cap K = U_K^{(\lceil n/e \rceil)}$中。对于$m \geq 1$，这表明$U_L^{(em)}$映入$U_K^{(m)}$，$U_L^{(em + 1)}$映入$U_K^{(m + 1)}$。由于$\ell = k$，$U_L^{(em)}/U_L^{(em + 1)}$中的每个类都包含一个元素$1 + a\pi^m$，满足$a \in \mathcal{O}_K$，并包含$K$的一个素元$\pi$。其范数为$(1 + a\pi^m)^e \equiv 1 + ea\pi^m \pmod{\pi^{m + 1}}$。所以在这个层次上，范数为$x \mapsto ex$。这个映射是双射，因为$e$与$p$互素。函数$\psi_{L/K}(m) = em$重新给出这个层次。

在层次$0$上，$w$的所有共轭都在同一个类中，所以在$k^\times$上范数为$x \mapsto x^e$。由@cor:lrmg-structure，$e$整除$q - 1$。所以核与余核各有$e$个元素。

如@thm:lrmg-norm-index的证明中所示，$U_K^{(1)}$的每个元素都是范数。所以$[U_K : N(U_L)] = [k^\times : k^{\times e}] = e$。$L$的一个素元的范数是$K$的一个素元，而@eq:lrmg-units-index给出该结论。
:::

::: solution exr:lrmg-hasse-arf
1. 设$\tau(\Pi) = \Pi(1 + b)$满足$b = \beta\Pi^t$，并设$\Pi' = \sigma(\Pi)$。则
$$ \sigma\tau\sigma^{-1}(\Pi') = \sigma(\tau(\Pi)) = \Pi'(1 + \sigma(\beta)\sigma(\Pi)^t) . $$
这里$\sigma(\beta) \equiv \beta \pmod \Pi$，且$\frac{\sigma(\Pi)}\Pi$的类为$\theta_0(\sigma)$。所以$\theta_t(\sigma\tau\sigma^{-1}) = \theta_0(\sigma)^t\theta_t(\tau)$。该群是阿贝尔群，所以左边是$\theta_t(\tau)$。由于$t$是断裂，存在$\tau$满足$\theta_t(\tau) \neq 0$。因此对所有$\sigma \in G_0$都有$\theta_0(\sigma)^t = 1$。群$\theta_0(G_0)$是阶为$m$的循环群，所以$m$整除$t$。
2. 断裂$-1$和$0$保持不变。如果只有一个断裂$t \geq 1$，则$\varphi(t) = \frac{t\lvert G_1 \rvert}{m\lvert G_1 \rvert} = \frac tm$，由第1部分知它是整数。如果有两个断裂$1 \leq t_1 < t_2$，则$\lvert G_1 \rvert = p^2$和$\lvert G_{t_2} \rvert = p$。所以
$$ \varphi(t_1) = \frac{t_1}m , \qquad \varphi(t_2) = \frac{t_1}m + \frac{t_2 - t_1}{mp} . $$
由第1部分，$m$整除$t_2 - t_1$，且由@exr:lrmg-breaks-congruent，$p$整除它。由于$m$与$p$互素，$mp$整除$t_2 - t_1$。
3. 有三个断裂且阶为$p^3, p^2, p$时，我们必须证明$p^2$整除$t_3 - t_2$。@exr:lrmg-breaks-congruent只给出一个因子$p$。
:::

::: solution exr:lrmg-small-degrees
| $K$ | 次数 | 扩张 | 断裂 |
| --- | --- | --- | --- |
| $\mathbb{Q}_2$ | $2$ | $\sqrt5$ | $-1$ |
| $\mathbb{Q}_2$ | $2$ | $\sqrt3$, $\sqrt7$ | $1$ |
| $\mathbb{Q}_2$ | $2$ | $\sqrt2$, $\sqrt6$, $\sqrt{10}$, $\sqrt{14}$ | $2$ |
| $\mathbb{Q}_2$ | $3$ | 非分歧的扩张 | $-1$ |
| $\mathbb{Q}_3$ | $2$ | $\sqrt{-1}$ | $-1$ |
| $\mathbb{Q}_3$ | $2$ | $\sqrt3$, $\sqrt{-3}$ | $0$ |
| $\mathbb{Q}_3$ | $3$ | 非分歧的扩张 | $-1$ |
| $\mathbb{Q}_3$ | $3$ | 三个分歧扩张（@ex:lunr-cubic-three） | $1$ |

$\mathbb{Q}_2$的分歧循环三次扩张将是温和的，于是由@cor:lrmg-structure，$3$将整除$q - 1 = 1$。所以不存在这样的扩张。

对于$\mathbb{Q}_3$，该程序找出$54$个艾森斯坦多项式，其系数来自$0$到$26$，且判别式为完全平方数。它们都具有断裂$1$。证明如下：设$x^3 + ax^2 + bx + c$为一个具有断裂$t$的循环扩张的艾森斯坦多项式。则$t \geq 1$，且多边形的唯一一边长度为$2$，斜率为$-t$。因此$v_L(c_1) = 2t$。由@eq:lrmg-polygon-points
$$ v_L(c_1) = \min\bigl( 3v_3(b) - 2, \; 3v_3(2a) - 1, \; 3 \bigr) \leq 3 . $$
所以$2t \leq 3$和$t = 1$。我们还看到$v_3(a) = 1$和$v_3(b) \geq 2$。
:::

::: solution exr:lrmg-lean-inertia
惯性群被定义为一个同态的核，而核是正规的。

```lean
theorem inertia_normal (K : Type*) {L : Type*} [Field K] [Field L] [Algebra K L]
    (A : ValuationSubring L) : (A.inertiaSubgroup K).Normal := by
  unfold ValuationSubring.inertiaSubgroup
  exact MonoidHom.normal_ker _
```

第二部分中，我们对元素$h^{-1}x$使用关于$g$的假设，并应用$h$。

```lean
theorem ram_conj {G R : Type*} [Group G] [CommRing R] [MulSemiringAction G R] (I : Ideal R)
    (hI : ∀ g : G, ∀ x ∈ I, g • x ∈ I) (g h : G) (hg : ∀ x : R, g • x - x ∈ I) (x : R) :
    (h * g * h⁻¹) • x - x ∈ I := by
  have h1 := hI h _ (hg (h⁻¹ • x))
  rw [smul_sub, smul_inv_smul] at h1
  rwa [mul_smul, mul_smul]
```
:::
