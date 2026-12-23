# 图像滤波

[返回模块目录](index.md) | [返回HMPP API参考](../../api_reference.md)

## Conv

对两幅图像进行二维卷积运算。

函数接口声明如下：

HmppResult HMPPI_Conv_8u_C1R(const uint8_t *pSrc1, int src1Step, HmppiSize src1Size, const uint8_t*pSrc2, int src2Step, HmppiSize src2Size, uint8_t *pDst, int dstStep, int divisor, int algType);

HmppResult HMPPI_Conv_32f_C1R(const float *pSrc1, int src1Step, HmppiSize src1Size, const float*pSrc2, int src2Step, HmppiSize src2Size, float *pDst, int dstStep, int algType);

- 如果设置了HMPPI_ROI_FULL标志，该函数执行由pSrc1和pSrc2参数指向的两个源图像之间的完整二维有限线性卷积。目标图像h[i, j]通过以下公式计算：

  ![两幅图像按二维卷积下标相乘求和，再除以 divisor](../../figures/iconv-1.png)

  其中，

  - Mh = Mf + Mg - 1

    - Mf 是第一个源图像矩阵 f 的行数
    - Mg 是第二个源图像矩阵 g 的行数

  - Nh = Nf + Ng - 1

    - Nf 是第一个源图像矩阵 f 的列数
    - Ng 是第二个源图像矩阵 g 的列数

  - 0 ≤ i < Mh, 0 ≤ j < Nh

  - 计算f、g所有可能的 i,j 位置，超出下标部分使用零填充计算：

    ![图像 f 在有效宽高范围内取原像素，范围外补零](../../figures/iconv-2.png)
    
    ![图像 g 在平移后的下标越界时补零](../../figures/iconv-3.png)

- 如果设置了 HMPPI_ROI_VALID 标志，该函数执行由 pSrc1 和 pSrc2 参数指向的两个源图像之间的有效二维有限线性卷积。函数操作得到的目标图像 h[i, j] 通过以下公式计算：

  ![有效卷积将图像 g 的行列顺序反转，与 f 的对应窗口逐项相乘求和后除以 divisor](../../figures/iconv-4.png)

  其中，
  
  - Mh = |Mf - Mg| + 1
    - Mf 是第一个源图像矩阵 f 的行数
    - Mg 是第二个源图像矩阵 g 的行数
  - Nh = |Nf - Ng| + 1
    - Nf 是第一个源图像矩阵 f 的列数
    - Ng 是第二个源图像矩阵 g 的列数
  - 0 ≤ i < Mh, 0 ≤ j < Nh
  
  这种情况假定 Mf ≥ Mg 且 Nf ≥ Ng。当 Mf < Mg 且 Nf < Ng 时，公式中的下标索引 g 必须替换为 f。对于源图像尺寸的任何其他组合，该函数不执行任何操作。

注意：接受 float 类型输入数据的函数风格使用相同的求和公式，但不对结果进行缩放（假定除数为 1）。

本例中的图像尺寸按宽 × 高表示。源图像 f 和 g 的大小均为 3 × 5 像素，对应 5 行 3 列的矩阵。

```text
f = g = [1 1 1
   1 0 0
   1 1 1
   0 0 1
   1 1 1]
```

当 divisor 为 1 时，HMPPI_ROI_FULL 模式生成的卷积图像 h 大小为 5 × 9 像素，对应 9 行 5 列的矩阵。

```text
h = [1 2 3 2 1 
  2 2 2 0 0 
  3 4 6 4 2
  2 2 4 2 2
  3 6 11 6 3
  2 2 4 2 2
  2 4 6 4 3
  0 0 2 2 2
  1 2 3 2 1]
```

当 divisor 为 1 时，HMPPI_ROI_VALID 模式生成的卷积图像 h 大小为 1 × 1 像素。

```text
h = [11]
```

**参数**

| 参数名   | 描述                                               | 取值范围                                                     | 输入/输出 |
| -------- | -------------------------------------------------- | ------------------------------------------------------------ | --------- |
| pSrc1    | 指向源图像1感兴趣区域的指针。                      | 非空                                                         | 输入      |
| src1Step | 源图像1中连续行起点之间的距离（以字节为单位）。    | 正整数                                                     | 输入      |
| src1Size | 源图像1的像素尺寸。                                | src1Size.width∈(0,INT_MAX]，src1Size.height∈(0,INT_MAX]      | 输入      |
| pSrc2    | 指向源图像2感兴趣区域的指针。                      | 非空                                                         | 输入      |
| src2Step | 源图像2中连续行起点之间的距离（以字节为单位）。    | 正整数                                                     | 输入      |
| src2Size | 源图像2的像素尺寸。                                | src2Size.width∈(0,INT_MAX]，src2Size.height∈(0,INT_MAX]      | 输入      |
| pDst     | 指向目标图像感兴趣区域的指针。                     | 非空                                                         | 输出      |
| dstStep  | 目标图像中连续行起点之间的距离（以字节为单位）。   | 正整数                                                     | 输入      |
| divisor  | 用于整除计算结果的整数值（仅整数数据操作时需要）。 | 非零                                                         | 输入      |
|algType|将算法模式与输出区域标志按位或组合。|HMPP_ALG_AUTO 自动选择，HMPP_ALG_DEFAULT 直接计算，HMPP_ALG_FFT 使用 FFT。HMPPI_ROI_FULL 保留完整卷积结果，HMPPI_ROI_VALID 仅保留两个输入完全重叠的部分。|输入|

