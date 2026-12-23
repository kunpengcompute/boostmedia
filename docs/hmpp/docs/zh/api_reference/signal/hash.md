# 聚合与哈希

本页介绍如何对向量计算哈希值、组合哈希结果，以及求最大值、最小值、均值和总和。聚合时需区分有效元素和空值标记。

[返回模块目录](index.md) | [返回HMPP API参考](../../api_reference.md)

## 函数说明

需要将一组有效值汇总为最大值、最小值、和或均值时，使用聚合函数。需要根据输入产生哈希值或合并多个字段的哈希结果时，使用 Hash 或 CombineHash。除基本数据类型外，这些函数还会用到以下两种类型。

- varchar

    ```c
    typedef uint8_t varchar;
    ```

    即字符类型，varchar\*表示字符串。

    多个字符串可连续存储在同一个 varchar 数组中。处理 len 个字符串时，offset 至少包含 len + 1 个字节偏移量。第 i 个字符串从 offset[i] 开始，到 offset[i + 1] 之前结束。例如，`wearegoodfriend` 对应 `we`、`are`、`good`、`friend` 四个字符串，传入 `len = 4` 和 `offset[5] = {0, 2, 5, 9, 15}`。最后一个偏移量 15 标记数据的结束位置。

- HmppDecimal128

    ```c
    typedef struct {
        uint64_t low;
        int64_t high;
    } HmppDecimal128;
    ```

    即128位整型数，用两个64位整型数分别表示其低位和高位。high的最高位是符号位，其余127位构成绝对值。

## CombineHash

把两个等长向量中相同位置的哈希值依次合并。输出向量与输入等长，可用于按多个字段组合哈希结果。

函数接口声明如下：

HmppResult HMPPS\_CombineHash\(const int64\_t \*src1, const int64\_t \*src2, int32\_t len, int64\_t \*dst\);

**参数**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|src1|指向第一个待合并的哈希向量。|非空，至少含 len 个 int64_t 元素|输入|
|src2|指向第二个待合并的哈希向量。|非空，至少含 len 个 int64_t 元素|输入|
|len|向量长度。|(0,INT_MAX]|输入|
|dst|指向结果的指针。|非空|输出|

**返回值**

- 成功：返回HMPP\_STS\_NO\_ERR。
- 失败：返回错误码。

**错误码**

|错误码|描述|
|--|--|
|HMPP_STS_NULL_PTR_ERR|src1、src2、dst这几个入参中存在空指针。|
|HMPP_STS_SIZE_ERR|len小于或等于0。|

**示例**

```c
// 逐项合并两个等长哈希向量，输出 64 位结果。
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"
#include <inttypes.h>
#define BUFFER_SIZE_T 10

int main(void)
{
    int64_t src1[BUFFER_SIZE_T] = {3, 6, 2, 8, 3, 15, 56, 31, 1, 23};
    int64_t dst[BUFFER_SIZE_T] = {0};
    int64_t src2[BUFFER_SIZE_T] = {33, 612, 224, 80, 3234, 150, 562, 311, 11, 232};
    HmppResult result = HMPPS_CombineHash(src1, src2, BUFFER_SIZE_T, dst);
    printf("result = %d\n", result);
    if (result != HMPP_STS_NO_ERR) {
        return 0;
    }
    for (int i = 0; i < BUFFER_SIZE_T; i++) {
        printf("%" PRId64 ", ", dst[i]);
    }
    printf("\n");
}
```

运行结果：

```text
result = 0
126, 798, 286, 328, 3327, 615, 2298, 1272, 42, 945,
```

## Hash

逐元素计算输入数据的哈希值。按输入类型选择接口，并用 nullAddr 指示哪些位置为空值。

函数接口声明如下：

HmppResult HMPPS\_Hash\_16s\(const int16\_t \*src, int32\_t len, const int8\_t \*nullAddr, int64\_t \*dst\);

