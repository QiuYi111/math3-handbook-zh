---
title: 谱定理
---

证明将一个投影值测度从一个空间转移到另一个空间。设$X$和$Y$为$\mathbb{R}$、$\mathbb{C}$或$\mathbb{R}^n$，$E$是定义在$X$上的投影值测度，$\varphi \colon X \to Y$是一个博雷尔映射。$E$在$\varphi$下的像为$(\varphi_* E)(\Omega) = E(\varphi^{-1}(\Omega))$，对博雷尔$\Omega \subseteq Y$成立。

::: lemma lem:spub-image (变量替换)
$\varphi_* E$ 是定义在 $Y$ 上的投影值测度，其谱测度是 $E$ 的谱测度的像 $\varphi_* \mu_x$，且对 $Y$ 上的每一个博雷尔集 $f$，$\int f \, d(\varphi_* E) = \int (f \circ \varphi) \, dE$ 成立，两边的定义域相同。若 $\psi \colon Y \to Z$ 是博雷尔集，则 $\psi_* (\varphi_* E) = (\psi \circ \varphi)_* E$ 成立。
:::

::: proof
原像保持补集和不相交并，因此$\varphi_* E$满足@def:spbd-pvm和$\langle x, E(\varphi^{-1}(\Omega)) x \rangle = \mu_x(\varphi^{-1}(\Omega))$。对于$f = \chi_\Omega$，公式是定义；对于简单情形$f$，由线性性可得；对于有界情形$f$，由一致极限和@eq:spbd-pvm-norm得到。对于一般情形$f$，$\int |f|^2 \, d(\varphi_* \mu_x) = \int |f \circ \varphi|^2 \, d\mu_x$，所以@prop:spub-integral的定义域一致，且截断$f \chi_{\{ |f| \le n \}}$组合后等于$f \circ \varphi$的截断。最后这一结论成立是因为$(\psi \circ \varphi)^{-1}(\Omega) = \varphi^{-1}(\psi^{-1}(\Omega))$。
:::

