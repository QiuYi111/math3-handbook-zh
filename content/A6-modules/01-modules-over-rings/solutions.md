---
title: 答案与解法
---

## 自测

::: answer chk:lmod-concrete
1. 否：$3 \cdot 1 = 3 \neq 0$在$\mathbb{Z}/6$中，所以$3$不能把$\mathbb{Z}/6$变成0。是：$3$把$\mathbb{Z}/3 \oplus \mathbb{Z}/3$变成0，所以它是$\mathbb{Z}/3$-模，即$\mathbb{F}_3$上的平面。
2. 唯一的特征值是 $2$，其特征向量张成 $\langle e_1 \rangle$。因此子模是 $0$、$\langle e_1 \rangle$ 和 $\mathbb{Q}^2$。
3. 不对。乘积是$\begin{pmatrix} 1 & 2 \\ 0 & 2 \end{pmatrix}$和$\begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$，因此矩阵不交换。
:::

::: answer chk:lmod-left
1. $1 - g + g^2 + g - g^2 + g^3 = 1 + g^3 = 2$，因为 $g^3 = 1$。
2. $\mathbb{F}_2^2$的直线是$\langle e_1 \rangle$、$\langle e_2 \rangle$和$\langle e_1 + e_2 \rangle$。矩阵$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$将$e_2$映射到$e_1 + e_2$，矩阵$\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$将$e_1 + e_2$映射到$e_1$。因此只有$\langle e_1 \rangle$是子模，子模为$0$、$\langle e_1 \rangle$和$\mathbb{F}_2^2$。
3. 一个同态$D$会满足$D(x \cdot 1) = x D(1)$。但$D(x) = 1$和$xD(1) = 0$。
:::

::: answer chk:lmod-right
1. $\begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix}\begin{pmatrix} p & q \\ r & s \end{pmatrix} = \begin{pmatrix} ap + br & aq + bs \\ 0 & 0 \end{pmatrix}$，因此该集合在右乘法下封闭。但 $\begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ a & b \end{pmatrix}$，所以它不是左理想。
2. $i * j = ji = -k$.
3. 一个关于$M_2(k)$的左模，由$AX$可知，一个关于$M_3(k)$的右模，由$XB$可知。$BX$与$B \in M_3(k)$的乘积未定义。
:::

::: answer chk:lmod-carry-over
1. $\operatorname{Ann}(e_1)$是$\begin{pmatrix} 0 & b \\ 0 & d \end{pmatrix}$的集合，$\operatorname{Ann}(e_2)$是$\begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix}$的集合。
2. 不对。设作用$\varphi = \mathrm{id}$分别作用在$M = k^2$和$r = E_{11}$上，映射$m \mapsto E_{11}m$不是同态，因为$E_{11}(E_{12}e_2) = e_1$，而$E_{12}(E_{11}e_2) = 0$。
3. 这个映射是同态当且仅当$r$与$\mathbb{H}$中的所有元素都可交换，即$r \in \mathbb{R}$，也就是$\mathbb{H}$的中心。
:::

::: answer chk:lmod-endomorphisms
1. $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/12) \cong \mathbb{Z}/12$，由@thm:lmod-end-of-r得出。它的幂等元是$0$、$1$、$4$和$9$。
2. $M_2(k)^{\mathrm{op}}$同构于$M_2(k)$，通过转置实现。
3. 交换子由形如$\operatorname{diag}(B, c)$的分块矩阵组成，其中$B \in M_2(k)$，$c \in k$。这样的矩阵是幂等的，当且仅当$B^2 = B$且$c \in \{0, 1\}$。所以$B$是$0$、$I$，或者是一个秩为$1$的投影，它沿另一条直线投影到一条直线上。而$c$是$0$或$1$。
:::

::: answer chk:lmod-quivers
1. 矩阵的秩为$1$，因此表示形式为$P_1 \oplus S_1 \oplus S_2$。
2. 路径是 $e_1$、$e_2$、$e_3$、$a : 1 \to 2$、$b : 2 \to 3$ 和 $ba$。所以 $\dim kQ = 6$。
3. $kA_2e_1$具有基$e_1$和$a$。则$V_1 = e_1(kA_2e_1) = ke_1$和$V_2 = ka$，箭头将$e_1$映射到$a$。因此它是$P_1$。
:::