HmppResult HMPPS\_Hash\_32s\(const int32\_t \*src, int32\_t len, const int8\_t \*nullAddr, int64\_t \*dst\);

HmppResult HMPPS\_Hash\_64s\(const int64\_t \*src, int32\_t len, const int8\_t \*nullAddr, int64\_t \*dst\);

HmppResult HMPPS\_Hash\_64f\(const double \*src, int32\_t len, const int8\_t \*nullAddr, int64\_t \*dst\);

HmppResult HMPPS\_Hash\_bool\(const bool \*src, int32\_t len, const int8\_t \*nullAddr, int64\_t \*dst\);

HmppResult HMPPS\_Hash\_decimal64\(const int64\_t \*src, int32\_t len, const int8\_t \*nullAddr, int64\_t \*dst\);

HmppResult HMPPS\_Hash\_decimal128\(const HmppDecimal128 \*src, int32\_t len, const int8\_t \*nullAddr, int64\_t \*dst\);

HmppResult HMPPS\_Hash\_varchar\(const varchar \*src, const int32\_t \*offset, int32\_t len, const int8\_t \*nullAddr, int64\_t \*dst\);

**参数**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|src|指向源向量的指针。|非空|输入|
|offset|仅 varchar 接口使用。相邻偏移量之差为对应字符串的字节数。|非空，至少含 len + 1 个非负、非递减的偏移量，末项不得超过数据区的字节数|输入|
|len|向量长度。|(0,INT_MAX]|输入|
|nullAddr|指向空地址的指针。若nullAddr为空指针，表示src向量中所有元素都参与计算。否则，当nullAddr[i]=0时，src[i]参与计算（i表示索引）。|无要求，可以为空|输入|
|dst|指向结果的指针。|非空|输出|

**返回值**

- 成功：返回HMPP\_STS\_NO\_ERR。
- 失败：返回错误码。

**错误码**

|错误码|描述|
|--|--|
|HMPP_STS_NULL_PTR_ERR|src、offset、dst这几个入参中存在空指针。|
|HMPP_STS_SIZE_ERR|len小于或等于0。|

**示例**

```c
// 用 nullAddr 标记空值位置，对输入逐项计算哈希值。
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"
#include <inttypes.h>
#define BUFFER_SIZE_T 10

int main(void)
{
    int64_t src[BUFFER_SIZE_T] = {3, 6, 2, 8, 3, 15, 56, 31, 1, 23};
    int64_t dst[BUFFER_SIZE_T] = {0};
    int8_t nullAddr[BUFFER_SIZE_T] = {0, 0, 1, 1, 0, 1, 0, 0, 0, 0};
    HmppResult result = HMPPS_Hash_64s(src, BUFFER_SIZE_T, nullAddr, dst);
    printf("result = %d\n", result);
    if (result != HMPP_STS_NO_ERR) {
        return 0;
    }
    for (int i = 0; i < BUFFER_SIZE_T; i++) {
        printf("%" PRId64 ", ", dst[i]);
    }
    printf("\n");
}
```

运行结果：

```text
result = 0
-7676864684827762435, -3953014584580830079, 0, 0, -7676864684827762435, 0, -7659764009281020208, 6939997384241279077, 9155312661752487122, -9168298832016744519,
```

输出说明：按输入顺序打印 64 位哈希值。示例将目标数组初始化为 0，并用 nullAddr 标记空值位置。

## Max

在非空元素中查找最大值。字符串接口还需提供每个子字符串的偏移量。

函数接口声明如下：

HmppResult HMPPS\_AggMax\_bool\(const bool \*src, int32\_t len, int8\_t \*nullAddr, bool \*max\);

HmppResult HMPPS\_AggMax\_varchar\(const varchar \*src, const int32\_t \*offset, int32\_t len, varchar \*max, int32\_t \*maxLen\);

