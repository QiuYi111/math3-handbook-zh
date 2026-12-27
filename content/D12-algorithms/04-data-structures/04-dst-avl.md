---
title: AVL 树
---

一个包含$n$个节点的搜索树，其高度至少为$\log_2(n + 1) - 1$（@prop:tree-binary-height），一条路径的高度为$n - 1$。一个平衡搜索树在每次插入和删除后都能保持其高度为$O(\log n)$。它通过旋转改变形状，但能保持键的顺序。Adelson-Velsky 和 Landis [@adelson1962] 提出的 AVL 树是第一个平衡搜索树。

## 旋转

设$y$为搜索树中的一个节点，其左孩子为$x$。设$A$和$B$分别为$x$的左子树和右子树，$C$为$y$的右子树。在$y$处进行右旋转，使$x$占据$y$的位置，使$y$成为$x$的右孩子，并使$B$成为$y$的左子树。在$x$处进行左旋转可撤销上述操作。这两者均为**树旋转**。@fig:dst-rotation展示了两者。

::: figure fig:dst-rotation {fig=d12-dst-rotation width=0.85}
在$y$处进行右旋转，以及在$x$处进行左旋转以抵消该操作。子树$A$、$B$和$C$作为整体移动。中序序列在两侧均为$A, x, B, y, C$。在右旋转中，$A$的节点上移一层，$C$的节点下移一层。
:::

::: proposition prop:dst-rotation (旋转保持顺序)
旋转改变三个链接，用$O(1)$步完成。它保持树的中序遍历序列。所以在二叉搜索树中旋转后，得到的仍是含相同键的二叉搜索树。
:::

::: proof
右旋转使$y$的父链接变为$x$，$x$的右链接变为$y$，$y$的左链接变为$B$。旋转前，该子树的中序序列是$A, x, B, y, C$：$y$的左子树列出$A, x, B$。旋转后，$x$位于其左子树$A$之后，其右子树之前，其右子树的序列是$B, y, C$。因此它又变成$A, x, B, y, C$，其余部分的树不变。最后一条结论来自@prop:dst-inorder。
:::

::: lean prop:dst-rotation
:::

## 平衡条件

::: definition def:dst-avl (AVL树)
**AVL树** 是一种二叉搜索树，在每个节点处，其左子树和右子树的高度之差最多为1。空子树的高度为 $-1$。
:::

::: lean def:dst-avl
:::

每个节点存储其高度，因此在节点上检查平衡只需$O(1)$步。问题是：高度为$h$的AVL树最小可以有多少个节点。设$N(h)$为高度为$h$的AVL树的最少节点数，则有$N(0) = 1$和$N(1) = 2$。高度为$h \ge 2$的最小树有一个子树的高度为$h - 1$，为了尽可能小，另一个子树的高度为$h - 2$，且这两个子树都是各自高度的最小AVL树。所以
$$
N(h) = N(h - 1) + N(h - 2) + 1 \quad (h \ge 2) .
$$
数值为$1, 2, 4, 7, 12, 20, 33, \dots$，而@fig:dst-avl-fibonacci展示了$h \le 4$的树状结构。

::: figure fig:dst-avl-fibonacci {fig=d12-dst-avl-fibonacci width=1.0}
高度为 0 到 4 的最小 AVL 树，各有 $n = 1, 2, 4, 7, 12$ 个节点。对于 $h \ge 2$，根节点左侧是高度为 $h - 1$ 的子树，右侧是高度为 $h - 2$ 的子树。每棵树的根节点已着色。各树的规模为 $F_{h+3} - 1$。
:::

::: theorem thm:dst-avl-height (AVL树的高度)
高度为$h$的AVL树至少有$F_{h+3} - 1$个节点，其中$F_k$是第$k$个斐波那契数。因此，一个包含$n$个节点的AVL树的高度为
$$
h < 1.4405 \log_2(n + 2) - 1.3277 < 1.45 \log_2(n + 2) .
$$
:::

::: proof
两边同时加上1，得到递推式：$N(h) + 1 = (N(h-1) + 1) + (N(h-2) + 1)$。由$N(0) + 1 = 2 = F_3$和$N(1) + 1 = 3 = F_4$，归纳可得$N(h) + 1 = F_{h+3}$。设黄金比为$\phi = (1 + \sqrt5)/2$和$\psi = (1 - \sqrt5)/2$。由比奈公式（@thm:binet），得$F_k = (\phi^k - \psi^k)/\sqrt5 > \phi^k/\sqrt5 - 1$，因为$|\psi| < 1$。所以
$$
n + 2 \ge N(h) + 2 = F_{h+3} + 1 > \phi^{h+3}/\sqrt5 .
$$
取以 $\phi$ 为底的对数，得$h < \log_\phi(n + 2) + \log_\phi \sqrt5 - 3$。现在用 $1/\log_2 \phi = 1.44042\ldots$ 代入 $\log_\phi x = \log_2 x / \log_2 \phi$，并注意 $\log_\phi \sqrt5 - 3 = -1.32772\ldots$。这就给出了该界。
:::