**返回值**

- 成功：返回HMPP_STS_NO_ERR。
- 失败：返回错误码。

**错误码**

| 错误码                | 描述                                    |
| --------------------- | --------------------------------------- |
| HMPP_STS_NULL_PTR_ERR | 任何指定的指针为空。                    |
| HMPP_STS_SIZE_ERR     | src1Size或src2Size的字段为零或负值。    |
| HMPP_STS_STEP_ERR     | 步长不为正，或目标步长小于输出行所需的字节数。32f 接口的步长还必须是 sizeof(float) 的整数倍。 |
| HMPP_STS_DIV_BY_ZERO  | divisor为零。                           |
| HMPP_STS_ALG_TYPE_ERR | algType值非法。                         |

**示例**

```c
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"

#define SRC1_WIDTH 5
#define SRC1_HEIGHT 5
#define SRC2_WIDTH 3
#define SRC2_HEIGHT 3

void ConvExample()
{
    HmppiSize src1Size = {5, 5};
    HmppiSize src2Size = {3, 3};
    uint8_t src1[5 * 5] = {
        1, 2, 3, 4, 5,
        6, 7, 8, 9, 10,
        11, 12, 13, 14, 15,
        16, 17, 18, 19, 20,
        21, 22, 23, 24, 25
    };
    uint8_t src2[3 * 3] = {
        1, 0, 1,
        0, 1, 0,
        1, 0, 1
    };
    uint8_t dst[7 * 7] = {0}; // 7 = 5 + 3 - 1;
    
 
    int divisor = 2; // 卷积结果整除的除数，此处取 2
    int algType = HMPP_ALG_DEFAULT | HMPPI_ROI_FULL;

    HmppResult res = HMPPI_Conv_8u_C1R(src1, 5 * sizeof(uint8_t), src1Size,
                                       src2, 3 * sizeof(uint8_t), src2Size,
                                       dst, 7 * sizeof(uint8_t), divisor, algType);
    printf("result = %d\n", res);
    printf("dst = \n");
    for (int i = 0; i < 7; i++) {
        for (int j = 0; j < 7; j++) {
            printf("%3d ", dst[7 * i + j]);
        }
        printf("\n");
    }
    
}

int main()
{
    ConvExample();
    return 0;
}
```

运行结果

```text
result = 0
dst = 
  0   1   2   3   4   2   2 
  3   4   8   9  11   7   5 
  6  10  17  20  22  14  10 
 11  17  30  32  35  21  15 
 16  25  42  45  47  29  20 
  8  19  28  29  31  22  10 
 10  11  22  23  24  12  12 
```

## FilterLaplacianBorder

此函数将拉普拉斯滤波器应用于源图像src并将结果存储到目标图像dst。边框像素的值根据边框类型和边框值赋值参数获得。此过滤器的内核是参数指定的3x3或5x5大小的矩阵掩码。内核具有以下值，锚点位于中心单元格。

2    4     4     4    2

2    0    2                         4    0    -8     0    4

0   -8    0                         4   -8  -24   -8    4

2    0    2                         4    0    -8     0    4

2    4     4     4    2

此函数所需应用到的buffer空间，需要先使用FilterLaplacianInit来申请，并在主函数中使用该空间。

函数接口声明如下：

- **辅助空间buffer申请与释放函数：**

    HmppResult HMPPI\_FilterLaplacianInit\_8u16s\_C1R\(HmppiSize roiSize, HmppiMaskSize mask, uint8\_t \*\*buffer\);

    HmppResult HMPPI\_FilterLaplacianInit\_32f\_C1R\(HmppiSize roiSize, HmppiMaskSize mask, uint8\_t \*\*buffer\);

    HmppResult HMPPI\_FilterLaplacianRelease\(uint8\_t \*buffer\);

