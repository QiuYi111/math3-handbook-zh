---
title: 本章小结
---

- 抽象数据类型规定操作及其效果，数据结构则给出这些操作的代价。字典有搜索、插入和删除（@def:dst-dictionary）；优先队列有插入、取最小值、提取最小值和减小键值（@def:dst-priority-queue）。
- 一个带有数组位置的二叉最小堆，DecreaseKey 和 Insert 操作最多需要 $\lfloor \log_2 n \rfloor$ 次比较，ExtractMin 操作最多需要 $2 \lfloor \log_2 n \rfloor$ 次（@alg:dst-decrease-key，@prop:dst-heap-ops）。迪杰斯特拉算法则需要 $O((n + m) \log n)$ 步，使用斐波那契堆时为 $O(m + n \log n)$ 步。二项堆合并需要 $O(\log n)$ 步（@prop:dst-binomial-union）。
- 二叉搜索树每次操作需要 $O(h)$ 步，其中树高为 $h$（@def:dst-bst，@alg:dst-bst-delete）；其中序遍历按顺序列出键（@prop:dst-inorder）。随机插入顺序给出平均深度 $2(1 + 1/n)H_n - 4 = 2 \ln n + O(1)$（@prop:dst-random-bst-depth），而按顺序插入的键形成一条路径。
- 旋转保持中序序列（@prop:dst-rotation）。高度为$h$的AVL树至少有$F_{h+3} - 1$个节点，因此$h < 1.45 \log_2(n + 2)$（@def:dst-avl，@thm:dst-avl-height），插入操作最多需要两次旋转（@alg:dst-avl-insert）。
- 红黑树的高度最多为$2 \log_2(n + 1)$（@def:dst-red-black，@thm:dst-red-black-height）。它对应一棵2-3-4树，而B树把这些树推广到内存块。
- 使用链地址法、且哈希函数来自通用函数族的哈希表，对于不存在的键，平均链长最多为$\alpha$；对于存在的键，最多为$1 + \alpha$（@def:dst-universal-family、@thm:dst-chaining、@alg:dst-chain-table）。函数族$((ax + b) \bmod p) \bmod m$是通用的（@thm:dst-universal）。
- 开放定址将键保留在槽位中，并通过标记来删除（@alg:dst-linear-probing）。在均匀散列下，一次失败的搜索平均最多需要$1/(1 - \alpha)$次探测（@thm:dst-open-addressing），而线性探测大约需要$\frac12 (1 + 1/(1 - \alpha)^2)$次。
- 在Lean中，`Std.HashMap`和`Std.TreeMap`是字典，带有诸如`Std.HashMap.getElem?_insert`这样的引理。Batteries包含二叉堆和二项堆，AVL树的 Fibonacci 界$N(h) + 1 = F_{h+3}$是用`Nat.fib_add_two`证明的。
