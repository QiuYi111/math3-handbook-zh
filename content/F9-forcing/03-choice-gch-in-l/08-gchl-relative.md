---
title: 在L中添加ω₁的一个子集
---

如果我们把集合$A$添加到$\mathbf{L}$，连续统假设还成立吗？如果$A$编码了$\aleph_2$个实数，那就不一定。所以让$A$取小一些：它是$\omega_1$的子集。类$\mathbf{L}[A]$是ZFC的模型（@def:cstr-relative和@thm:cstr-l-of-a）。它有哪些幂集？

对基数$\kappa \ge \omega_1$，原有证法仍成立，因为$A \subseteq \kappa$留在原处。困难情形是$\kappa = \omega$。可数子模型不可能包含整个$\omega_1$。所以坍缩会切掉$A$，结果得到的是$L_\beta[A \cap \alpha]$而不是$L_\beta[A]$。出路是把所有对$(\alpha, \beta)$都考虑进去。

## 带参数的凝聚

设$\sigma(z)$为以下关于一个自由变量$z$的公式。它是ZF公理系统中不包含幂集公理的有限条公理的合取，以及“每个集合属于$L_\alpha[z]$中的某个序数$\alpha$”的陈述。该列表的选择方式与$\sigma$在@eq:cstr-sigma中的选择类似，现针对函数$\alpha \mapsto L_\alpha[z]$进行选择。该函数对包含$z$的传递类是绝对的，这是由@thm:cstr-l-of-a的证明得出的。因此，我们得到两个事实，其证明见第2.6节。

1. 如果$M$是传递集，$z \in M$，且$\sigma(z)$在$M$中成立，那么对极限序数$\delta = M \cap \mathbf{Ord}$有$M = L_\delta[z]$。
2. 如果$\mathbf{V} = \mathbf{L}[A]$对序数集$A$成立，那么对每个序数$\alpha$，都存在极限序数$\delta > \alpha$满足$A \in L_\delta[A]$，使得$\sigma(A)$在$L_\delta[A]$中成立。这是@lem:cstr-reflection对阶段$L_\alpha[A]$的反射。

::: theorem thm:gchl-l-of-a (广义连续统假设，包含$\omega_1$的一个子集)
设$A \subseteq \omega_1$且$\mathbf{V} = \mathbf{L}[A]$。那么对每个无穷基数$\kappa$，$2^\kappa = \kappa^+$。
:::

::: proof
选择公理成立（@thm:cstr-l-of-a）。

*情形$\kappa \ge \omega_1$.* 设$B \subseteq \kappa$。取$\delta > \kappa$，其中$A, B \in L_\delta[A]$和$\sigma(A)$在$L_\delta[A]$中。由@rem:lsk-downward-general可知，存在$X \preccurlyeq L_\delta[A]$，使得$\kappa \cup \{A, B\} \subseteq X$且$|X| = \kappa$。令$\pi : X \to M$为坍缩。由于$A$和$B$是$\kappa \subseteq X$的子集，故有$\pi(A) = A$和$\pi(B) = B$。因此$\sigma(A)$在$M$中成立，且由事实1得$M = L_\beta[A]$。再次$|\beta| = |M| = \kappa$，所以$B \in L_{\kappa^+}[A]$。该集合的大小为$\kappa^+$，故$2^\kappa \le \kappa^+$。

*情形 $\kappa = \omega$.* 设 $x \subseteq \omega$。对每个可数序数 $\gamma > 0$，存在一个从 $\omega$ 到 $\gamma$ 的函数。我们为每个 $\gamma$ 选取一个这样的函数。这些函数构成一个集合，因此存在一个大于所有构造序数的序数。由事实 2，存在 $\delta > \omega_1$，使得 $L_\delta[A]$ 包含 $x$、$A$ 以及所有这些函数，并且在 $L_\delta[A]$ 中成立 $\sigma(A)$。设 $X \preccurlyeq L_\delta[A]$ 为可数的，且满足 $x, A \in X$。

