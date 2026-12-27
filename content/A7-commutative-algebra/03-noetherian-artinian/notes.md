---
title: 补充阅读
---

## 历史

诺特在1921年的论文中把升链条件作为理想理论的基础[@noether1921]。阿廷于1927年把有限维代数理论推广到同时满足两个链条件的环上。阿基津在1935年证明：有$1$且满足降链条件的交换环也满足升链条件[@akizuki1935]。霍普金斯（1939年，左理想）和列维茨基（1940年，右理想）在不要求交换的环中证明了同样的结论[@hopkins1939; @levitzki1940]。科恩在1950年证明，素理想决定一个环是否为诺特环[@cohen1950]。他的论文还研究了满足$A$的环，这类环中每个理想$I \neq 0$对应的商环$A/I$都是阿廷环。@thm:nart-akizuki的证明通过链@eq:nart-chain给出，其证明参考了阿蒂亚和麦克唐纳的著作[@atiyahmacdonald1969，第6章和第8章]。

## 后续章节

第4章将本章的理想$(x^2, xy)$和$(x^2, xy, y^3)$分解为初等元成分；根为极大理想的理想是初等理想。第7章用阿廷局部环的长度证明克鲁尔主理想定理。第9章研究$A/\mathfrak{q}^n$的长度如何随$n$变化，@exr:nart-powers在多项式环中计算了它。其分次环是在阿廷环上生成的。第11章将$\mathfrak{m}/\mathfrak{m}^2$在@fig:nart-fat-points中的空间视为局部环的余切空间。

在 Mathlib [@mathlib2026] 中，环的诺特性与阿廷性分别对应`IsNoetherianRing`和`IsArtinianRing`。@prop:nart-stability的第3部分就是`Polynomial.isNoetherianRing`和`MvPolynomial.isNoetherianRing`的商环情形，第2部分就是`IsLocalization.isNoetherianRing`。诺特归纳法是`IsNoetherian.induction`。@thm:nart-cohen是`IsNoetherianRing.of_prime`，@prop:nart-principal-primes是`IsPrincipalIdealRing.of_prime`。@prop:nart-primes-maximal对应的实例是`IsArtinianRing.isMaximal_of_isPrime`，幂零根是`IsArtinianRing.isNilpotent_jacobson`。@thm:nart-akizuki是`isArtinianRing_iff_isNoetherianRing_krullDimLE_zero`。对于@thm:nart-structure，`IsArtinianRing.equivPi`处理约化阿廷环（域直积）的情形，`MaximalSpectrum.toPiLocalizationEquiv`一般地给出局部化的直积。长度是`Module.length`，而@prop:nart-finite-algebra从`IsArtinianRing.of_finite`出发。对于@cor:nart-discrete，库中有`PrimeSpectrum.discreteTopology_iff_finite_and_krullDimLE_zero`。极小素理想的有限性是`minimalPrimes.finite_of_isNoetherianRing`。

## 其他书籍

[@atiyahmacdonald1969，第6至8章] 讨论链条件、诺特环和阿廷环，并给出结构定理。[@eisenbud1995，第2.4节] 讨论有限长度的环和模，并给出阿廷环的结构定理。[@matsumura1986] 同时讨论阿基津定理和科恩定理。
