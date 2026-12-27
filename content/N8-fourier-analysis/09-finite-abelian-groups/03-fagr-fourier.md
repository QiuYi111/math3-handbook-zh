---
title: 在群 G 上的傅里叶变换
---

$G$的两个特征之积$\chi\psi$是一个特征，$\overline{\chi}$也是，且$\chi \overline{\chi} = \chi_0$。所以这些特征在乘法下构成阿贝尔群，其中由$\chi_0$代替零。

::: definition def:fagr-dual-group (对偶群)
**有限阿贝尔群的对偶**$G$，也称对偶群，是$G$的全体特征组成的集合$\hat G$，乘法为$(\chi\psi)(x) = \chi(x)\psi(x)$。
:::

::: lean def:fagr-dual-group
:::

由@prop:fagr-cyclic-characters可知，$k \mapsto \chi_k$是从$\mathbb{Z}/N\mathbb{Z}$到其对偶群的同构。双射同态称为同构，$G \cong H$表示存在从$G$到$H$的同构。因此，$\mathbb{Z}/N\mathbb{Z}$的对偶群是$\mathbb{Z}/N\mathbb{Z}$的一个副本。对于一般的群$G$，我们先数出特征的个数。证明中逐个元素地构造它们。

::: theorem thm:fagr-dual-size (特征的个数)
设$H$是$G$的子群。$H$的每个特征恰好是$|G| / |H|$个$G$的特征的限制。特别地，
$$ |\hat G| = |G| , $$ {#eq:fagr-dual-size}
并且，对每个$G$中的$x \ne 0$，都存在$G$的一个特征$\chi$，使得$\chi(x) \ne 1$。
:::

::: proof
若$H \ne G$，选$a \in G$不在$H$中，令$m$为满足$ma \in H$的最小正整数。令$K$为所有满足$h \in H$和$j \in \mathbb{Z}$的$h + ja$组成的集合。这是一个子群。$K$中的每个元素都能写成$h + ja$，且这样的写法恰好对应一对$h \in H$和$0 \le j < m$。要得到这样的表示，减去$ma$的倍数即可。这样的表示唯一：若$h + ja = h' + j'a$且$0 \le j' \le j < m$，则$(j - j')a \in H$，所以由$m$的选取得$j = j'$，并且$h = h'$。因此$|K| = m|H|$。