::: answer chk:lmod-free
1. 一个同构$\mathbb{Z}^2 \cong \mathbb{Z}^3$会得到具有$AB = I_2$和$BA = I_3$的矩阵。对$2$取模后，在$\mathbb{F}_2$上得到相同结果，因此$\mathbb{F}_2^2 \cong \mathbb{F}_2^3$，这不成立。
2. $v_5 = v_{2 \cdot 2 + 1}$是奇数。所以 $s_1t_1(v_5) = s_1(0) = 0$和$s_2t_2(v_5) = s_2(v_2) = v_5$。
3. $A = \begin{pmatrix} 1 & 0 & 0 \\ 0 & s_1 & s_2 \end{pmatrix}$和$B = \begin{pmatrix} 1 & 0 \\ 0 & t_1 \\ 0 & t_2 \end{pmatrix}$。然后$AB = I_2$和$BA = I_3$由@eq:lmod-cuntz得出。
:::

## 练习题

::: solution exr:lmod-z6-z4
1. $n = \operatorname{lcm}(6, 4) = 12$。因此，$M$是$\mathbb{Z}/12$-模。
2. $2M = \{0, 2, 4\} \oplus \{0, 2\}$，有$6$个元素。
3. $2a = 0$在$\mathbb{Z}/6$中得到$a \in \{0, 3\}$，且$2b = 0$在$\mathbb{Z}/4$中得到$b \in \{0, 2\}$。因此这样的元素共有$4$个。
:::

::: solution exr:lmod-nilpotent
1. $A^2 = \begin{pmatrix} 1 - 1 & -1 + 1 \\ 1 - 1 & -1 + 1 \end{pmatrix} = 0$.
2. $A(x, y) = (x - y, x - y)$，所以 $\ker A = \operatorname{im} A = \langle (1, 1) \rangle$。一个子模是某个特征向量张成的，且唯一的特征值是 $0$。因此，这些子模是 $0$、$\langle (1, 1) \rangle$ 和 $\mathbb{Q}^2$。
3. 取$b_2 = e_1$和$b_1 = Ab_2 = (1, 1)$，并设$Q$的列向量为$b_1$、$b_2$。则$Q^{-1}AQ = N$。所以$P = Q^{-1} = \begin{pmatrix} 0 & 1 \\ 1 & -1 \end{pmatrix}$，且$m \mapsto Pm$是同构$V_A \to V_N$，因为$PA = NP$。
:::

::: solution exr:lmod-left-ideals
1. $BA$的行是$A$的行的线性组合，因此位于$W$中。每行都可以是$W$中的任意向量，所以$\dim L_W = 2\dim W$。
2. 设$L$为一个左理想，$W$是其所有矩阵各行的张成空间，因此$L \subseteq L_W$。若$A \in L$的第$i$行是$w$，则$E_{1i}A$的第一行是$w$，第二行是$0$，而$E_{2i}A$的第二行是$w$，第一行是$0$。这些行属于$L$，它们的和构成全部的$L_W$。所以$L = L_W$，且$\dim L = 2$推出$\dim W = 1$。
3. $\mathbb{F}_2^2$中的每条直线各有一个，所以是$3$个。
:::

::: solution exr:lmod-matrices-bimodule
这些公理就是矩阵代数的规则，$(AX)B = A(XB)$是结合律。最后一列为$0$的集合是左子模，因为$AX$的最后一列是$A$乘$X$的最后一列。当$n \geq 2$时，它不是子双模：如果$B$交换第一列和最后一列，那么$XB$的最后一列是$X$的第一列。
:::

::: solution exr:lmod-transpose-op
1. 转置是可加的、双射的，并保持$I$。$(BA)^{\mathsf{T}}$的$(i, j)$项是$\sum_k b_{jk}a_{ki}$，而$A^{\mathsf{T}}$与$B^{\mathsf{T}}$在$M_n(R^{\mathrm{op}})$中的乘积的$(i, j)$项是$\sum_k a_{ki} * b_{jk} = \sum_k b_{jk}a_{ki}$。因此$(A * B)^{\mathsf{T}} = A^{\mathsf{T}}B^{\mathsf{T}}$在$M_n(R^{\mathrm{op}})$中成立。
2. $k^{\mathrm{op}} = k$因为$k$是可交换的。
3. 令$A \cdot u = uA^{\mathsf{T}}$。则$(AB) \cdot u = uB^{\mathsf{T}}A^{\mathsf{T}} = A \cdot (B \cdot u)$。映射$u \mapsto u^{\mathsf{T}}$把$uA^{\mathsf{T}}$映到$Au^{\mathsf{T}}$，因此它是到列空间上的一个同构。
:::

