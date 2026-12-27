---
title: 纤维积存在
---

## 仿射情形

对于环而言，拉回转化为推出，而交换环的推出是张量积。

::: lemma lem:fpr-affine (仿射方案的纤维积)
设$R \to A$和$R \to B$为环同态。则$\operatorname{Spec}(A \otimes_R B)$是$\operatorname{Spec} A$和$\operatorname{Spec} B$关于$\operatorname{Spec} R$的纤维积。投影属于$a \mapsto a \otimes 1$和$b \mapsto 1 \otimes b$。
:::

::: proof
设$T$为一个方案，$\Gamma = \Gamma(T, \mathcal{O}_T)$。由@thm:aff-adjunction可知，一对态射$T \to \operatorname{Spec} A$和$T \to \operatorname{Spec} B$是一对同态$\alpha : A \to \Gamma$和$\beta : B \to \Gamma$。这两个态射在$\operatorname{Spec} R$上一致，当且仅当$\alpha$和$\beta$在$R$上一致。由@thm:tnsm-algebra的第3部分可知，这样的对对应于同态$\gamma : A \otimes_R B \to \Gamma$，满足$\gamma(a \otimes 1) = \alpha(a)$和$\gamma(1 \otimes b) = \beta(b)$。再次由@thm:aff-adjunction可知，这些就是具有正确合成的态射$T \to \operatorname{Spec}(A \otimes_R B)$。
:::

::: lean lem:fpr-affine
:::

检验方案$T$可以是这里的任意方案。因此，仿射方案$\operatorname{Spec}(A \otimes_R B)$在所有方案的范畴中具有泛性质。下一个引理把纤维积分成若干部分。

::: lemma lem:fpr-open (纤维积的开集) {lean="none: the proof is long and is left to a later pass"}
设$P = X \times_S Y$及其投影$p$和$q$存在。设$U \subseteq X$和$V \subseteq Y$为开子方案。则$P$的开子方案$p^{-1}(U) \cap q^{-1}(V)$，连同$p$和$q$的限制，是$U$和$V$在$S$上的纤维积。特别地，$p^{-1}(U) = U \times_S Y$。
:::

::: proof
设$a : T \to U$和$b : T \to V$是在$S$上一致的态射。作为指向$X$和$Y$的态射，它们恰好给出一个$h : T \to P$，满足$p \circ h = a$和$q \circ h = b$。$h$的像落在$p^{-1}(U) \cap q^{-1}(V)$中。因此，$h$就等同于指向这个开子方案（@sec:lrs-open）的态射。
:::

## 两次粘合

::: theorem thm:fpr-existence (纤维积存在)
设$f : X \to S$和$g : Y \to S$是方案的态射。

1. 纤维积 $X \times_S Y$ 存在。
2. 设$W = \operatorname{Spec} R$是$S$的一个仿射开集。设$U = \operatorname{Spec} A$和$V = \operatorname{Spec} B$分别是$X$和$Y$的仿射开集，且满足$f(U) \subseteq W$和$g(V) \subseteq W$。则$p^{-1}(U) \cap q^{-1}(V)$是$X \times_S Y$的仿射开集$\operatorname{Spec}(A \otimes_R B)$。这类集合覆盖$X \times_S Y$。
:::

::: proof
*第1步. 在$X$的一个覆盖上粘合。* 设$X = \bigcup_i X_i$是一个开覆盖，且所有纤维积$P_i = X_i \times_S Y$都存在，投影为$p_i$和$q_i$。我们证明$X \times_S Y$存在。令$X_{ij} = X_i \cap X_j$和$P_{ij} = p_i^{-1}(X_{ij})$，后者是$P_i$的一个开子方案。