HmppResult HMPPS\_AggMax\_16s\(const int16\_t \*src, int32\_t len, int8\_t \*nullAddr, int16\_t \*max\);

HmppResult HMPPS\_AggMax\_32s\(const int32\_t \*src, int32\_t len, int8\_t \*nullAddr, int32\_t \*max\);

HmppResult HMPPS\_AggMax\_64s\(const int64\_t \*src, int32\_t len, int8\_t \*nullAddr, int64\_t \*max\);

HmppResult HMPPS\_AggMax\_64f\(const double \*src, int32\_t len, int8\_t \*nullAddr, double \*max\);

HmppResult HMPPS\_AggMax\_decimal128\(const HmppDecimal128 \*src, int32\_t len, int8\_t \*nullAddr, HmppDecimal128 \*max\);

**参数**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|src|指向源向量的指针。|非空|输入|
|len|向量长度。|(0,INT_MAX]|输入|
|nullAddr|指向空地址的指针。若nullAddr为空指针，表示src向量中所有元素都参与计算。否则，当nullAddr[i]=0时，src[i]参与计算（i表示索引）。|无要求，可以为空|输入|
|offset|仅 varchar 接口使用。相邻偏移量之差为对应字符串的字节数。|非空，至少含 len + 1 个非负、非递减的偏移量，末项不得超过数据区的字节数|输入|
|max|指向结果的指针。|非空|输出|
|maxLen|指向结果字符串长度的指针。|非空|输出|

>![](../../public_sys-resources/icon-note.gif) **说明：** 
>使用HMPPS\_AggMax\_varchar函数时，用户需要给max分配足够大的内存，否则可能导致段错误。建议给max分配与src指向的缓冲区同样大小的内存。

**返回值**

- 成功：返回HMPP\_STS\_NO\_ERR。
- 失败：返回错误码。

**错误码**

|错误码|描述|
|--|--|
|HMPP_STS_NULL_PTR_ERR|src、max、maxLen、offset这几个入参中存在空指针。|
|HMPP_STS_SIZE_ERR|len小于或等于0。|

**示例**

```c
// 跳过 nullAddr 标记的空值，输出其余元素的最大值。
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"
#include <inttypes.h>
#define BUFFER_SIZE_T 10

int main(void)
{
    int64_t src[BUFFER_SIZE_T] = {3, 6, 2, 8, 3, 15, 56, 31, 1, 23};
    int8_t nullAddr[BUFFER_SIZE_T] = {0, 1, 0, 0, 0, 0, 1, 0, 0, 0};
    int64_t max;
    HmppResult result = HMPPS_AggMax_64s(src, BUFFER_SIZE_T, nullAddr, &max);
    printf("result = %d  ", result);
    if (result != HMPP_STS_NO_ERR) {
        return 0;
    }
    printf("max = %" PRId64 "\n", max);
    return 0;
}

```

运行结果：

```text
result = 0  max = 31
```

## Mean

对有效元素求和并计数。有效元素个数大于零且未溢出时，可用总和除以计数得到均值。

函数接口声明如下：

HmppResult HMPPS\_AggMean\_16s\(const int16\_t \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, double \*sum, int64\_t \*count\);

HmppResult HMPPS\_AggMean\_32s\(const int32\_t \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, double \*sum, int64\_t \*count\);

HmppResult HMPPS\_AggMean\_64s\(const int64\_t \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, double \*sum, int64\_t \*count\);

HmppResult HMPPS\_AggMean\_64f\(const double \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, double \*sum, int64\_t \*count\);

HmppResult HMPPS\_AggMean\_decimal64\(const int64\_t \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, HmppDecimal128 \*sum, int64\_t \*count\);

HmppResult HMPPS\_AggMean\_decimal128\(const HmppDecimal128 \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, HmppDecimal128 \*sum, int64\_t \*count\);