- **主函数：**

    HmppResult HMPPI\_FilterLaplacianBorder\_8u16s\_C1R\(const uint8\_t \*src, int32\_t srcStep, int16\_t \*dst, int32\_t dstStep, HmppiSize roiSize, HmppiMaskSize maskSize, HmppiBorderType borderType, uint8\_t borderValue, uint8\_t \*buffer\);

    HmppResult HMPPI\_FilterLaplacianBorder\_32f\_C1R\(const float \*src, int32\_t srcStep, float \*dst, int32\_t dstStep,HmppiSize roiSize, HmppiMaskSize maskSize, HmppiBorderType borderType, float borderValue, uint8\_t \*buffer\);

**参数**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|src|指向源向量的指针。|非空|输入|
|srcStep|源图像中连续行起点之间的距离（以字节为单位）。|(0,INT_MAX]|输入|
|dst|指向目的向量的指针。|非空|输出|
|dstStep|目标图像中连续行的起点之间的距离（以字节为单位）。|(0,INT_MAX]|输入|
|roiSize|源和目标图像感兴趣区域的大小（以像素为单位）。|roiSize.width∈(0,INT_MAX]，roiSize.height∈(0,INT_MAX]|输入|
|maskSize|预定义掩码。|HmppMskSize3x3或HmppMskSize5x5|输入|
|borderType|边界填充方式。|HMPPI_BORDER_CONST 使用常量填充，HMPPI_BORDER_REPL 复制边缘像素，HMPPI_BORDER_MIRROR 使用镜像延拓。|输入|
|borderValue|指定常量边框像素的常量值，仅当borderType = HMPPI_BORDER_CONST时有意义。|数据类型范围内的值|输入|
|buffer|指向计算所需缓冲区的指针。在init中申请空间与初始化，在release中释放空间，在主函数中使用申请的空间。|非空|输入/输出|

**返回值**

- 成功：返回HMPP\_STS\_NO\_ERR。
- 失败：返回错误码。

**错误码**

|错误码|描述|
|--|--|
|HMPP_STS_NULL_PTR_ERR|src、dst这两个入参中存在空指针。|
|HMPP_STS_SIZE_ERR|roiSize.width、roiSize.height这两个入参中存在值小于等于0。|
|HMPP_STS_STEP_ERR|srcStep、dstStep小于等于0。|
|HMPP_STS_ROI_ERR|roiSize.width * 数据类型所占字节数 > 步长。|
|HMPP_STS_NOT_EVEN_STEP_ERR|srcStep、dstStep不能被src、dst所属数据类型的字节长度整除。|
|HMPP_STS_BAD_ARG_ERR|不支持的borderType类型值或者不支持的maskSize值。|

**示例**

```c
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"
#define SRC_BUFFER_SIZE_T 28
#define DST_BUFFER_SIZE_T 16

int LaplacianBorderExample()
{
    // 每行存放 4 个浮点数，只处理前 2 列。4 行输出占用 16 个元素，源数组另留有额外空间。
    HmppiSize roi = { 2, 4 };
    const float src[SRC_BUFFER_SIZE_T] = { 9.8375815e-16, 4.5484828e-16, 1.4972698e-14, -1.3397389e+25, 1.9061152e+27, -8.8007769e+17, -217025.86, -6.2768196e+14, 4.4335606e+33, 1.0258707e-13, -9.3150633e-11, -5192.7163, 2.536292e+25, 6.0832354e+15, 8.5712402e+29, -0.15451884, -0.2848247, -2.1714717e+10, 2.7212473e+17, -1.3591454e-22, 7.6473188e+21, -2.2729285e-30, 1129877.1, -1.0089557e-05, -1.1054221e+21, -3.8945858e-19, -6.8345717e-34, 60685416};
    float dst[DST_BUFFER_SIZE_T] = {0};

    int32_t srcStep = 4 * sizeof(float);
    int32_t dstStep = 4 * sizeof(float);
    uint8_t *buffer = NULL;
    HmppResult result = HMPPI_FilterLaplacianInit_32f_C1R(roi, HmppMskSize3x3, &buffer);

    if (result == HMPP_STS_NO_ERR) {
        result = HMPPI_FilterLaplacianBorder_32f_C1R(src, srcStep, dst, dstStep, roi, HmppMskSize3x3, HMPPI_BORDER_MIRROR, 0.0f, buffer);
    }
    if (result != HMPP_STS_NO_ERR) {
        printf("result error: %d\n", result);
        if (buffer != NULL) {
            HMPPI_FilterLaplacianRelease(buffer);
        }
        return -1;
    }
    printf("dst= ");
    for(int32_t i = 0; i < DST_BUFFER_SIZE_T; i++){
        printf("%f ",dst[i]);
    }
    printf("\n");
    HMPPI_FilterLaplacianRelease(buffer);
    buffer = NULL;
    return 0;
}

int main(void)
{
    return LaplacianBorderExample();
}
```

