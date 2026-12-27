---
title: 本章小结
---

- 若相等的键保持原顺序，排序就是稳定的；若只需$O(1)$个额外字，或使用栈时需$O(\log n)$个（@def:srt-stable），则是就地排序。插入排序做$\operatorname{inv}(a)$次移动，随机排列平均有$n(n-1)/4$个逆序对（@prop:srt-insertion-inversions）。
- 二叉堆是一个数组，其中每个键都不小于它的子节点（@def:srt-heap）。自底向上建堆至多做$2(n - 1)$次比较（@prop:srt-build-heap），堆排序在原地用$O(n \log n)$步完成（@thm:srt-heapsort）。
- 分区围绕基准划分数组（@lem:srt-partition）。随机化快速排序对每个输入平均做$2(n+1)H_n - 4n \le 2n \ln n$次比较（@thm:srt-quicksort-expected），最坏情况下做$n(n-1)/2$次。
- 每种比较排序平均至少做$\log_2 n!$次比较（@thm:srt-average-lower-bound），合并两个长度为$n$的列表需要$2n - 1$次（@prop:srt-merge-lower-bound）。
- 计数排序和基数排序将关键字作为下标，对整数进行线性时间的排序（@prop:srt-radix-correct）。桶排序在关键字均匀分布的情况下，运行时间为线性期望时间（@prop:srt-bucket-expected）。
- 最小值和最大值一起需要恰好 $\lceil 3n/2 \rceil - 2$ 次比较（@prop:srt-min-max）。使用随机基准的选取需要线性期望时间（@thm:srt-randomized-select），使用中位数的中位数可达到线性最坏情况时间（@thm:srt-linear-select）。