如同@ex:gchl-collapse-omega-two、$\omega \subseteq X$，以及每一个可数序数$\gamma \in X$都是$X$的子集：存在一个从$\omega$到$\gamma$的满射，且该满射属于$X$。因此$X \cap \omega_1$是一个可数序数$\alpha$。设$\pi : X \to M$为坍缩。则
$$ \pi(x) = x, \qquad \pi(A) = \{\pi(\gamma) : \gamma \in A \cap X\} = A \cap \alpha . $$
所以句子$\sigma(A \cap \alpha)$在$M$中为真，且由事实1可知，对可数的$\beta$有$M = L_\beta[A \cap \alpha]$。这表明
$$ \mathcal{P}(\omega) \subseteq \bigcup_{\alpha, \beta < \omega_1} L_\beta[A \cap \alpha] . $$ {#eq:gchl-pairs}
有 $\aleph_1 \cdot \aleph_1 = \aleph_1$ 对 $(\alpha, \beta)$（@thm:crd-hessenberg），且右边的每一个集合都是可数的。因此并集至多有 $\aleph_1$ 个元素（@thm:crd-union-bound），且 $2^{\aleph_0} = \aleph_1$。
:::

更大的集合$A$呢？对于$A \subseteq \omega_2$，证明给出$2^\kappa = \kappa^+$对于$\kappa \ge \omega_2$。对于$\kappa = \omega$，这些配对现在包含可数序数的子集，即$A$在坍缩下的像，且它们可能太多。事实上，连续统假设可以在$\mathbf{L}[A]$中失效，针对一个集合$A \subseteq \omega_2$：每个具有$\mathfrak{c} = \aleph_2$的ZFC模型都存在这样的集合$A$，它能列出$\aleph_2$个实数。

## L[a] 的 ω₁

现在设$a$为一个实数。它是$\omega$的一个子集，因而也是$\omega_1$的一个子集。根据在$\mathbf{L}[a]$内应用的定理，模型$\mathbf{L}[a]$满足GCH。我们将它的第一个不可数序数与我们的序数进行比较。

从 $\mathbf{L}[a]$ 到 $\omega$ 的函数也是 $\mathbf{V}$ 中的函数。因此，$\omega_1^{\mathbf{L}[a]} \le \omega_1$ 与 $\mathbf{L}$ 在 @ex:cstr-cardinals 中的情况相同。如果 $a$ 知道得更多，那么 $\mathbf{L}[a]$ 就会有更多的函数，且序数 $\omega_1^{\mathbf{L}[a]}$ 也只能不断增长。

::: example ex:gchl-omega-one-la (一个使序数可数的实数)
设$\gamma$为一个可数无穷序数。选取从$\omega$到$\gamma$的双射$f$，并令
$$ a = \{2^m 3^n : f(m) < f(n)\} . $$
在$\mathbf{L}[a]$中我们找到关于$\omega$的关系$\{(m, n) : 2^m 3^n \in a\}$。这是一个序型为$\gamma$的良序。序型是绝对的，因此$\mathbf{L}[a]$中包含从该序到$\gamma$的同构。所以$\gamma$在$\mathbf{L}[a]$中是可数的，并且$\gamma < \omega_1^{\mathbf{L}[a]}$。

对每个可数序数，都存在一个这样的实数。是否存在一个实数$a$，能同时适用于所有可数序数？那么$\omega_1^{\mathbf{L}[a]} = \omega_1$。在$\mathbf{V} = \mathbf{L}$下，每个实数都有效，例如$a = \emptyset$。如果ZFC加上一个不可达基数是一致的，那么ZFC无法证明存在这样的实数。
:::

以$\omega_1$的一个子集代替实数总是可行的。选择一个从$\omega$到每个可数$\gamma > 0$的函数$f_\gamma$，并让$A \subseteq \omega_1$通过一个在$\mathbf{L}$中的双射，将所有三元组$(\gamma, n, f_\gamma(n))$编码到$\omega_1^3$与$\omega_1$之间。那么$\mathbf{L}[A]$是GCH的一个模型，且$\omega_1^{\mathbf{L}[A]} = \omega_1$。

若没有实数，则会出现某种令人惊讶的情况：$\omega_1$在每一个$\mathbf{L}[a]$中都是一个不可达基数。@exr:gchl-omega-one-inaccessible证明了这一点，且该证明使用了$\mathbf{L}[a]$中的GCH。因此，关于可数序数与实数的一个命题至少具有不可达基数的强度。第10.7节在可测基数之下发现了相同的情形，第11.6节再次考察了$\mathbf{L}$中的实数。

::: check chk:gchl-relative
1. 在$\kappa = \omega$的证明中，为何使用$A$是$\omega_1$的子集，而不是$\omega_2$的子集？
2. 对于一个实数$a$，化简@eq:gchl-pairs。哪个阶段包含所有实数？$\mathbf{L}[a]$
3. $\omega_1^{\mathbf{L}[a]}$是否总是$\mathbf{V}$中的基数？
4. 设$a$和$b$为实数，且满足$b \in \mathbf{L}[a]$。比较$\omega_1^{\mathbf{L}[a]}$和$\omega_1^{\mathbf{L}[b]}$。
:::