运行结果：

```text
dst= -7040621553393860608.000000 15248921593745507597456244736.000000 0.000000 0.000000 -15248921593745507597456244736.000000 17734242492366918663756818277203968.000000 0.000000 0.000000 -35468484984733837327513636554407936.000000 7725912576615863104265256960.000000 0.000000 0.000000 -202903356572033800269201408.000000 35468484984733837327513636554407936.000000 0.000000 0.000000
```

## FilterBorder

使用指定的三维滤波核处理源图像，将结果写入目标图像。边界处的邻域数据由边界类型和边界填充值决定。

调用 HMPPI\_FilterBorderGetSize 获取 pSpec 所需的字节数，再按该大小为 pSpec 分配内存。调用 HMPPI\_CreateKernel3D\_32f 创建滤波核。最后，将滤波核和 pSpec 传入 HMPPI\_FilterBorderInit\_32f，完成 pSpec 的初始化。

函数接口声明如下：

- **辅助函数：**

    HmppResult HMPPI\_CreateKernel3D\_32f\(float\* kernel, HmpprVolume kernelSize\);

    HmppResult HMPPI\_FilterBorderGetSize\(HmpprVolume kernelVolume, HmpprVolume dstRoiVolume, int numChannels, int\* pSpecSize\);

    HmppResult HMPPI\_FilterBorderInit\_32f\(const float\* pKernel, HmpprVolume kernelVolume, int numChannels, HmpprFilterBorderSpec\* pSpec\);

- **主函数：**

    HmppResult HMPPI\_FilterBorder\_32f\_C1V\(const float\* pSrc, int srcPlaneStep, int srcStep, float\* pDst, int dstPlaneStep, int dstStep, HmpprVolume dstRoiVolume, HmpprBorderType borderType, const float borderValue\[1\], const HmpprFilterBorderSpec\* pSpec\);

- **释放函数：**

    HmppResult HMPPI\_FilterBorderRelease\_32f\(HmpprFilterBorderSpec \*pSpec\);

**参数**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|pSrc|指向源体积起点的指针。|非空|输入|
|srcStep|源体积中每个平面连续行起始点之间的距离（以字节为单位）。|非负整数|输入|
|srcPlaneStep|源连续体积平面之间的距离（以字节为单位）。|非负整数|输入|
|pDst|指向目标体积原点的指针。|非空|输入/输出|
|dstStep|目标体积中每个平面连续行起始点之间的距离（以字节为单位）。|非负整数|输入|
|dstPlaneStep|目标连续体积平面之间的距离（以字节为单位）。|非负整数|输入|
|kernel|指向滤波核值的指针。|非空|输入/输出|
|kernelSize|滤波核大小。|正奇数|输入|
|kernelVolume|滤波核体积。|正奇数|输入|
|numChannels|图像通道数。|1|输入|
|pSpecSize|pSpec分配空间的大小。|非空|输入/输出|
|dstRoiVolume|目标体积的感兴趣体积。|正整数|输入|
|borderType|三维图像的边界填充方式。|HmpprBorderType 枚举值。HMPPR_BORDER_CONST 使用常量填充，HMPPR_BORDER_REPL 复制边界像素，HMPPR_BORDER_IN_MEM 使用内存中已有的邻域数据。|输入|
|borderValue|指定常量边框像素的常量值，仅当borderType = HMPPI_BORDER_CONST时有意义。|数据类型范围内的值|输入|
|pSpec|特殊结构体的指针。|非空|输入/输出|

**返回值**

- 成功：返回HMPP\_STS\_NO\_ERR。
- 失败：返回错误码。

**错误码**

|错误码|描述|
|--|--|
|HMPP_STS_NULL_PTR_ERR|入参中存在空指针。|
|HMPP_STS_SIZE_ERR|dstRoiVolume、kernelVolume入参中存在值小于等于0。|
|HMPP_STS_STEP_ERR|srcStep、srcPlaneStep、dstStep、dstPlaneStep小于0。|
|HMPP_STS_CHANNEL_ERR|通道数不为1。|
|HMPP_STS_OVERFLOW|kernelVolume的width、height、depth乘积的值溢出。|

**示例**

