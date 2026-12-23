# HMPP快速入门

本文提供调用HMPP接口函数的示例代码，帮助用户快速使用HMPP函数库。

## 特殊功能使用约束

采样、滤波等功能可能需要配套的初始化和释放操作。请在 [API 参考](api_reference.md) 中查找对应接口，按该节给出的顺序调用。

- 信号库接口请使用HMPPS_Malloc和HMPPS_Free系列函数来申请和释放内存空间，并根据所申请内存空间的数据类型选择对应的接口函数，以此保证HMPP库功能安全性并发挥HMPP库最佳性能。
- 图像库接口对图像宽和高组合不作限制，要求输入的图像存储大小（宽×高×通道数×数据类型大小）不超过INT32_MAX字节数，推荐采用业界通用的图像存储规格，例如1080P。
  计算所需字节数时应使用足够宽的整数类型，并考虑实际行步长。若超出限制，请先缩小输入，或在算法允许时分块处理并保留所需的边界像素。

## 编译方法说明

开始前，请按[软件包安装指南](installation_guide.md#安装依赖库)准备 libboundscheck、鲲鹏数学库（KML）和 HMPP。libboundscheck 提供安全函数，KML 提供相关数学运算。以下命令按默认路径编写，自定义安装请替换路径。

export 命令在当前终端生效。如需在后续 Bash 会话中使用，可将命令写入个人的 `~/.bashrc` 并执行 `source ~/.bashrc`。执行 `printenv LD_LIBRARY_PATH` 检查运行时库搜索路径。头文件路径由编译命令的 `-I` 选项指定。

- （必选）设置HMPP环境变量和添加HMPP编译选项。
    通过以下命令保证HMPP相关的环境变量被正确设置：

    ```shell
    export LD_LIBRARY_PATH=/usr/local/lib/HMPP${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
    ```
    
    添加HMPP头文件、动态库路径相关编译选项：

    ```shell
    -I /usr/local/include/HMPP -L /usr/local/lib/HMPP
    ```

- （必选）通过以下命令保证libboundscheck相关的环境变量被正确设置：

    ```shell
    export LD_LIBRARY_PATH=/usr/local/lib/libboundscheck${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
    ```

    添加libboundscheck头文件、动态库所在路径到编译选项：

    ```shell
    -I /usr/local/include/libboundscheck -L /usr/local/lib/libboundscheck -lboundscheck
    ```

- （可选）如需使用HMPP基础函数，请添加以下编译选项：

    ```shell
    -lHMPP_core
    ```

- （可选）如需使用HMPP信号库、HMPP图像库，通过以下命令保证KML相关的环境变量被正确设置：

    ```shell
    export LD_LIBRARY_PATH=/usr/local/kml/lib/neon:$LD_LIBRARY_PATH
    export LD_LIBRARY_PATH=/usr/local/kml/lib/neon/kblas/nolocking:$LD_LIBRARY_PATH
    export LD_LIBRARY_PATH=/usr/local/kml/lib/neon/kblas/locking:$LD_LIBRARY_PATH
    export LD_LIBRARY_PATH=/usr/local/kml/lib/neon/kspblas/single:$LD_LIBRARY_PATH
    export LD_LIBRARY_PATH=/usr/local/kml/lib/neon/kspblas/multi:$LD_LIBRARY_PATH
    export LD_LIBRARY_PATH=/usr/local/kml/lib:$LD_LIBRARY_PATH
    export LD_LIBRARY_PATH=/usr/local/kml/lib/noarch:$LD_LIBRARY_PATH
    export LD_LIBRARY_PATH=/usr/local/kml/lib/noarch/kvml/single:$LD_LIBRARY_PATH
    export LD_LIBRARY_PATH=/usr/local/kml/lib/noarch/kvml/multi:$LD_LIBRARY_PATH
    ```

    添加KML头文件、动态库所在路径到编译选项：

    ```shell
    -I /usr/local/kml/include -L /usr/local/kml/lib/neon -lkfft -lkfftf -L /usr/local/kml/lib/noarch/kvml/single -lkvml -L /usr/local/kml/lib/noarch/ -lkm -lm -L /usr/local/kml/lib/neon/kblas/locking -lkblas
    ```
    
- （可选）如需使用HMPP信号库，请添加以下编译选项：

    ```shell
    -lHMPP_signal -lHMPP_core -lpthread
    ```

- （可选）如需使用HMPP图像库，请添加以下编译选项：

    ```shell
    -lHMPP_image -lHMPP_core -lm -lHMPP_signal -lpthread
    ```

## 接口调用示例

提供的示例代码引用的HMPP头文件为hmpp.h。

示例调用 `HMPPS_Add_32u`。src1、src2 和 dst 均指向非空的 uint32_t 数组，容量至少为 BUFFER_SIZE_T 个元素。此处长度取正整数 20，前两个数组只读，结果写入 dst。返回 HMPP_STS_NO_ERR 表示成功，失败时释放已申请的内存。

- 创建test.c文件并添加以下代码内容：

    ```c
    #include <stdio.h>
    #include <stdlib.h>
    #include <stdint.h>
    #include "hmpp.h"
    #define BUFFER_SIZE_T 20
    // 向量长度以元素为单位，三个数组均按此长度分配。
    // 将两个含 20 个无符号整数的向量逐元素相加。第 i 个结果应为 2 * i + 1。
    void AddExample()
    {
        uint32_t *src1 = HMPPS_Malloc_32u(BUFFER_SIZE_T);
        uint32_t *src2 = HMPPS_Malloc_32u(BUFFER_SIZE_T);
        uint32_t *dst = HMPPS_Malloc_32u(BUFFER_SIZE_T);
        HmppResult result;
    
        if (src1 == NULL || src2 == NULL || dst == NULL) {
            if (src1 != NULL) {
                HMPPS_Free(src1);
            }
            if (src2 != NULL) {
                HMPPS_Free(src2);
            }
            if (dst != NULL) {
                HMPPS_Free(dst);
            }
            return;
        }
        for (int32_t i = 0; i < BUFFER_SIZE_T; ++i) {
            src1[i] = i;
            src2[i] = i + 1;
        }
        
        // src1 和 src2 是输入数组，dst 接收 BUFFER_SIZE_T 个逐元素相加的结果。
        result = HMPPS_Add_32u(src1, src2, dst, BUFFER_SIZE_T);
        printf("result = %d \n", result);
        if (result != HMPP_STS_NO_ERR) {
            HMPPS_Free(src1);
            HMPPS_Free(src2);
            HMPPS_Free(dst);
            return;
        }
        printf("src1: ");
        for (int32_t i = 0; i < BUFFER_SIZE_T; i++) {
            printf("%2u ", src1[i]);
        }
        printf("\nsrc2: ");
        for (int32_t i = 0; i < BUFFER_SIZE_T; i++) {
            printf("%2u ", src2[i]);
        }
        printf("\ndst : ");
        for (int32_t i = 0; i < BUFFER_SIZE_T; i++) {
            printf("%2u ", dst[i]);
        }
        printf("\n");

        HMPPS_Free(src1);
        HMPPS_Free(src2);
        HMPPS_Free(dst);
    }
    int main(void)
    {
        AddExample();
        return 0;
    }
    ```

- 编译文件。

    ```shell
    gcc test.c -o test -L /usr/local/lib/HMPP -I /usr/local/include/HMPP -lHMPP_signal  -lHMPP_core -lpthread -I /usr/local/include/libboundscheck -L /usr/local/lib/libboundscheck -lboundscheck -I /usr/local/kml/include -L /usr/local/kml/lib/neon -lkfft -lkfftf -L /usr/local/kml/lib/noarch/kvml/single -lkvml -L /usr/local/kml/lib/noarch/ -lkm -lm -L /usr/local/kml/lib/neon/kblas/locking -lkblas
    ```

- 执行文件。

    ```shell
    ./test
    ```

    运行结果如下：

    ```text
    result = 0 
    src1:  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 
    src2:  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 
    dst :  1  3  5  7  9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 
    ```

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-12-30 | 第一次正式发布。 |