**参数**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|src|指向源向量的指针。|非空|输入|
|len|向量长度。|(0,INT_MAX]|输入|
|nullAddr|指向空地址的指针。若nullAddr为空指针，表示src向量中所有元素都参与计算。否则，当nullAddr[i]=0时，src[i]参与计算（i表示索引）。|无要求，可以为空|输入|
|overflow|接收溢出标志。true 表示发生溢出，false 表示未溢出。|非空|输出|
|sum|指向求和结果的指针。|非空|输出|
|count|指向个数结果的指针。统计有效计算元素个数，最终的平均值为sum/count。|非空|输出|

**返回值**

- 成功：返回HMPP\_STS\_NO\_ERR。
- 失败：返回错误码。

**错误码**

|错误码|描述|
|--|--|
|HMPP_STS_NULL_PTR_ERR|src、sum、count、overflow这几个入参中存在空指针。|
|HMPP_STS_SIZE_ERR|len小于或等于0。|

**示例**

```c
// 排除空值，输出累加和、有效元素数和溢出标志。
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"
#include <inttypes.h>
#define BUFFER_SIZE_T 10

int main()
{
    int64_t src[BUFFER_SIZE_T] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    int8_t nullAddr[BUFFER_SIZE_T] = {0, 0, 1, 1, 0, 1, 0, 0, 0, 0};
    double sum;
    int64_t count;
    bool overflow;
    HmppResult result = HMPPS_AggMean_64s(src, BUFFER_SIZE_T, nullAddr, &overflow, &sum, &count);
    printf("result = %d  ", result);
    if (result != HMPP_STS_NO_ERR) {
        return 0;
    }
    printf("sum = %lf, count = %" PRId64 ", overflow = %d\n", sum, count, overflow);
}

```

运行结果：

```text
result = 0  sum = 42.000000, count = 7, overflow = 0
```

## Min

在非空元素中查找最小值。字符串接口还需提供每个子字符串的偏移量。

函数接口声明如下：

HmppResult HMPPS\_AggMin\_bool\(const bool \*src, int32\_t len, int8\_t \*nullAddr, bool \*min\);

HmppResult HMPPS\_AggMin\_varchar\(const varchar \*src, const int32\_t \*offset, int32\_t len, varchar \*min, int32\_t \*minLen\);

HmppResult HMPPS\_AggMin\_16s\(const int16\_t \*src, int32\_t len, int8\_t \*nullAddr, int16\_t \*min\);

HmppResult HMPPS\_AggMin\_32s\(const int32\_t \*src, int32\_t len, int8\_t \*nullAddr, int32\_t \*min\);

HmppResult HMPPS\_AggMin\_64s\(const int64\_t \*src, int32\_t len, int8\_t \*nullAddr, int64\_t \*min\);

HmppResult HMPPS\_AggMin\_64f\(const double \*src, int32\_t len, int8\_t \*nullAddr, double \*min\);

HmppResult HMPPS\_AggMin\_decimal128\(const HmppDecimal128 \*src, int32\_t len, int8\_t \*nullAddr, HmppDecimal128 \*min\);

**参数**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|src|指向源向量的指针。|非空|输入|
|len|向量长度。|(0,INT_MAX]|输入|
|nullAddr|指向空地址的指针。若nullAddr为空指针，表示src向量中所有元素都参与计算。否则，当nullAddr[i]=0时，src[i]参与计算（i表示索引）。|无要求，可以为空|输入|
|offset|仅 varchar 接口使用。相邻偏移量之差为对应字符串的字节数。|非空，至少含 len + 1 个非负、非递减的偏移量，末项不得超过数据区的字节数|输入|
|min|指向结果的指针。|非空|输出|
|minLen|指向结果字符串长度的指针。|非空|输出|

>![](../../public_sys-resources/icon-note.gif) **说明：** 
>使用HMPPS\_AggMin\_varchar函数时，用户需要给min分配足够大的内存，否则可能导致段错误。建议给min分配与src指向的缓冲区同样大小的内存。