```c
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"
void FilterBorderExample()
{
    HmpprVolume kernelVolume = {3, 3, 3};
    HmpprVolume dstRoiVolume = {4, 4, 4};
    int pSpecSize;
    HmppResult result;
    HmpprFilterBorderSpec *pSpec = NULL;
    float pSrc[] = {38.014484, 82.609879, 82.758270, 81.367149, 89.961128, 86.196541, 2.654759, 8.122633, 20.915607, 39.117149, 48.680553, 74.702560, 89.141975, 0.049839, 96.961235, 40.884659, 0.073048, 82.266838, 43.245163, 39.711945, 92.387321, 63.789082, 39.633656, 33.714893, 68.096214, 25.101330, 62.661972, 17.430357, 60.464512, 33.217445, 37.544556, 51.155441, 67.719810, 20.685936, 32.905922, 57.153358, 6.772291, 86.404984, 17.585430, 27.213909, 25.116919, 17.515392, 53.564182, 66.432114, 18.855532, 49.816486, 59.853039, 70.812675, 32.314438, 2.026977, 9.393250, 76.235771, 65.080223, 0.228351, 62.949459, 85.970299, 26.796694, 24.186850, 55.365528, 86.225479, 58.701576, 92.171112, 37.857521, 25.761415};
    HmpprBorderType borderType = HMPPR_BORDER_REPL;
    int srcStep = dstRoiVolume.width * sizeof(float);
    int srcPlaneStep = dstRoiVolume.width * dstRoiVolume.height * sizeof(float);
    int dstStep = srcStep;
    int dstPlaneStep = srcPlaneStep;
    int kernelTotalSize = kernelVolume.width * kernelVolume.height * kernelVolume.depth;
    float *pKernel = HMPPS_Malloc_32f(kernelTotalSize);
    int dataTotalSize = dstRoiVolume.width * dstRoiVolume.height * dstRoiVolume.depth;
    float *pDst = HMPPS_Malloc_32f(dataTotalSize);
    if (pKernel == NULL || pDst == NULL) {
        goto cleanup;
    }
 
    result = HMPPI_FilterBorderGetSize(kernelVolume, dstRoiVolume, 1, &pSpecSize);
    printf("result = %d\n", result);
    if (result != HMPP_STS_NO_ERR) {
        goto cleanup;
    }
    
    pSpec = (HmpprFilterBorderSpec *)HMPPS_Malloc_8u(pSpecSize);
    if (pSpec == NULL) {
        goto cleanup;
    }
    result = HMPPI_CreateKernel3D_32f(pKernel, kernelVolume);
    printf("result = %d\n", result);
    
    if (result != HMPP_STS_NO_ERR) {
        goto cleanup;
    }
    result = HMPPI_FilterBorderInit_32f(pKernel, kernelVolume, 1, pSpec);
    printf("result = %d\n", result);
    
    if (result != HMPP_STS_NO_ERR) {
        goto cleanup;
    }
    float borderValue = pSrc[0];
    result = HMPPI_FilterBorder_32f_C1V(pSrc, srcPlaneStep, srcStep,
                                       pDst, dstPlaneStep, dstStep,
                                       dstRoiVolume, borderType,
                                       &borderValue, pSpec);
    printf("result = %d\n", result);
    
    if (result != HMPP_STS_NO_ERR) {
        goto cleanup;
    }
    for (int i = 0; i < dataTotalSize; i++){
        printf("%f ", pDst[i]);
    }
cleanup:
    if (pSpec != NULL) {
        HMPPI_FilterBorderRelease_32f(pSpec);
    }
    if (pDst != NULL) {
        HMPPS_Free(pDst);
    }
    if (pKernel != NULL) {
        HMPPS_Free(pKernel);
    }
}

int main(void)
{
    FilterBorderExample();
    return 0;
}
```

运行结果：

```text
result = 0
result = 0
result = 0
result = 0
58.525280 59.930946 61.054619 50.821186 55.691948 54.039684 52.591640 46.378212 59.807629 52.972359 42.925499 42.069405 49.808094 51.124115 45.393028 55.123222 52.184692 51.331261 52.249077 45.508339 48.955585 48.016075 47.897263 44.273624 49.801151 47.854038 44.845070 44.447330 42.592846 46.391792 47.622082 56.376503 40.344097 37.633095 42.397793 47.313328 40.404427 40.143230 44.059200 50.277069 45.813835 45.989544 47.561592 50.238838 44.789623 46.495136 49.068993 50.859116 34.800060 29.068176 37.096851 54.951031 32.350891 32.776089 43.875008 61.288776 40.396778 43.783665 51.504829 57.929409 45.802292 48.920948 53.821930 51.945923
```

## FilterMedianBorder

将中值滤波器应用于源图像src并将结果存储到目标图像dst。边框像素的值根据边框类型和边框值赋值参数获得。此过滤器的内核大小由参数指定。

函数声明如下：

HmppResult HMPPI\_FilterMedianBorder\_16s\_C1R\(const int16\_t\* pSrc, int srcStep, int16\_t\* pDst, int dstStep, HmppiSize dstRoiSize, HmppiSize maskSize, HmppiBorderType borderType, int16\_t borderValue\);