::: lean thm:dst-avl-height
:::

这个界与实际情况很接近：高度为@fig:dst-avl-fibonacci的树，高度为$h$，有$F_{h+3} - 1$个节点。所以AVL树的高度大约可以比完美树高44%，但不会更高。搜索、Min 和后继操作需要$O(\log n)$步。

## 插入操作

插入操作会添加一个叶子节点，并可能提升从新叶子到根节点路径上的各个节点的高度。在这样的节点上，两个子树的高度可能相差2。通过一次或两次旋转可以修复最低的此类节点，然后整棵树再次达到平衡。

::: algorithm alg:dst-avl-insert (插入一棵 AVL 树)
输入：一棵每个节点都存储高度的AVL树，以及一个键 $k$。

1. 像在二叉搜索树中那样插入$k$，作为高度为0的新叶子。
2. 对于从新叶节点到根节点路径上的每个节点 $x$：
3. $\quad$ 重新从其子节点的高度计算 $x$ 的高度
4. 如果 $x$ 的左子树比 $\quad$ 高 2，那么让 $\ell$ 成为 $x$ 的左孩子：
5. $\quad\quad$如果$\ell$的右子树比左子树高，就在$\ell$处左旋
6. $\quad\quad$ 在 $x$ 处做右旋转，并停止
7. $\quad$ 如果 $x$ 的右子树高出2，则把第4行到第6行中的左和右互换执行
:::

设$x$是第1行之后最低的不平衡节点，且较高的子树在左边。插入前，左子树高$h + 1$，右子树$R$高$h$。现在左孩子$\ell$高$h + 2$。$\ell$的一棵子树高$h + 1$，另一棵高$h$，因为$\ell$平衡且高度增加了。如果较高的是$\ell$的左子树，在$x$处右旋就把$\ell$放到顶部。它的左子树高$h + 1$，新的右孩子$x$有两棵高$h$的子树。如果较高的是右子树，根为$g$，两次旋转就把$g$放到顶部。它的孩子$\ell$和$x$各有两棵子树，高度为$h$和$h$，或$h - 1$。两种情况下，每个节点都平衡，子树高$h + 2$，与插入前相同。因此其上方的节点高度不变，一次插入至多做一次单旋转或一次双旋转。

```go file=examples/D12/dict/avl.go region=avl-insert
func (t *AVL) insert(x *avlNode, k int) *avlNode {
    if x == nil {
        t.n++
        return &avlNode{key: k}
    }
    switch {
    case k < x.key:
        x.left = t.insert(x.left, k)
    case k > x.key:
        x.right = t.insert(x.right, k)
    default:
        return x
    }
    return t.rebalance(x)
}

func (t *AVL) rebalance(x *avlNode) *avlNode {
    fix(x)
    switch ht(x.left) - ht(x.right) {
    case 2: // the left side is too high
        if ht(x.left.left) < ht(x.left.right) {
            x.left = t.rotateLeft(x.left) // first half of a double rotation
        }
        return t.rotateRight(x)
    case -2: // the right side is too high
        if ht(x.right.right) < ht(x.right.left) {
            x.right = t.rotateRight(x.right)
        }
        return t.rotateLeft(x)
    }
    return x
}
```

Go 方法在向上回溯时对路径上的每个节点调用`rebalance`，而对于平衡的节点只重新计算其高度。根据@thm:dst-avl-height和@prop:dst-rotation，一次插入需要$O(\log n)$步，并保持搜索树的性质。测试分别插入20000个有序键和20000个随机键。每次插入后，测试检查顺序、平衡性和存储的高度，检查是否最多做了2次旋转，并检查$n \ge F_{h+3} - 1$。删除时像@alg:dst-bst-delete那样移除一个节点，并用同样的方法修复到根的路径。删除可能使被修复的子树变矮，所以修复可以沿着路径一直向上，总共 $O(\log n)$ 次旋转（@exr:dst-avl-paper）。

::: check chk:dst-avl
1. 根为5，两个子节点为3和8，3下面有叶子1，8下面有叶子9和10，这棵树是AVL树吗？它是搜索树吗？
2. 高度为6的AVL树最少包含多少个节点？
3. 把3、2、1依次插入一棵空的AVL树。会发生哪种旋转？在哪个节点上进行？
:::
