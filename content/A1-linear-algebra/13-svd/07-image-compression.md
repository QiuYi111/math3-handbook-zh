---
title: 压缩一张图片
---

一个灰度图像由$m \times n$个像素组成，是一个从0（黑色）到255（白色）的数字构成的$m \times n$矩阵。本节使用奇异值分解（SVD）对图像进行压缩，并检验Eckart与Young定理所承诺的效果。

测试图片是一幅$128 \times 128$绘制的房屋、树木以及越过条纹田野的太阳图。它由一个公式生成，因此你可以无需下载即可重建它。行从上到下排列，而$i$和$j$从0开始计数。天空向下变暗，田野呈柔和的丘陵状上升，每一条后续规则都会覆盖前面的规则：

```go file=examples/A1/svd/svd_test.go region=pixel
v := 150 + 70*i/90 // sky
if (i-26)*(i-26)+(j-98)*(j-98) <= 13*13 {
    v = 250 // sun
}
if h := 88 - j*(127-j)/512; i >= h { // field
    v = 70 + (i-h)/2
    if (i/3)%2 == 0 {
        v += 18
    }
}
if 60 <= i && i < 100 && 14 <= j && j < 56 {
    v = 205 // wall
}
if 34 <= i && i < 60 && abs(2*j-69) <= 2*(i-34)+4 {
    v = 55 // roof
}
if 76 <= i && i < 100 && 28 <= j && j < 38 {
    v = 35 // door
}
if 68 <= i && i < 80 && 42 <= j && j < 51 {
    v = 120 // window
}
if 74 <= i && i < 104 && 98 <= j && j < 104 {
    v = 45 // trunk
}
if (i-62)*(i-62)+(j-101)*(j-101) <= 17*17 { // crown
    v = 75
    if (i*7+j*3)%5 == 0 {
        v += 30
    }
}
return float64(v)
```

该包将图片存储在文件`testdata/picture.pgm`中，格式为二进制PGM格式。PGM文件是一个简短的文本头`P5`，后接宽度、高度以及最大值255，接着按行逐像素存储一个字节的数据。函数`ReadPGM`和`WritePGM`属于`compress.go`，用于读取和写入该文件，许多图像查看器能够显示它。

秩-$k$近似是$A_k$的有限项和@thm:eckart-young。它只需矩阵$U$和$V$的前$k$列以及前$k$个奇异值：

```go file=examples/A1/svd/compress.go region=compress
m, n := len(u), len(v)
b := zeros(m, n)
for t := 0; t < k && t < len(sigma); t++ {
    for i := 0; i < m; i++ { // add σ_t u_t v_t^T, one row at a time
        c := sigma[t] * u[i][t]
        for j := 0; j < n; j++ {
            b[i][j] += c * v[j][t]
        }
    }
}
return b
```

该测试计算图片的奇异值分解（SVD），并求出$k = 1, 5, 20, 50$的近似值及其在两种范数下的误差。它还检验@thm:eckart-young的谱部分：通过第二次奇异值分解计算出$A - A_k$的谱范数，必须等于$\sigma_{k+1}$。

```go file=examples/A1/svd/svd_test.go region=picture
u, sigma, v, sweeps := SVD(a)
rank := 0
for _, s := range sigma {
    if s > 1e-10*sigma[0] {
        rank++
    }
}
total := 0.0 // the squared Frobenius norm of a
for _, s := range sigma {
    total += s * s
}
t.Logf("%d sweeps, rank %d, sigma1 = %.1f", sweeps, rank, sigma[0])
for _, k := range []int{1, 5, 20, 50} {
    b := Compress(u, sigma, v, k)
    e := zeros(128, 128) // the error a - b
    frob := 0.0
    for i := range a {
        for j := range a[i] {
            e[i][j] = a[i][j] - b[i][j]
            frob += e[i][j] * e[i][j]
        }
    }
    _, se, _, _ := SVD(e) // se[0] is the spectral norm of the error
    t.Logf("k = %2d: spectral %.4f, Frobenius %.4f, numbers stored %5d",
        k, se[0]/sigma[0], math.Sqrt(frob/total), k*(128+128+1))
    // Eckart-Young: the spectral error is sigma_{k+1}.
    if !near(se[0], sigma[k], 1e-9*sigma[0]) {
        t.Fatalf("k = %d: error %g, sigma_{k+1} = %g", k, se[0], sigma[k])
    }
}
```

