# 原则

- 函数实现和函数名一样可以直观看出意图
- 针对已存在的组织不合理的函数，先内联再重构
- 删除多余的中转函数
- 确定该函数不具有多态性

# 注意

- 遇到复杂情况可以每一步先内联一行代码，只要步伐足够小，测试失败后的回退就足够方便且自信

# 示例

```diff
export const inlineFunction = (value) => {
-  return isMoreThanFive(value)
+  return value > 5;
};

- const isMoreThanFive = (value) => {
-   return value > 5;
- };
```