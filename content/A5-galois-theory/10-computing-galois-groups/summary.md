---
title: 本章小结
---

- $f = a\prod(x - \alpha_i)$的判别式是$\Delta = a^{2n-2}\delta^2$，其中$\delta = \prod_{i<j}(\alpha_i - \alpha_j)$（@def:cgal-discriminant）。它属于$K$，由$f$与$f'$的结式得到，不含根（@prop:cgal-cubic-formula，@alg:cgal-discriminant）。对于$x^3 + px + q$，它是$-4p^3 - 27q^2$。
- 根的排列$\sigma$将$\delta$送到$\operatorname{sgn}(\sigma)\delta$。所以$f$的群包含于$A_n$当且仅当$\Delta$是$K$中的平方（@thm:cgal-discriminant-square）。
- 不可约三次多项式的群在$\Delta$是平方时为$A_3$，否则为$S_3$（@thm:cgal-cubic）。这个三次多项式必须不可约（@pit:cgal-cubic-reducible）。
- $S_4$的传递子群为$S_4$、$A_4$、$D_4$、$C_4$和$V_4$（@prop:cgal-transitive-s4）。预解三次方程的根为$\alpha_1\alpha_2 + \alpha_3\alpha_4$以及它的两个共轭（@def:cgal-resolvent-cubic）。它的有理根和$\Delta$可以区分这五个群（@thm:cgal-quartic、@prop:cgal-c4-d4、@alg:cgal-quartic、@ex:cgal-quartic-groups）。
- 戴德金定理：若$p \nmid \Delta(f)$，则$f$模$p$的各因式的次数是群中某个元素的循环长度（@thm:cgal-dedekind）。这些模式对群给出下界，两个模式常常迫使群为$S_n$（@ex:cgal-quintic-s5）。四次多项式$x^4 + 1$对每个素数模都可约（@prop:cgal-x4-plus-1）。
- 切博塔廖夫定理：弗罗贝尼乌斯类为$C$的素数具有密度$\lvert C\rvert/\lvert G\rvert$（@thm:cgal-chebotarev）。所以每个循环类型都作为模式出现，其密度等于它在$G$中的占比（@cor:cgal-frobenius-density）。对许多素数模计数模式，就能猜出这个群。
- 多项式 $F$ 在 $n$ 个变量中的残差 $f$ 的根，是 $F$ 在置换根处的取值，每个共轭类对应一个根，共轭类由稳定子 $H$ (@def:cgal-resolvent) 决定。一个简单的有理根会使群落入 $H$ (@prop:cgal-resolvent-root) 的一个共轭类。六次残差决定不可约五次多项式是否可解，即其群是否落入 $F_{20}$ 的一个共轭类，当该有理根为简单根时（@prop:cgal-quintic-f20, @prop:cgal-sextic-resolvent, @ex:cgal-sextic-four）。
- 每个有限阿贝尔群都是某个分圆域的某个子域的伽罗瓦群（@thm:cgal-abelian-inverse）。希尔伯特不可约定理对每个$n$给出$S_n$（@prop:cgal-hilbert-irreducibility）。是否每个有限群都在$\mathbb{Q}$上出现，这是尚未解决的逆伽罗瓦问题。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Delta(f)$, $\Delta$ | $f$的判别式 | @sec:cgal-discriminant |
| $\delta$ | 差的乘积 $\alpha_i - \alpha_j$ 与 $i < j$ | @sec:cgal-discriminant |
| $\theta_1, \theta_2, \theta_3$ | 根 $\alpha_1\alpha_2 + \alpha_3\alpha_4$、$\alpha_1\alpha_3 + \alpha_2\alpha_4$、$\alpha_1\alpha_4 + \alpha_2\alpha_3$ 的解析三次方程 | @sec:cgal-quartics |
| $R$ | 四次方程的解析三次方程 | @sec:cgal-quartics |
| $\tau F$ | 多项式 $F$ 其变量经 $\tau$ 重排后 | @sec:cgal-resolvents |
| $R_F$ | $f$对于$F$的广义逆 | @sec:cgal-resolvents |
| $F_{20}$ | 映射$k \mapsto ak + b$的群 $\mathbb{Z}/5$ | @sec:cgal-resolvents |