运行了13次扫掠，得到秩66：图像里有许多重复的行和列，天空和条纹处都有，所以它不是满秩。最大的奇异值是$\sigma_1 = 18710.6$，接近$\lVert A \rVert_F = 19429.1$，因为第一项承载了平均亮度：$\sigma_1^2$占$\lVert A \rVert_F^2$的93%。输出的结果中，把$A_k$存成$k(m + n + 1)$个数值：

| $k$ | 谱误差 $\sigma_{k+1}/\sigma_1$ | 弗罗贝尼乌斯误差 | 存储的数值 | 占 $128^2$ |
|---|---|---|---|---|
| 1 | 0.1628 | 0.2694 | 257 | 1.6% |
| 5 | 0.0534 | 0.1053 | 1285 | 7.8% |
| 20 | 0.0129 | 0.0421 | 5140 | 31.4% |
| 50 | 0.0034 | 0.0069 | 12850 | 78.4% |

@fig:compression-ranks展示了这些图像。只用$k = 1$时，只剩下行和列的亮度模式，即一个乘积$\mathbf{u}_1\mathbf{v}_1^{\mathsf T}$。用$k = 5$时，房屋和太阳出现了，边缘有条纹状误差。用$k = 20$时，图像接近原图。剩下的误差在太阳和树的圆形边缘，少数几行和几列描述不好这些地方。画图前，所有元素都截到0到255之间，如@pit:low-rank-entries所要求。

::: figure fig:compression-ranks {fig=a1-compression-ranks width=1.0}
测试图像（左图）及其最佳近似$A_k$，秩为$k = 1, 5, 20, 50$。相对谱误差为$0.163$、$0.053$、$0.013$和$0.003$。一张秩为20的图像存储了5140个数值，而非16384个。
:::

为什么图片能很好地压缩？@fig:singular-value-decay将图片的奇异值与一个$128 \times 128$个随机灰度值的矩阵的奇异值进行比较。图片的奇异值持续下降：$\sigma_{21}$是$\sigma_1$的1.3%，因为图片中相邻行相似。对于噪声而言，$\sigma_2$约为$\sigma_1$的10%，携带平均灰度值，之后数值缓慢下降：$\sigma_{51}$仍为$\sigma_2$的一半。没有少量成分能描述噪声，因此低秩近似对噪声无效。

::: figure fig:singular-value-decay {fig=a1-singular-value-decay width=0.7}
以对数刻度表示的奇异值$\sigma_k/\sigma_1$，分别对应测试图像和一个$128 \times 128$的噪声矩阵，噪声矩阵的元素是0到255的随机数。测试图像的秩为66，所以它的曲线到那里为止。噪声矩阵是满秩，它的值下降得很慢。
:::

::: remark rem:jpeg
JPEG格式不用奇异值分解。它把图像切成$8 \times 8$像素的块，每块在一组固定的余弦基下表示，这在傅里叶分析那一卷里有讲。固定基不需要存，而奇异值分解得到的向量$\mathbf{u}_i$和$\mathbf{v}_i$必须和图像一起存。奇异值分解为一个矩阵找到最好的基；当数据没有固定结构时，比如下一章的数据，它是首选工具。
:::

对于大矩阵，即使计算一次奇异值分解（SVD）也是昂贵的，大约需要 $mn^2$ 次运算。随机化方法可以以大约 $mnk$ 次运算找到前 $k$ 个奇异值和对应的奇异向量。它们将 $A$ 乘以少数几个随机向量，乘积主要位于前几个左奇异向量的张成空间中 [@halko2011]。@exr:svd-randomized 使用该包中的函数 `Randomized` 尝试这种方法。

::: check chk:svd-picture
1. 一张$128 \times 128$的图片秩为满秩 128。$A_{10}$要存储多少个数？这占整张图片的几分之几？
2. 一幅图像每一行都相同。它的秩是多少？$A_1$有多好？
3. 为何在一幅灰度值均介于35与250之间的图像中，$\sigma_1$承载了大部分$\lVert A \rVert_F$？
:::
