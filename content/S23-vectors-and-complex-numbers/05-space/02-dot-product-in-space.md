---
title: 空间中的点积
---

@fig:space-opening中的绳子穿过房间时上升了 2 米。它是陡峭的还是几乎平缓的？要回答这个问题，我们需要空间中两个向量之间的夹角。在平面中，第三章用点积求出了夹角。在空间中，同样的方法也适用，只是多了一个项。

## 三分量的点积

对于$\mathbf{u} = (u_1, u_2, u_3)$和$\mathbf{v} = (v_1, v_2, v_3)$，点积是
$$ \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + u_2 v_2 + u_3 v_3. $$ {#eq:space-dot}
例如，$(1, 2, 3) \cdot (4, -5, 6) = 4 - 10 + 18 = 12$。第三章的规则也成立，证明相同：$\mathbf{u} \cdot \mathbf{v} = \mathbf{v} \cdot \mathbf{u}$，$\mathbf{u} \cdot (\mathbf{v} + \mathbf{w}) = \mathbf{u} \cdot \mathbf{v} + \mathbf{u} \cdot \mathbf{w}$，$(t\mathbf{u}) \cdot \mathbf{v} = t(\mathbf{u} \cdot \mathbf{v})$，以及
$$ \mathbf{v} \cdot \mathbf{v} = v_1^2 + v_2^2 + v_3^2 = \lVert \mathbf{v} \rVert^2 $$
由@thm:space-length。

## 两个向量之间的夹角

空间中两个非零向量之间的夹角，是把它们的箭头从同一点画出时，从$0^\circ$到$180^\circ$的夹角。从同一点出发的两个箭头位于同一平面内，所以这是平面几何中的角。

::: proposition prop:space-angle (空间中的角)
设$\mathbf{u}$和$\mathbf{v}$是空间中的非零向量，设$\theta$是它们之间的夹角。则
$$ \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert}. $$ {#eq:space-angle}
特别地，$\mathbf{u}$和$\mathbf{v}$垂直，当且仅当$\mathbf{u} \cdot \mathbf{v} = 0$。
:::

::: proof
设$\overrightarrow{OU} = \mathbf{u}$和$\overrightarrow{OV} = \mathbf{v}$。如果$O$、$U$和$V$不在同一直线上，它们就在同一平面内，构成一个三角形，在$O$处的角是$\theta$。由几何中的余弦定理得
$$ UV^2 = OU^2 + OV^2 - 2 \cdot OU \cdot OV \cos\theta. $$
由点积的规则，$UV^2 = \lVert \mathbf{v} - \mathbf{u} \rVert^2 = (\mathbf{v} - \mathbf{u}) \cdot (\mathbf{v} - \mathbf{u}) = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v}$。比较两个等式：$\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$。如果$O$、$U$和$V$在同一直线上，那么$\mathbf{v} = k\mathbf{u}$，其中$k \ne 0$，而$\theta$在$k > 0$时为$0^\circ$，在$k < 0$时为$180^\circ$。此时@eq:space-angle的两边都等于$k / |k| = \pm 1$。最后，$\theta = 90^\circ$当且仅当$\cos\theta = 0$，也就是当$\mathbf{u} \cdot \mathbf{v} = 0$时。
:::

::: lean prop:space-angle
:::

所以，判断向量是否垂直的方法与平面中相同。例如，$(1, 2, 2) \cdot (2, 1, -2) = 2 + 2 - 4 = 0$，因此这两个向量垂直，尽管没有一个分量是$0$。画出这两个箭头时，这个事实可能被掩盖，因为平面图会改变角的大小。

::: example ex:space-cube-diagonal
立方体的体对角线与一条棱的夹角是多少？取顶点为$(0, 0, 0)$和$(1, 1, 1)$的单位立方体。在顶点$V = (1, 0, 0)$处，一条棱沿$\mathbf{e}_2 = (0, 1, 0)$方向，体对角线指向$(0, 1, 1)$，沿$\mathbf{w} = (-1, 1, 1)$方向（@fig:space-cube-angle）。由@eq:space-angle，得
$$ \cos\theta = \frac{(0, 1, 0) \cdot (-1, 1, 1)}{1 \cdot \sqrt{3}} = \frac{1}{\sqrt{3}}, $$
所以$\theta \approx 54.7^\circ$。每个立方体都得到相同的角，因为较大的立方体是这个立方体的放大版。
:::

::: figure fig:space-cube-angle {fig=s23-space-cube-angle width=0.5}
立方体的体对角线和一条棱在顶点$V$处相交，夹角约为$54.7^\circ$，其中$\cos\theta = 1 / \sqrt{3}$。
:::

## 绳子与地面的夹角

直线与地面的夹角，是这条直线与它在地面上的影子之间的夹角，这里的影子是光线垂直向下照射时形成的。向量$(x, y, z)$在地面上的影子是$(x, y, 0)$。

::: example ex:space-string-angle
@ex:space-string中的绳子沿$\mathbf{v} = (-3, 6, 2)$方向，长度为 7。它的影子是$\mathbf{s} = (-3, 6, 0)$，长度为$\sqrt{45}$。由@eq:space-angle，
$$ \cos\varphi = \frac{9 + 36 + 0}{7\sqrt{45}} = \frac{\sqrt{45}}{7} \approx 0.958, $$
所以绳子与地面的夹角$\varphi \approx 16.6^\circ$。它几乎是平的。与竖直方向$\mathbf{e}_3$的夹角满足$\cos = 2/7$，约为$73.4^\circ = 90^\circ - 16.6^\circ$，这是合理的。
:::

第三章的向量投影公式在空间中也适用，形式相同：$\operatorname{proj}_{\mathbf{v}} \mathbf{u} = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\mathbf{v}$。上面的影子$\mathbf{s}$是另一种投影，是投影到平面上，而@exr:space-shadow把这两者联系起来。

::: pitfall pit:space-many-perpendicular (在空间中，许多方向都垂直于同一个向量)
在平面中，所有与非零向量$\mathbf{n}$垂直的向量都是同一个向量的倍数；第四章用过这一点。在空间中，这不对。向量$(1, 0, 0)$和$(0, 1, 0)$都垂直于$\mathbf{e}_3$，但它们不平行。所有垂直于$\mathbf{e}_3$的向量都位于地面上。所以空间中的一条直线没有唯一的法向方向，而法向量属于一个平面，如@sec:planes所示。
:::

::: check chk:dot-product-in-space
1. 计算 $(2, -1, 3) \cdot (1, 4, 1)$。这两个向量互相垂直吗？
2. 求一个数$k$，使$(1, k, 2) \cdot (3, 1, -1) = 0$。
3. 求向量$(1, 1, 0)$与向量$(1, 0, 1)$之间的夹角。
:::