::: solution exr:lmod-end-zn
1. $\mathbb{Z}$-同态是$\mathbb{Z}/n$的$\mathbb{Z}/n$-同态，因此@thm:lmod-end-of-r给出$(\mathbb{Z}/n)^{\mathrm{op}} = \mathbb{Z}/n$。直接地，$\varphi$是$m \mapsto ma$与$a = \varphi(1)$的组合。
2. $e^2 = e$意味着$n \mid e(e - 1)$。因为$\gcd(e, e - 1) = 1$，取$a = \gcd(n, e)$和$b = \gcd(n, e - 1)$；则$n = ab$，且$\gcd(a, b) = 1$。反过来，若$n = ab$且$\gcd(a, b) = 1$，由中国剩余定理，恰有一个$e$满足$e \equiv 0 \bmod a$和$e \equiv 1 \bmod b$。$n$的每个素数幂或映到$a$，或映到$b$，所以共有$2^r$个幂等元。
3. $60 = 4 \cdot 3 \cdot 5$给出$8$个幂等元：$0, 1, 16, 21, 25, 36, 40, 45$。直和项$e\mathbb{Z}/60$同构于$\mathbb{Z}/b$，其中$b$是所有满足$e \equiv 1$的素数幂的乘积。于是$16$给出$\mathbb{Z}/15 \oplus \mathbb{Z}/4$，$21$给出$\mathbb{Z}/20 \oplus \mathbb{Z}/3$，$25$给出$\mathbb{Z}/12 \oplus \mathbb{Z}/5$；$36$、$40$和$45$给出同样的三个结果，只是直和项的次序相反；$0$和$1$则给出$0 \oplus \mathbb{Z}/60$和$\mathbb{Z}/60 \oplus 0$。
:::

::: solution exr:lmod-c2-modules
1. $v_+ = \frac12(v + Tv)$有$Tv_+ = v_+$，且$v_- = \frac12(v - Tv)$有$Tv_- = -v_-$，因为$T^2 = I$。所以$V$是$1$和$-1$的特征子空间之直和。
2. 由两个特征子空间维数可知，$T$与$I$相似，也与$-I$或$\operatorname{diag}(1, -1)$相似。它们构成三个互不同构的模。
3. $T^2 = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} = I$定义在$\mathbb{F}_2$上。由于$Te_2 = e_1 + e_2$且$T(e_1 + e_2) = e_2$，其唯一的不变直线是$\langle e_1 \rangle$。所以$V$不是两条直线的和。第1部分不成立，因为$\frac12$在$\mathbb{F}_2$中不存在。
:::

::: solution exr:lmod-quaternion-op
共轭可加且是双射，保持$1$，并满足$\overline{pq} = \bar q\,\bar p = \bar p * \bar q$。所以它是同构$\mathbb{H} \to \mathbb{H}^{\mathrm{op}}$。对于右模，有$(pq) \cdot m = m\bar q\,\bar p = p \cdot (q \cdot m)$。在右模$\mathbb{H}$上，有$i \cdot m = m\bar i = -mi$；例如$i \cdot j = -ji = k$。
:::

::: solution exr:lmod-ibn-op
由@prop:lmod-iso-matrices可知，$R^m \cong R^n$给出$R$上的矩阵，满足$AB = I_m$和$BA = I_n$。@exr:lmod-transpose-op的计算适用于矩形矩阵，所以在$R^{\mathrm{op}}$上，转置满足$B^{\mathsf{T}}A^{\mathsf{T}} = I_m$和$A^{\mathsf{T}}B^{\mathsf{T}} = I_n$。因此$(R^{\mathrm{op}})^n \cong (R^{\mathrm{op}})^m$。从$R^{\mathrm{op}}$回到$(R^{\mathrm{op}})^{\mathrm{op}} = R$进行同样的步骤，得到逆命题。右$R$-模就是左$R^{\mathrm{op}}$-模，所以右模的不变基数是同样的条件。
:::

