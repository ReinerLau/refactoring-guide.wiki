# 示例

```diff
export const printOwing = () => {
  printBanner();
  let outstanding = calculateOutstanding();
+  printDetails(outstanding);

+  function printDetails(outstanding) {
    console.log(`name: ${invoice.customer}`);
    console.log(`amount: ${outstanding}`);
+  }
};

const invoice = {
  customer: "test",
};

const printBanner = () => {};

const calculateOutstanding = () => 0;
```

# 原则

- 意图（做什么）与实现（怎么做）分开
- 函数的实现只有一行也没关系
- 名字代表函数的意图，即使名字比函数实现还长也没关系
- 如果需要通过一句注释来解释一段代码的用途，这时候就可以提炼函数
- 如今的编译器优化能力很强，不用过早担心性能问题
- 优先嵌套函数