**参数**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|pSrc|指向源向量的指针。|非空|输入|
|srcStep|源图像中连续行起点之间的距离（以字节为单位）。|(0, INT_MAX]|输入|
|pDst|指向目的向量的指针。|非空|输出|
|dstStep|目标图像中连续行的起点之间的距离（以字节为单位）。|(0, INT_MAX]|输入|
|dstRoiSize|源和目标图像感兴趣区域的大小（以像素为单位）。|dstRoiSize.width∈(0, INT_MAX]，dstRoiSize.height∈(0, INT_MAX]|输入|
|maskSize|掩码大小。|maskSize.width >=3 且为奇数，maskSize.height >= 3且为奇数|输入|
|borderType|边界填充方式。|HMPPI_BORDER_CONST 使用常量填充，HMPPI_BORDER_REPL 复制边缘像素，HMPPI_BORDER_MIRROR 使用镜像延拓。|输入|
|borderValue|指定常量边框像素的常量值，仅当borderType = HMPPI_BORDER_CONST时有意义。|数据类型范围内的值|输入|

**返回值**

- 成功：返回HMPP\_STS\_NO\_ERR。
- 失败：返回错误码。

**错误码**

|错误码|描述|
|--|--|
|HMPP_STS_NULL_PTR_ERR|pSrc、pDst的入参中存在空指针。|
|HMPP_STS_SIZE_ERR|dstRoiSize.width、dstRoiSize.height这两个入参中存在值小于等于0。|
|HMPP_STS_STEP_ERR|srcStep、dstStep小于等于0。|
|HMPP_STS_ROI_ERR|roiSize.width * 数据类型所占字节数 > 步长。|
|HMPP_STS_NOT_EVEN_STEP_ERR|srcStep、dstStep不能被src、dst所属数据类型的字节长度整除。|
|HMPP_STS_BAD_ARG_ERR|不支持的borderType类型值或者不支持的maskSize值。|

**示例**

```c
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"
#define SRC_BUFFER_SIZE_T 28
#define DST_BUFFER_SIZE_T 16
int MedianBorderExample()
{
    // 4×4 的 ROI 每行 4 个元素。源数组有 28 个元素，使用前 16 个，目标缓冲区容纳 16 个结果。
    HmppiSize roi = { 4, 4 };
    const int16_t src[SRC_BUFFER_SIZE_T] = { 13, 17, 5, -1, 9, -8, 44, -23, -5, 1, 7, 54, 75, -32, -9, -10, 11, -5, 15, -33, 7, -45, 112, 99, -45, 28, 64, 60};
    int16_t dst[DST_BUFFER_SIZE_T] = {0};
    int32_t srcStep = 4 * sizeof(int16_t);
    int32_t dstStep = 4 * sizeof(int16_t);
    HmppiSize mskSize = {3, 3}; 
    HmppResult result = HMPPI_FilterMedianBorder_16s_C1R(src, srcStep, dst, dstStep, roi, mskSize, HMPPI_BORDER_CONST, -1);
    if (result != HMPP_STS_NO_ERR) {
        printf("result error: %d\n", result);
    } else {
        printf("result: %d\n", (int)result);
    }
    printf("dst= ");
    for(int32_t i = 0; i < DST_BUFFER_SIZE_T; i++){
        printf("%d ",dst[i]);
    }
    printf("\n");
    return 0;
}
int main() {
    MedianBorderExample();
    return 0;
}
```

运行结果：

```text
result: 0
dst= -1 5 -1 -1 -1 7 5 -1 -1 1 -8 -1 -1 -1 -1 -1
```

## FilterMinBorder

对8位单通道图像应用最小值滤波，支持边界处理。

**函数接口声明如下：**

HmppResult HMPPI_FilterMinBorder_8u_C1R(const uint8_t *pSrc, int srcStep, uint8_t*pDst, int dstStep, HmppiSize dstRoiSize, HmppiSize maskSize, HmppiBorderType borderType, uint8_t borderValue);

滤波核中心位置定义如下：

    x = (maskSize.width - 1) / 2

    y = (maskSize.height - 1) / 2

**参数**