设 $\psi$ 是 $H$ 的一个特征。若 $\chi$ 是 $K$ 的一个特征且扩展了 $\psi$，则 $z = \chi(a)$ 满足 $z^m = \chi(ma) = \psi(ma)$ 和 $\chi(h + ja) = \psi(h) z^j$，因此 $z$ 决定了 $\chi$。反之，设 $z$ 是具有 $z^m = \psi(ma)$ 的 $m$ 个数之一；它们的模为 $1$。令 $\chi(h + ja) = \psi(h) z^j$ 表示 $h \in H$ 和 $0 \le j < m$。加上 $h + ja$ 和 $h' + j'a$。若 $j + j' < m$，则在和处的值为 $\psi(h + h') z^{j + j'}$，即两个值的乘积。若 $j + j' \ge m$，则和为 $(h + h' + ma) + (j + j' - m)a$，其值 $\psi(h + h') \psi(ma) z^{j + j' - m} = \psi(h) \psi(h') z^{j + j'}$ 仍为乘积。因此 $\chi$ 是 $K$ 的一个特征，且 $\psi$ 恰好有 $m = |K|/|H|$ 个扩展到 $K$。

若$K \ne G$，就用$K$代替$H$重复这一步。子群不断变大，所以经过有限步后会达到$G$。延拓的个数相乘，乘积为$|G|/|H|$。子群$H = \{0\}$只有一个特征，由此得到@eq:fagr-dual-size。

现在设$x \ne 0$且$m \ge 2$，并设$H = \{0, x, \dots, (m - 1)x\}$。函数$\psi(jx) = e^{2\pi i j/m}$是$H$的特征，且$\psi(x) \ne 1$，它能延拓到$G$。
:::

::: lean thm:fagr-dual-size
:::

函数$G \to \mathbb{C}$构成维数为$|G|$的向量空间。由@thm:fagr-orthogonality可知，特征在其中正交归一；由@eq:fagr-dual-size可知，特征的个数等于维数。因此，这些特征构成$G$上全体函数的正交归一基。

## 变换及其反变换

::: definition def:fagr-fourier ($G$上的傅里叶变换)
**有限阿贝尔群上的傅里叶变换** 定义如下。在 $G$ 上，它将函数 $f : G \to \mathbb{C}$ 映射到函数 $\hat f : \hat G \to \mathbb{C}$，其中
$$ \hat f(\chi) = \langle \chi, f \rangle = \frac{1}{|G|} \sum_{x \in G} f(x) \, \overline{\chi(x)} . $$ {#eq:fagr-transform}
:::

::: lean def:fagr-fourier
:::

在$G = \mathbb{Z}/N\mathbb{Z}$上，把$\hat f(\chi_k)$记作$\hat f(k)$。于是$\hat f(k) = \frac1N \sum_j f(j) e^{-2\pi i jk/N}$。用A2的变换@eq:fagr-unitary表示取值向量时，有$\hat f(k) = \frac{1}{\sqrt N} X_k$。用算法中的普通和$A_k$表示时，有$\hat f(k) = \frac1N A_k$。

::: theorem thm:fagr-inversion (傅里叶逆变换)
对$G$上的每个函数$f$以及每个$x \in G$，
$$ f(x) = \sum_{\chi \in \hat G} \hat f(\chi) \, \chi(x) . $$ {#eq:fagr-inversion}
:::

::: proof
特征构成一组基，所以可写成$f = \sum_\psi c_\psi \psi$，其中$c_\psi$是数。与$\chi$取内积：由正交性得$\hat f(\chi) = \langle \chi, f \rangle = \sum_\psi c_\psi \langle \chi, \psi \rangle = c_\chi$。
:::

::: lean thm:fagr-inversion
:::

::: theorem thm:fagr-plancherel (普朗歇尔恒等式)
对定义在 $G$ 上的所有函数 $f, g$
$$ \frac{1}{|G|} \sum_{x \in G} \overline{f(x)} \, g(x) = \sum_{\chi \in \hat G} \overline{\hat f(\chi)} \, \hat g(\chi) , \qquad \frac{1}{|G|} \sum_{x \in G} |f(x)|^2 = \sum_{\chi \in \hat G} |\hat f(\chi)|^2 . $$ {#eq:fagr-plancherel}
:::

::: proof
用@eq:fagr-inversion展开$f$和$g$。左边是$\langle f, g \rangle = \sum_{\chi, \psi} \overline{\hat f(\chi)} \hat g(\psi) \langle \chi, \psi \rangle$，由正交性，只有满足$\psi = \chi$的项保留下来。第二个公式是$g = f$的情形。
:::

::: lean thm:fagr-plancherel
:::

::: example ex:fagr-four (四个点)
设对$\mathbb{Z}/4\mathbb{Z}$上的$j = 0, 1, 2, 3$，有$f(j) = j + 1$。则$\hat f = \big( \frac52, \frac{-1 + i}{2}, -\frac12, \frac{-1 - i}{2} \big)$，是第9.1节中向量$X$的一半。$|f|^2$的均值为$\frac{1 + 4 + 9 + 16}{4} = \frac{15}{2}$，且$\sum_k |\hat f(k)|^2 = \frac{25}{4} + \frac12 + \frac14 + \frac12 = \frac{15}{2}$。在$j = 1$处反演得$\frac52 + \frac{-1 + i}{2} i + \frac12 + \frac{-1 - i}{2}(-i) = 3 - \frac12 - \frac12 = 2$。
:::

一个点质量揭示了变换的两面。设$\delta_a$在$a$处为$1$，其余各处为$0$。则$\hat \delta_a(\chi) = \frac{1}{|G|} \overline{\chi(a)}$在每个$\chi$处都有相同的模，反演给出正交性的第二种形式：
$$ \frac{1}{|G|} \sum_{\chi \in \hat G} \overline{\chi(a)} \, \chi(x) = \begin{cases} 1 & \text{if } x = a , \\ 0 & \text{otherwise.} \end{cases} $$ {#eq:fagr-dual-orthogonality}

## 卷积

::: definition def:fagr-convolution ($G$上的卷积)
$G$上两个函数$f, g$的卷积是
$$ (f * g)(x) = \frac{1}{|G|} \sum_{y \in G} f(x - y) \, g(y) . $$ {#eq:fagr-convolution}
:::

::: lean def:fagr-convolution
:::

与圆上的情形一样（@thm:fser-convolution），它是$f$的平移以$g(y)$为权的平均。

::: proposition prop:fagr-convolution (卷积变成乘积)
设$f, g$是定义在$G$上的函数，设$a \in G$，且设$\chi \in \hat G$。

1. $x \mapsto f(x - a)$在$\chi$处的变换是$\overline{\chi(a)} \hat f(\chi)$。
2. $\widehat{f * g}(\chi) = \hat f(\chi) \, \hat g(\chi)$. 所以 $f * g = g * f$.
3. $\widehat{fg}(\chi) = \sum_{\psi \in \hat G} \hat f(\psi) \, \hat g(\chi \overline{\psi})$.
:::

::: proof
1. 将$x = u + a$代入$\frac{1}{|G|} \sum_x f(x - a) \overline{\chi(x)}$。由于$\overline{\chi(u + a)} = \overline{\chi(u)} \, \overline{\chi(a)}$，和为$\overline{\chi(a)} \hat f(\chi)$。
2. 函数$f * g$是$y$上对$f(\,\cdot - y)$取平均再乘以$g(y)$。变换是线性的，所以第1部分给出$\widehat{f * g}(\chi) = \frac{1}{|G|} \sum_y g(y) \overline{\chi(y)} \hat f(\chi) = \hat f(\chi) \hat g(\chi)$。右边在交换$f$与$g$时不变，而由反演可知，变换决定了函数。
3. 由反演，$fg = \sum_\psi \hat f(\psi) \, \psi g$。$\psi g$在$\chi$处的变换是$\langle \chi, \psi g \rangle = \langle \chi \overline{\psi}, g \rangle = \hat g(\chi \overline{\psi})$。
:::

::: lean prop:fagr-convolution
:::

## 对偶的对偶

一个元素$x \in G$在$\hat G$上定义了一个函数，即求值$e_x(\chi) = \chi(x)$。它具有模$1$，且$e_x(\chi\psi) = \chi(x)\psi(x) = e_x(\chi) e_x(\psi)$。因此$e_x$是$\hat G$的一个特征。

::: theorem thm:fagr-double-dual (双重对偶)
映射$x \mapsto e_x$是从$G$到$\hat G$的对偶群的同构。
:::

::: proof
这是一个同态，因为$e_{x + y}(\chi) = \chi(x + y) = \chi(x)\chi(y) = e_x(\chi) e_y(\chi)$。如果$e_x = e_y$，那么对每一个$\chi$都有$\chi(x - y) = 1$，而@thm:fagr-dual-size的后半部分给出$x = y$。因此这个映射是单射。由@eq:fagr-dual-size，对$G$和$\hat G$都成立，两个群都有$|G|$个元素，所以这个映射是双射。
:::

::: lean thm:fagr-double-dual
:::

如果我们做两次变换，并在$G$上读取结果，就得到
$$ \hat{\hat f}(e_x) = \frac{1}{|\hat G|} \sum_{\chi \in \hat G} \hat f(\chi) \, \overline{\chi(x)} = \frac{1}{|G|} f(-x) , $$ {#eq:fagr-twice}
因为$\overline{\chi(x)} = \chi(-x)$，且在$-x$处有反演关系。对于$\mathbb{Z}/N\mathbb{Z}$上的普通求和，两个变换各自乘上因子$N$，因此$f$的双重变换为$N f(-j)$。

@thm:fagr-double-dual的同构自然伴随着$G$，无需选择。群$G$和$\hat G$也彼此同构，但这一点不太直接。结构定理指出，每个有限阿贝尔群都同构于循环群的乘积$\mathbb{Z}/N_1\mathbb{Z} \times \dots \times \mathbb{Z}/N_r\mathbb{Z}$。我们在此陈述该定理；群论卷A3给出了证明。结合@prop:fagr-cyclic-characters和@prop:fagr-product，可得$\hat G \cong G$。这个同构依赖于$G$被写成乘积的方式。上述证明都没有用到结构定理。

::: check chk:fagr-fourier
1. $G$的子群$H$有$4$个元素，且$|G| = 24$。$G$中有多少个特征在$H$上都取值$1$？
2. 字符$\chi$在$G$上的$\hat \chi$是什么？
3. 哪个函数$g$对所有$f$都满足$f * g = f$？
:::
