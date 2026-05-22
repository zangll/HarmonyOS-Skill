# InferShapeAndType
---
# InferShapeAndType
#### 函数功能
推导Operator输出的shape和DataType。
关于DataType数据类型的定义，请参见 [DataType](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cannkit-ge-datatype) 。
#### 函数原型
```cpp
graphStatus InferShapeAndType();
```
#### 参数说明
无
#### 返回值
| 类型 | 描述 |
| --- | --- |
| graphStatus | 推导成功，返回GRAPH_SUCCESS，否则，返回GRAPH_FAILED。 |
#### 异常处理
无
#### 约束说明
无