**返回值**

- 成功：返回HMPP\_STS\_NO\_ERR。
- 失败：返回错误码。

**错误码**

|错误码|描述|
|--|--|
|HMPP_STS_NULL_PTR_ERR|src、min、minLen、offset这几个入参中存在空指针。|
|HMPP_STS_SIZE_ERR|len小于或等于0。|

**示例**

```c
// 跳过 nullAddr 标记的空值，输出其余元素的最小值。
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"
#include <inttypes.h>
#define BUFFER_SIZE_T 10

int main(void)
{
    int64_t src[BUFFER_SIZE_T] = {3, 6, 2, 8, 3, 15, 56, 31, 1, 23};
    int8_t nullAddr[BUFFER_SIZE_T] = {0, 0, 0, 0, 0, 0, 0, 0, 1, 23};
    int64_t min;
    HmppResult result = HMPPS_AggMin_64s(src, BUFFER_SIZE_T, nullAddr, &min);
    printf("result = %d  ", result);
    if (result != HMPP_STS_NO_ERR) {
        return 0;
    }
    printf("min = %" PRId64 "\n", min);
}
```

运行结果：

```text
result = 0  min = 2
```

## Sum

累加非空元素并返回总和。读取结果前请检查状态码和溢出标志。

函数接口声明如下：

HmppResult HMPPS\_AggSum\_16s\(const int16\_t \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, int64\_t \*sum\);

HmppResult HMPPS\_AggSum\_32s\(const int32\_t \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, int64\_t \*sum\);

HmppResult HMPPS\_AggSum\_64s\(const int64\_t \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, int64\_t \*sum\);

HmppResult HMPPS\_AggSum\_64f\(const double \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, double \*sum\);

HmppResult HMPPS\_AggSum\_decimal64\(const int64\_t \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, HmppDecimal128 \*sum\);

HmppResult HMPPS\_AggSum\_decimal128\(const HmppDecimal128 \*src, int32\_t len, int8\_t \*nullAddr, bool \*overflow, HmppDecimal128 \*sum\);

**参数**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|src|指向源向量的指针。|非空|输入|
|len|向量长度。|(0,INT_MAX]|输入|
|nullAddr|指向空地址的指针。若nullAddr为空指针，表示src向量中所有元素都参与计算。否则，当nullAddr[i]=0时，src[i]参与计算（i表示索引）。|无要求，可以为空|输入|
|overflow|接收溢出标志。true 表示发生溢出，false 表示未溢出。|非空|输出|
|sum|指向求和结果的指针。|非空|输出|

**返回值**

- 成功：返回HMPP\_STS\_NO\_ERR。
- 失败：返回错误码。

**错误码**

|错误码|描述|
|--|--|
|HMPP_STS_NULL_PTR_ERR|src、sum、overflow这几个入参中存在空指针。|
|HMPP_STS_SIZE_ERR|len小于或等于0。|

**示例**

```c
// 对非空元素求和，同时读取溢出标志。
#include <stdint.h>
#include <stdio.h>
#include "hmpp.h"
#include <inttypes.h>
#define BUFFER_SIZE_T 10

int main()
{
    int64_t src[BUFFER_SIZE_T] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    int8_t nullAddr[BUFFER_SIZE_T] = {0, 0, 1, 1, 0, 1, 0, 0, 0, 0};
    int64_t sum;
    bool overflow;
    HmppResult result = HMPPS_AggSum_64s(src, BUFFER_SIZE_T, nullAddr, &overflow, &sum);
    printf("result = %d  ", result);
    if (result != HMPP_STS_NO_ERR) {
        return 0;
    }
    printf("sum = %" PRId64 ", overflow = %d\n", sum, overflow);
}
```

运行结果：

```text
result = 0  sum = 42, overflow = 0
```

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-12-30 | 第一次正式发布。 |
