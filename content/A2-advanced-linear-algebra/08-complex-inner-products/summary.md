---
title: 本章小结
---

- 埃尔米特内积对第二个位置线性，共轭对称，且正定。在$\mathbb{C}^n$上它由$\langle z, w \rangle = z^*w$给出。
- 共轭转置$A^*$可以把矩阵移到内积的另一边：$\langle Az, w \rangle = \langle z, A^*w \rangle$，并且$(AB)^* = B^*A^*$。
- $\lVert u + v \rVert^2 = \lVert u \rVert^2 + 2\operatorname{Re}\langle u, v \rangle + \lVert v \rVert^2$。柯西-施瓦茨不等式成立，极化恒等式用四个长度给出内积。
- 在标准正交基中，$v$的坐标是$\langle e_k, v \rangle$，其中基向量放在第一个位置。对$\mathbb{C}$做Gram-Schmidt过程时，系数$\langle q_k, a_j \rangle$要按这个顺序取。
- Riesz：在有限维空间中，每个线性泛函都形如$\varphi(v) = \langle u, v \rangle$，且向量$u$唯一；映射$\varphi \mapsto u$是共轭线性的。
- $T : V \to W$的伴随$T^* : W \to V$满足$\langle T^*w, v \rangle = \langle w, Tv \rangle$。在标准正交基下，它的矩阵是共轭转置，并且$\ker T^* = (\operatorname{range} T)^{\perp}$。
- 若算子保持内积，即$U^*U = I$成立，则称它为酉算子。它的特征值都在单位圆上。
- 自伴算子$T = T^*$取实值$\langle v, Tv \rangle$，有实特征值，且有相互正交的特征向量。每个算子都可分解为$T = A + iB$，其中$A$和$B$都是自伴算子。
- 傅里叶系数$c_k = \langle e_k, f \rangle$给出傅里叶和$S_Nf$，它是一个正交投影，并且$\sum |c_k|^2 \le \lVert f \rVert^2$。
- 傅里叶向量$f_k(j) = \omega^{jk}/\sqrt N$构成$\mathbb{C}^N$的一组标准正交基，离散傅里叶变换$X = U^*x$给出在该基下的坐标。它是酉变换。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\langle u, v \rangle$ | 埃尔米特内积，对第二个位置线性 | @sec:cip-hermitian |
| $\lVert v \rVert$ | 向量的长度，$\sqrt{\langle v, v \rangle}$ | @sec:cip-hermitian |
| $A^{*}$ | 矩阵的共轭转置 | @sec:cip-hermitian |
| $T^{*}$ | 线性映射的伴随 | @sec:cip-adjoint |
| $\omega$ | 傅里叶基的单位根 $e^{2\pi i/N}$ | @sec:cip-fourier |