| 参数名      | 描述                                             | 取值范围                                                     | 输入/输出 |
| ----------- | ------------------------------------------------ | ------------------------------------------------------------ | --------- |
| pSrc        | 指向源图像感兴趣区域的指针。                     | 非空                                                         | 输入      |
| srcStep     | 源图像中连续行起点之间的距离（以字节为单位）。   | 正整数                                                     | 输入      |
| pDst        | 指向目标图像感兴趣区域的指针。                   | 非空                                                         | 输出      |
| dstStep     | 目标图像中连续行起点之间的距离（以字节为单位）。 | 正整数                                                     | 输入      |
| dstRoiSize  | 目标图像ROI的大小（以像素为单位）。              | dstRoiSize.width∈(0,INT_MAX]，dstRoiSize.height∈(0,INT_MAX]  | 输入      |
| maskSize    | 滤波核的大小。                                   | maskSize.width∈(0,INT_MAX],  maskSize.height∈(0,INT_MAX]，且为正奇数 | 输入      |
| borderType  | 边界填充类型。CONST 用常量填充，REPL 复制边缘，IN_MEM 读取预留的邻域像素。参见[边界填充说明](../common.md#枚举类型)。                                   | 单一边界类型：HMPPI_BORDER_CONST、HMPPI_BORDER_REPL、HMPPI_BORDER_IN_MEM；<br />混合边界类型：HMPPI_BORDER_REPL、HMPPI_BORDER_CONST、HMPPI_BORDER_MIRROR和HMPPI_BORDER_IN_MEM_TOP、HMPPI_BORDER_IN_MEM_BOTTOM、HMPPI_BORDER_IN_MEM_LEFT、HMPPI_BORDER_IN_MEM_RIGHT进行或运算后的结果。 | 输入      |
| borderValue | 当borderType为HMPPI_BORDER_CONST时使用的常量值。 | 0-255                                                        | 输入      |

**返回值**

- 成功：返回HMPP_STS_NO_ERR。
- 失败：返回错误码。

**错误码**

| 错误码                | 描述                                                         |
| --------------------- | ------------------------------------------------------------ |
| HMPP_STS_NULL_PTR_ERR | pSrc、pDst存在空指针。                                       |
| HMPP_STS_SIZE_ERR     | dstRoiSize 的宽或高不为正，或 srcStep、dstStep 中任一项小于有效行宽（8u 单通道时为 dstRoiSize.width 字节），或 srcStep 小于 maskSize.width。 |
| HMPP_STS_BORDER_ERR   | maskSize 的宽或高不为正，或 borderType 非法。 |

**示例**

```c
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"

void FilterMinExample()
{
    uint8_t src[25] = {3,  12, 99, 108, 22,
                       6,  70,  32,  56, 77,
                       101, 23, 211, 85, 15,
                       1,  171, 18, 190, 165,
                       201, 12, 23, 42,  5};
    uint8_t dst[9] = {0};
    // 每行 5 个像素，下标 6 对应第 2 行第 2 列，周围为 3×3 邻域留出一圈数据。
    uint8_t* srcStart = &src[6];
    HmppiSize dstRoiSize = {3, 3};
    HmppiSize maskSize = {3, 3};
    HmppiBorderType borderType = HMPPI_BORDER_REPL | HMPPI_BORDER_IN_MEM_BOTTOM | HMPPI_BORDER_IN_MEM_RIGHT; 
    uint8_t borderValue = 0;

    HmppResult res = HMPPI_FilterMinBorder_8u_C1R(srcStart, 5, dst, 3, dstRoiSize, maskSize, borderType, borderValue);

    printf("result = %d\n", res);
    printf("dst = \n");

    for (int i = 0; i < 3; ++i) {
        for (int j = 0; j < 3; ++j) {
            printf("%3u ", dst[i * 3 + j]);
        }
        printf("\n");
    }
}

int main()
{
    FilterMinExample();
    return 0;
}
```

运行结果：

```text
result = 0
dst = 
 23  23  15 
 18  18  15 
 12  12   5
```

## FilterSobelBorder

将 Sobel 滤波器应用于源图像 pSrc，结果写入 pDst。边界像素按 borderType 指定的方式填充。使用常量填充时，填充值为 borderValue。

maskSize 指定掩码大小，锚点位于掩码中心。以下矩阵按源图像从上到下、从左到右的顺序列出各像素的权重。

**3×3 掩码（HmppMskSize3x3）**

```text
FilterSobelHorizBorder    FilterSobelNegVertBorder
-1 -2 -1                  -1  0  1
 0  0  0                  -2  0  2
 1  2  1                  -1  0  1
```

**5×5 掩码（HmppMskSize5x5）**

```text
FilterSobelHorizBorder    FilterSobelNegVertBorder
-1 -4  -6 -4 -1           -1  -2  0   2  1
-2 -8 -12 -8 -2           -4  -8  0   8  4
 0  0   0  0  0           -6 -12  0  12  6
 2  8  12  8  2           -4  -8  0   8  4
 1  4   6  4  1           -1  -2  0   2  1
```

函数声明如下：

HmppResult HMPPI\_FilterSobelHorizBorder\_32f\_C1R\(const float\* pSrc, int srcStep, float\* pDst, int dstStep, HmppiSize roi, HmppiMaskSize maskSize, HmppiBorderType borderType, float borderValue\);

HmppResult HMPPI\_FilterSobelNegVertBorder\_32f\_C1R\(const float\* pSrc, int srcStep, float\* pDst, int dstStep, HmppiSize roi, HmppiMaskSize maskSize, HmppiBorderType borderType, float borderValue\);

**参数**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|pSrc|指向源向量的指针。|非空|输入|
|srcStep|源图像中连续行起点之间的距离（以字节为单位）。|(0, INT_MAX]|输入|
|pDst|指向目的向量的指针。|非空|输出|
|dstStep|目标图像中连续行的起点之间的距离（以字节为单位）。|(0, INT_MAX]|输入|
|roi|源和目标图像感兴趣区域的大小（以像素为单位）。|roi.width∈(0, INT_MAX]，roi.height∈(0, INT_MAX]|输入|
|maskSize|预定义掩码。|HmppMskSize3x3或HmppMskSize5x5|输入|
|borderType|边界填充方式。|HMPPI_BORDER_CONST 使用常量填充，HMPPI_BORDER_REPL 复制边缘像素，HMPPI_BORDER_MIRROR 使用镜像延拓。|输入|
|borderValue|指定常量边框像素的常量值，仅当borderType = HMPPI_BORDER_CONST时有意义。|数据类型范围内的值|输入|

**返回值**

- 成功：返回HMPP\_STS\_NO\_ERR。
- 失败：返回错误码。

**错误码**

|错误码|描述|
|--|--|
|HMPP_STS_NULL_PTR_ERR|pSrc、pDst的入参中存在空指针。|
|HMPP_STS_SIZE_ERR|roi.width、roi.height的入参中存在值小于等于0。|
|HMPP_STS_STEP_ERR|srcStep、dstStep小于等于0。|
|HMPP_STS_ROI_ERR|roiSize.width * 数据类型所占字节数 > 步长。|
|HMPP_STS_NOT_EVEN_STEP_ERR|srcStep、dstStep不能被src、dst所属数据类型的字节长度整除。|
|HMPP_STS_BAD_ARG_ERR|不支持的borderType类型值或者不支持的maskSize值。|

**示例**

```c
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"
#define SRC_BUFFER_SIZE_T 28
#define DST_BUFFER_SIZE_T 16
int SobelBorderExample()
{
    // 输入数组有 28 个元素，2×4 的 ROI 使用前 8 个。输出数组的其余 8 个元素保留初始值 0。
    HmppiSize roi = { 2, 4 };
    const float src[SRC_BUFFER_SIZE_T] = { 9.8375815e-16, 4.5484828e-16, 1.4972698e-14, -1.3397389e+25, 1.9061152e+27, -8.8007769e+17, -217025.86, -6.2768196e+14, 4.4335606e+33, 1.0258707e-13, -9.3150633e-11, -5192.7163, 2.536292e+25, 6.0832354e+15, 8.5712402e+29, -0.15451884, -0.2848247, -2.1714717e+10, 2.7212473e+17, -1.3591454e-22, 7.6473188e+21, -2.2729285e-30, 1129877.1, -1.0089557e-05, -1.1054221e+21, -3.8945858e-19, -6.8345717e-34, 60685416};
    float dst[DST_BUFFER_SIZE_T] = {0};
    int32_t srcStep = roi.width * sizeof(float);
    int32_t dstStep = roi.width * sizeof(float);
    HmppiMaskSize mskSize = HmppMskSize3x3; 
    HmppResult result = HMPPI_FilterSobelHorizBorder_32f_C1R(src, srcStep, dst, dstStep, roi, mskSize, HMPPI_BORDER_CONST, 0);
    if (result != HMPP_STS_NO_ERR) {
        printf("result error: %d\n", result);
    } else {
        printf("result: %d\n", (int)result);
    }
    printf("dst= ");
    for(int32_t i = 0; i < DST_BUFFER_SIZE_T; i++){
        printf("%e ",dst[i]);
    }
    printf("\n");
    return 0;
}
int main() {
    SobelBorderExample();
    return 0;
}
```

运行结果：

```text
result: 0
dst= -1.339739e+25 -2.679478e+25 3.812230e+27 1.906115e+27 1.339739e+25 2.679478e+25 -3.812230e+27 -1.906115e+27 0.000000e+00 0.000000e+00 0.000000e+00 0.000000e+00 0.000000e+00 0.000000e+00 0.000000e+00 0.000000e+00
```

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-12-30 | 第一次正式发布。 |