现在设$A$为自伴算子。由@prop:sadj-cayley可知，其凯莱变换$V = (A - i)(A + i)^{-1}$是酉算子，$1 - V$是单射，其值域为$D(A)$，且
$$ A (1 - V) y = i (1 + V) y \qquad \text{for every } y \in \mathcal{H} . $$ {#eq:spub-cayley-inverse}
映射 $\varphi(t) = (t - i)/(t + i)$ 将 $\mathbb{R}$ 一一对应地映射到不含 $1$ 的单位圆 $\mathbb{T}$，其逆映射为 $\psi(w) = i (1 + w)/(1 - w)$。一旦该定理被证明，@prop:spub-spectrum-support 表明 $\varphi$ 将 $\sigma(A)$ 映射到 $\sigma(V) \setminus \{ 1 \}$（@fig:spub-cayley）。令 $\tilde \psi \colon \mathbb{C} \to \mathbb{R}$ 在 $\psi$ 上等于 $\mathbb{T} \setminus \{ 1 \}$，其余地方等于 $0$。它是博雷尔测度，且 $\tilde \psi \circ \varphi$ 是 $\mathbb{R}$ 的恒等映射。

::: figure fig:spub-cayley {fig=n12-spub-cayley width=0.95}
凯莱映射 $\varphi(t) = (t - i)/(t + i)$。（a）实轴，其中 $-\frac{d^2}{dx^2}$ 的谱 $[0, \infty)$ 用粗体表示，并标出点 $-1$、$0$、$1$、$3$。（b）单位圆。$\varphi$ 将 $[0, \infty)$ 映射到从 $-1$ 到 $1$ 的下半圆，并将 $-1$、$0$、$1$ 映射到 $i$、$-1$、$-i$。点 $1$，即 $\pm \infty$ 的像，用空心点表示：它永远不是凯莱变换的特征值。
:::

::: theorem thm:spub-spectral (自伴算子的谱定理)
设$A$是$\mathcal{H}$中的自伴算子。存在唯一一个在$\mathbb{R}$上的投影值测度$E$，使得
$$ A = \int \lambda \, dE(\lambda) , $$ {#eq:spub-spectral}
就@prop:spub-integral而言。特别地，$D(A) = \{ x : \int \lambda^2 \, d\mu_x(\lambda) < \infty \}$和$\lVert A x \rVert^2 = \int \lambda^2 \, d\mu_x$适用于$x \in D(A)$。
:::

::: proof
*圆。* 由@thm:spbd-normal，$V = \int w \, dF(w)$对$\mathbb{C}$上的投影值测度$F$成立，且其支撑为$\sigma(V) \subseteq \mathbb{T}$，因为$V$是酉算子。设$y = F(\{1\}) x$。则$V y = \int w \chi_{\{1\}}(w) \, dF(w) \, x = F(\{1\}) x = y$，所以$(1 - V) y = 0$且$y = 0$。因此$F(\{1\}) = 0$，且$F$的支撑包含于$\mathbb{T} \setminus \{ 1 \}$。

*直线。* 设 $E = \tilde \psi_* F$。由 @lem:spub-image 可知它是 $\mathbb{R}$ 上的投影值测度，再设 $T = \int \lambda \, dE(\lambda) = \int \tilde \psi \, dF$。由于 $\tilde \psi$ 是实数，由 @prop:spub-integral 知 $T$ 是自伴的。我们证明 $A \subset T$。设 $x \in D(A)$，则对某个 $y$ 有 $x = (1 - V) y = \int (1 - w) \, dF(w) \, y$。对 $w \in \mathbb{T} \setminus \{1\}$，有 $\tilde \psi(w) (1 - w) = i (1 + w)$。因此由 @prop:spub-integral 的第3部分，取有界函数 $1 - w$，得 $T x = \int \tilde \psi(w) (1 - w) \, dF(w) \, y = \int i (1 + w) \, dF(w) \, y = i (1 + V) y = A x$（利用 $F(\{1\}) = 0$ 和 @eq:spub-cayley-inverse）。故 $A \subset T$。取伴随得 $T = T^* \subset A^* = A$，所以 $A = T$。

*唯一性。* 设 $E'$ 是 $\mathbb{R}$ 上的投影值测度，且 $A = \int \lambda \, dE'$。由 @prop:spub-integral 的第3部分，$(A + i) \int (\lambda + i)^{-1} \, dE' = \int 1 \, dE' = I$。由于 $A + i$ 是单射，$(A + i)^{-1} = \int (\lambda + i)^{-1} \, dE'$，再由第3部分得 $V = (A - i)(A + i)^{-1} = \int \varphi \, dE' = \int w \, d(\varphi_* E')(w)$。所以 $\varphi_* E'$ 是 $\mathbb{C}$ 上的投影值测度，支撑包含于 $\mathbb{T}$，且积分为 $V$；由 @thm:spbd-normal 中的唯一性得 $\varphi_* E' = F$。再由 @lem:spub-image 得 $E' = (\tilde \psi \circ \varphi)_* E' = \tilde \psi_* F = E$。
:::

@thm:spub-spectral是**无界自伴算子的谱定理**。我们称$E = E_A$为$A$的投影值测度，或称其恒等分解；称$\mu_x$为$A$的谱测度。当$A$有界时，由唯一性可知$E$就是@thm:spbd-spectral的测度。

证明给出了两个事实。首先，$1$永远不是$V$的特征值，但它属于$\sigma(V) = \operatorname{supp} F$当且仅当$A$无界（@exr:spub-bounded-support）。其次，设$B$是与$(A + i)^{-1}$和$(A - i)^{-1}$可交换的有界算子，则$B$与$V$和$V^* = V^{-1}$可交换，因此由@thm:spbd-borel-calculus第4部分的论证可知，$B$与每一个$\int g \, dF$、$g$有界且为博雷尔函数的算子可交换，因而与每一个$E(\Omega)$可交换。

::: example ex:spub-diagonal (对角算子)
设 $(\lambda_n)$ 为实数，设 $A$ 为在 $\ell^2$ 上乘以 $\lambda_n$ 的运算，且满足 $D(A) = \{ x : \sum \lambda_n^2 |x_n|^2 < \infty \}$。则 $E(\Omega) x = \sum_{\lambda_n \in \Omega} x_n \delta_n$，因为这是一个投影值测度，其对 $\lambda$ 的积分具有 $A$ 的定义域和取值。$x$ 的谱测度是 $\sum_n |x_n|^2 \delta_{\lambda_n}$，而 $x \in D(A)$ 表示其二阶矩有限。
:::

::: pitfall
@thm:spub-spectral 需要自伴性，而不仅仅是对称性。一个闭的对称算子如果不是自伴的，例如 @ex:sadj-momentum-theta 中 $A_c$ 的闭包，其凯莱变换是等距的，但不是酉的。它不是任何投影值测度的 $\int \lambda \, dE$，因为这类积分都是自伴的（@prop:spub-integral）。
:::

::: check chk:spub-theorem
1. 计算 $0 < \theta < 2\pi$ 下的 $\varphi(\sqrt 3)$ 和 $\psi(e^{i\theta})$，并验证 $\psi$ 在 $\mathbb{T} \setminus \{ 1 \}$ 上取实值。
2. 设$A$为自伴算子，且$A^2 = I$在$D(A) = \mathcal{H}$上成立。当$\ker(A - 1)$与$\ker(A + 1)$都非零时，求$F$和$E$。
:::