*过渡映射。* 由@lem:fpr-open可知，$P_{ij}$和$P_{ji}$都是$X_{ij}$与$Y$在$S$上的纤维积。因此存在唯一的同构$\varphi_{ij} : P_{ij} \to P_{ji}$，使得
$$ p_j \circ \varphi_{ij} = p_i , \qquad q_j \circ \varphi_{ij} = q_i . $$ {#eq:fpr-transition}

*上循环条件。* 令$X_{ijl} = X_i \cap X_j \cap X_l$。则$P_{ij} \cap P_{il} = p_i^{-1}(X_{ijl})$。由@eq:fpr-transition，同构$\varphi_{ij}$把这个集合映到$p_j^{-1}(X_{ijl}) = P_{ji} \cap P_{jl}$上。在$P_{ij} \cap P_{il}$上有两个指向$p_l^{-1}(X_{ijl})$的态射，即$\varphi_{jl} \circ \varphi_{ij}$和$\varphi_{il}$。由@eq:fpr-transition，两者与$p_l$的复合都是$p_i$，与$q_l$的复合都是$q_i$。目标空间是$X_{ijl}$和$Y$的纤维积，因此这两个态射相等。

*粘合得到的方案。* 由@thm:schm-glue，存在方案$P$及同构$\psi_i$，把$P_i$映到覆盖$P$的开子方案上。此外，$\psi_i(P_{ij}) = \psi_i(P_i) \cap \psi_j(P_j)$，且在$P_{ij}$上$\psi_i = \psi_j \circ \varphi_{ij}$。由@eq:fpr-transition及其第2部分，各个$p_i$粘合成一个态射$p : P \to X$，各个$q_i$粘合成$q : P \to Y$。因为这在每一块上都成立，所以$f \circ p = g \circ q$。此外，
$$ p^{-1}(X_i) = \psi_i(P_i) . $$ {#eq:fpr-preimage}
包含关系$\supseteq$由构造得出。反之，设$z = \psi_j(w)$且$p(z) \in X_i$。则$p_j(w) \in X_{ij}$，所以$w \in P_{ji}$和$z \in \psi_j(P_{ji}) \subseteq \psi_i(P_i)$。

*泛性质。* 设$a : T \to X$和$b : T \to Y$在$S$上一致。开集$T_i = a^{-1}(X_i)$覆盖$T$。对每个$i$，恰好存在一个$h_i : T_i \to P_i$，满足$p_i \circ h_i = a|_{T_i}$和$q_i \circ h_i = b|_{T_i}$。若$h : T \to P$满足复合等式$a$和$b$，则$h(T_i) \subseteq p^{-1}(X_i) = \psi_i(P_i)$。因此，由$h_i$的唯一性得$h|_{T_i} = \psi_i \circ h_i$。所以$h$至多有一个。

还需证明态射$\psi_i \circ h_i$在重叠部分一致。在$T_i \cap T_j = a^{-1}(X_{ij})$上，态射$\varphi_{ij} \circ h_i$和$h_j$都映到$P_{ji}$。它们与$p_j$及$q_j$的复合相同，所以它们相等。因此在该处$\psi_i \circ h_i = \psi_j \circ \varphi_{ij} \circ h_i = \psi_j \circ h_j$。由@prop:lrs-glue-morphisms，$\psi_i \circ h_i$粘合成一个态射$h : T \to P$。等式$p \circ h = a$和$q \circ h = b$在每个$T_i$上成立，所以在$T$上也成立。

*第2步. $S$和$Y$是仿射的。* 取$X$的一个仿射开覆盖。对这些成员，纤维积由@lem:fpr-affine保证存在。因此，由第1步，$X \times_S Y$存在。

*第3步. $S$是仿射的。* 取$Y$的一个仿射开覆盖，其成员为$Y_j$。由第2步，乘积$X \times_S Y_j$都存在。定义对$X$和$Y$是对称的。因此，由第1步，把$X$和$Y$的角色互换，$X \times_S Y$存在。

*第4步. $S$可以是任意方案。* 取一个仿射开覆盖$S = \bigcup_i S_i$，并令$X_i = f^{-1}(S_i)$和$Y_i = g^{-1}(S_i)$。由第3步，乘积$X_i \times_{S_i} Y_i$存在。它是$X_i$和$Y$在$S$上的纤维积。事实上，设$a : T \to X_i$和$b : T \to Y$在$S$上一致。则$g(b(T)) = f(a(T)) \subseteq S_i$，所以$b(T) \subseteq Y_i$。因此，这些就是指向$X_i$和$Y_i$、在$S_i$上一致的态射对。集合$X_i$覆盖$X$，而第1步给出$X \times_S Y$。

*第2部分。* 由@lem:fpr-open，开子方案$p^{-1}(U) \cap q^{-1}(V)$是$U \times_S V$。它也是$U \times_W V$，因为两个指向$W$的态射若作为指向$S$的态射相同，则它们相同。由@lem:fpr-affine，它是$\operatorname{Spec}(A \otimes_R B)$。设$z \in X \times_S Y$。选取$W$包含$f(p(z)) = g(q(z))$，再在$f^{-1}(W)$中选取$U$包含$p(z)$，在$g^{-1}(W)$中选取$V$包含$q(z)$。于是$z \in p^{-1}(U) \cap q^{-1}(V)$。
:::

::: lean thm:fpr-existence
:::

该构造在第二步之后从未考察张量积（@fig:fpr-gluing）。所有部分在重叠区域上保持一致，因为每一部分都是某个泛问题的解，而这样的解是唯一的。无需选择过渡映射。

::: figure fig:fpr-gluing {fig=g13-fpr-gluing width=0.95}
一个仿射基的两种粘合方式。左图：仿射方案的乘积，对应每一对$(X_i, Y_j)$。中图：对于固定的$Y_j$，各个部分被粘合到$X \times_S Y_j$上。右图：这些条带被粘合到$X \times_S Y$上。
:::

## 初步的例子

::: example ex:fpr-affine-spaces (仿射空间与射影空间的乘积)
1. 对于环$A$，以单项式为基，有$A[x_1, \dots, x_m] \otimes_A A[y_1, \dots, y_n] = A[x_1, \dots, x_m, y_1, \dots, y_n]$。所以$\mathbb{A}^m_A \times_A \mathbb{A}^n_A = \mathbb{A}^{m + n}_A$。
2. 同样地，$\mathbb{A}^n_{\mathbb{Z}} \times \operatorname{Spec} A = \mathbb{A}^n_A$。这个公式对每个方案$S$都有意义，因此我们定义
$$ \mathbb{A}^n_S = \mathbb{A}^n_{\mathbb{Z}} \times_{\mathbb{Z}} S , \qquad \mathbb{P}^n_S = \mathbb{P}^n_{\mathbb{Z}} \times_{\mathbb{Z}} S . $$ {#eq:fpr-spaces}
当$S = \operatorname{Spec} A$时，第二个方案是@def:schm-projective-space。$\mathbb{P}^n_{\mathbb{Z}}$的各部分给出$\mathbb{P}^n_A$的各部分，过渡映射相同。态射$T \to \mathbb{A}^n_S$就是$S$-态射，即$T$上由$n$个函数组成的函数组。
3. 该方案$\mathbb{P}^1_k \times_k \mathbb{P}^1_k$在域$k$上被四个仿射平面$U_i \times_k U_j$覆盖，坐标为$t$或$1/t$，以及$u$或$1/u$。
:::

::: example ex:fpr-open-intersection (原像与交集)
设$f : X \to S$是态射，$V \subseteq S$是开子方案。把@lem:fpr-open应用于$X \times_S S = X$，可知乘积$X \times_S V$就是开子方案$f^{-1}(V)$。若$X = U$是$S$的另一个开子方案，则$U \times_S V = U \cap V$。因此，开集的原像和两个开集的交集都是纤维积。在@exr:fpr-basic-intersection中，你可以在环的层面看到这一点。
:::

::: check chk:fpr-existence
1. 证明中哪里用到了$T$可以是任意方案，而不仅是仿射方案？
2. 设$S = S_1 \cup S_2$是两个开子方案的不交并，其中$X \to S$的像落在$S_1$中，$Y \to S$的像落在$S_2$中。$X \times_S Y$是什么？
3. 设$X$和$Y$在仿射基上分别由$m$和$n$个仿射开集粘合而成。证明对$X \times_S Y$用了多少个仿射开集？
4. 求$\mathbb{A}^1_k \times_k \mathbb{P}^1_k$的全局函数。
:::
