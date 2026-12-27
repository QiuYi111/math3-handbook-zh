---
title: 本章小结
---

- 群有阿贝尔因子的次正规列时称为可解群（@def:solv-solvable）。导出列$G^{(i+1)} = (G^{(i)})'$（@def:solv-derived-series）由正规子群组成（@lem:solv-derived-normal），且$G$可解当且仅当它到达$\{e\}$（@prop:solv-derived-criterion）。有限群可解当且仅当其合成因子都是素数阶（@prop:solv-composition）。
- $S_n$恰好可解当且仅当$n \leq 4$。对于$n \geq 5$，导出级数在$A_n$（@thm:solv-sn）处停止。@alg:solv-derived-series从生成元计算置换群的导出级数，立方群不可解。
- 可解群的子群和商群都可解，且可解群的可解扩张也可解（@thm:solv-closure）。阶为$pq$和$p^2 q$的群都可解（@cor:solv-pq）。
- 一个多项式恰好能用根式求解当且仅当它的伽罗瓦群是可解群。五次方程$x^5 - 4x + 2$的伽罗瓦群为$S_5$，没有根式公式（@sec:solv-galois）。
- 群有中心列时称为幂零群（@def:solv-central-series，@def:solv-nilpotent）。下中心列向下延伸，上中心列向上延伸（@def:solv-lower-central，@def:solv-upper-central），且二者在同一步数到达终点，这个步数称为幂零类（@prop:solv-lower-upper，@def:solv-class）。幂零群是可解群（@prop:solv-nilpotent-solvable），而$S_3$表明其逆命题不成立。
- $Q_8$、$D_4$和海森堡群的幂零类为2，$D_{2^k}$的幂零类为$k$。$D_n$是幂零群当且仅当$n$是2的幂（@ex:solv-dihedral）。每个有限$p$-群都是幂零群（@prop:solv-p-group-nilpotent）。
- 在幂零群中，每一个真子群都比它的正规化子小（@prop:solv-normalizers-grow）。一个有限群是幂零群当且仅当它是其Sylow子群的直积（@thm:solv-finite-nilpotent）。
- 伯恩赛德定理指出，阶为$p^a q^b$的群是可解群（@thm:solv-burnside），费特-汤普森定理指出，奇数阶群是可解群（@thm:solv-feit-thompson）。一个可解的单群的阶是素数（@lem:solv-simple）。
