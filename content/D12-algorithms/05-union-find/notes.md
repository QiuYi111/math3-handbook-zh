---
title: 补充阅读
---

## 历史

B. A. Galler和M. J. Fischer在1964年把等价关系的类保存为树，用于编译器必须视为同一变量的名称[@galler1964]。J. E. Hopcroft和J. D. Ullman在1973年证明了界限$O(m \log^{*} n)$[@hopcroft1973b]。R. E. Tarjan在1975年用$\alpha$证明了该界限[@tarjan1975]，并在1979年证明了一大类指针算法无法做得更好[@tarjan1979]。Tarjan和J. van Leeuwen在1984年分析了路径减半、路径分割以及许多其他变体[@tarjan1984]。M. L. Fredman和M. E. Saks在1989年在单元探针模型中证明了下界[@fredman1989]。R. Seidel和M. Sharir在2005年给出了自顶向下的分析[@seidel2005]。

W. Ackermann在1928年发表他的函数，论文关于希尔伯特对实数的构造@ackermann1928。J. B. Kruskal在1956年发表了他的最小生成树算法@kruskal1956。A. V. Aho、J. E. Hopcroft和J. D. Ullman在1976年研究了最近公共祖先@aho1976。S. R. Broadbent和J. M. Hammersley在1957年引入渗流@broadbent1957，M. E. J. Newman和R. M. Ziff在2000年用并查集计算了其阈值@newman2000。

## 在后续章节中的位置

第6、7和9章导入包`unionfind`。第7章用它实现Kruskal算法和Borůvka算法。F5讲述原始递归，并证明阿克曼函数可计算但不是原始递归的。

## 其他书籍

T. H. Cormen、C. E. Leiserson、R. L. Rivest和C. Stein [@cormen2022，第19章]讨论了不相交集合森林，他们用$\alpha(n)$证明界限的证明就是@sec:dsu-alpha的证明。D. E. Knuth [@knuth1997，第2.3.3节]讨论了Galler和Fischer关于等价关系的算法。