::: solution exr:lmod-rotation-c3
1. 除$0$和$\mathbb{R}^2$以外的子模，是被$T$映为自身的直线，由实特征向量张成。$T$的特征多项式是$x^2 + x + 1$，它没有实根。
2. 特征值是 $\omega = e^{2\pi i/3}$ 和 $\bar\omega$，对应的特征向量是 $(1, -i)$ 和 $(1, i)$。子模是 $0$、$\mathbb{C}(1, -i)$、$\mathbb{C}(1, i)$ 和 $\mathbb{C}^2$。
3. 内射就是与$T$可交换的矩阵。由于$T$不是标量，它们是$aI + bT$。这构成一个域$\mathbb{R}[T] \cong \mathbb{R}[x]/(x^2 + x + 1) \cong \mathbb{C}$。
:::

::: solution exr:lmod-compute-pairs
包中的函数`CommutingPairClasses(2)`返回$88$对、$28$类。也可以手算：两个标量矩阵与所有$16$矩阵可交换。其余每个$14$矩阵的交换子空间的维数为$2$，有$4$个元素。所以共有$2 \cdot 16 + 14 \cdot 4 = 88$对。类的数目也可以手算。固定$A_1$，在$0$、$I$、$N$、$I + N$、$\operatorname{diag}(1, 0)$以及$x^2 + x + 1$的伴随矩阵$C$中，按共轭分类。对于$A_1 = 0$和$A_1 = I$，$A_2$是任意矩阵（按共轭分类），各得到$6$类。对于其余四个，交换子有$4$个元素。交换子中的可逆元素在共轭下保持它不变，所以各得到$4$类。总数为$6 + 6 + 4 \cdot 4 = 28$。
:::

::: solution exr:lmod-lean-units
乘积为$E_{12}E_{21} = E_{11}$和$E_{21}E_{12} = E_{22}$，它们在第$(1, 1)$个元素处不同。两个矩阵的元素都在$\mathbb{Z}$中，且只有四个元素，所以 Lean 可以计算它们，再由`decide`完成目标：

```lean
example : Matrix.single (0 : Fin 2) (1 : Fin 2) (1 : ℤ) * Matrix.single 1 0 1 ≠
    Matrix.single 1 0 1 * Matrix.single 0 1 1 := by
  decide
```

一个证明过程显示该条目：假设两个乘积相等，对两边取$(0, 0)$，并化简。左边得到$1$，右边得到$0$。

```lean
example : Matrix.single (0 : Fin 2) (1 : Fin 2) (1 : ℤ) * Matrix.single 1 0 1 ≠
    Matrix.single 1 0 1 * Matrix.single 0 1 1 := by
  intro h
  have := congrFun (congrFun h 0) 0
  simp [Matrix.mul_apply, Matrix.single] at this
```

两个证明均已对照Mathlib核实。
:::

::: solution exr:lmod-end-right
设$\varphi$是$R_R$的自同态，令$a = \varphi(1)$。则$\varphi(r) = \varphi(1 \cdot r) = \varphi(1)r = ar$，所以$\varphi = \lambda_a$，并且每个$\lambda_a$都是同态，因为$\lambda_a(rs) = ars = \lambda_a(r)s$。现在有$\lambda_a\lambda_b(r) = abr = \lambda_{ab}(r)$，所以顺序保持不变。自同态从左作用，标量从右作用，所以互不干扰；对于左模，两者都从左作用，于是出现逆序。若$R$交换，则$R^{\mathrm{op}} = R$，两者都表示$\operatorname{End}_R(R) \cong R$。
:::

::: solution exr:lmod-t2-summands
1. 对于$e = \begin{pmatrix} a & b \\ 0 & d \end{pmatrix}$，$e^2 = e$给出$a^2 = a$、$d^2 = d$和$b(a + d) = b$。因此对任意$b$，幂等元是$0$、$I$、$\begin{pmatrix} 1 & b \\ 0 & 0 \end{pmatrix}$和$\begin{pmatrix} 0 & b \\ 0 & 1 \end{pmatrix}$。
2. $Re_{11}$是形如$\begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix}$的矩阵的集合，是列子模$\langle e_1 \rangle$的一个副本。$Re_{22}$是形如$\begin{pmatrix} 0 & b \\ 0 & d \end{pmatrix}$的矩阵的集合，是$k^2$中所有列向量的副本。因为$e_{11} + e_{22} = 1$，所以${}_RR = Re_{11} \oplus Re_{22}$。
3. 由@thm:lmod-end-of-r可知，$\operatorname{End}_R(R)$中的幂等元是映射$r \mapsto re$，其中$e$是$R$中的幂等元。对于$e = \begin{pmatrix} 1 & b \\ 0 & 0 \end{pmatrix}$，$N = Re$是形如$\begin{pmatrix} x & xb \\ 0 & 0 \end{pmatrix}$和$K = R(1 - e) = Re_{22}$的矩阵的集合。所以分解为${}_RR = Re \oplus Re_{22}$，每个$b \in k$对应一个分解。右乘$e_{11}$是同构$Re \to Re_{11}$，所以各个直和项总分别同构于$Re_{11}$和$Re_{22}$，尽管子模$Re$随$b$而变。
:::

::: solution exr:lmod-double-commutant
1. 若$Je_1 = 0$、$Je_2 = e_1$且$Je_3 = e_2$，则向量$e_3$是循环向量。若$XJ = JX$，写成$Xe_3 = ae_3 + be_2 + ce_1 = p(J)e_3$，其中$p = a + bx + cx^2$。则$X$与$p(J)$在$e_3$、$Je_3$和$J^2e_3$上一致，而这三个向量是一组基，所以$X = p(J)$成立。矩阵$I$、$J$、$J^2$线性无关，所以维数为$3$。
2. 一个矩阵与每个$a + bJ + cJ^2$可交换，当且仅当它与$J$可交换。因此$\{J\}'' = \{J\}'$。
3. 用包中的测试$J_3(0)$，得到维数为$3$。
:::

::: solution exr:lmod-weyl-charp
1. 乘以$x$把$(x^p)$映到自身。求导也是如此，因为$(x^pg)' = px^{p-1}g + x^pg' = x^pg'$。所以两者都作用在$k[x]/(x^p)$上，并且@eq:lmod-weyl在这上面成立，因为它在$k[x]$上成立。商空间的维数为$p$。
2. 取迹可得$0 = \operatorname{tr}(PQ - QP) = \operatorname{tr}(I) = n \cdot 1$在$k$中成立，因此$p \mid n$。
3. 用归纳法可得$\partial X^n - X^n\partial = nX^{n-1}$：从$n$到$n + 1$，有$\partial X^{n+1} = (X^n\partial + nX^{n-1})X = X^n(X\partial + 1) + nX^n = X^{n+1}\partial + (n + 1)X^n$。对于$n = p$，右边是$0$。同理，$X\partial^n - \partial^nX = -n\partial^{n-1}$。所以$X^p$和$\partial^p$与两个生成元都可交换，从而与$A_1$中所有元素都可交换。
:::

::: solution exr:lmod-kronecker
1. 同构是一对非零标量$(f_1, f_2)$，满足$f_2a = a'f_1$和$f_2b = b'f_1$，因此$(a', b') = (f_2/f_1)(a, b)$。
2. $(0, 0) = (k \rightrightarrows 0) \oplus (0 \rightrightarrows k)$。把$(a, b)$分解为非零直和项时，维数向量$(1, 1)$必须分解为$(1, 0) + (0, 1)$，于是两个映射都是$0$。所以$(a, b) \neq (0, 0)$不可分解。由第1部分可知，这些类就是射影直线上的点$(a : b)$。
3. 在无限域上，射影直线是无限的。Kronecker 箭图的图有重边，所以它不是 Dynkin 图 [@gabriel1972]。
:::

::: solution exr:lmod-hamilton
1. 一个非零子模包含某个$q \neq 0$，因此包含$q^{-1}q = 1$，从而包含全部的$\mathbb{H}$。
2. $\operatorname{End}_\mathbb{H}(\mathbb{H}) \cong \mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$.
3. 对$w \in \mathbb{C}$，有$wj = j\bar w$。所以$q = z + wj$把$1$映到$1 \cdot z + j\bar w$，把$j$映到$zj + wj^2 = 1 \cdot (-w) + j\bar z$。它的矩阵是$\begin{pmatrix} z & -w \\ \bar w & \bar z \end{pmatrix}$。所以$i$、$j$和$k = ij$对应$\begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}$、$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$和$\begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix}$。前两个的积是第三个，其平方是$-I$，所以$ijk = k^2 = -1$。
4. $\mathbb{H}$-模$M$在$\mathbb{R}$上有限维，它由有限个元素在$\mathbb{H}$上张成。命题A1的证明「生成集包含一组基」只用到了非零标量的逆，所以对$\mathbb{H}$和$M \cong \mathbb{H}^d$也成立。因此$\dim_\mathbb{R} M = 4d$，而它绝不是$3$。
:::
