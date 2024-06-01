# 原则

- 意图（做什么）与实现（怎么做）分开
- 函数的实现只有一行也没关系
- 名字代表函数的意图，即使名字比函数实现还长也没关系
- 如果需要通过一句注释来解释一段代码的用途，这时候就可以提炼函数
- 如今的编译器优化能力很强，不用过早担心性能问题
- 优先嵌套函数
- 相同逻辑被多次调用

# 无局部变量

```diff
export const noLocalVariables = () => {
  const name = "reiner";

+  print();
+  printName();

+  function print() {
    console.log("test");
+  }

+  function printName() {
    console.log(name);
+  }
};
```

# 有局部变量

目标函数与源函数同级

只是读取局部变量

```diff
export const withLocalVariables = () => {
  const name = "reiner";
-  console.log(name);
+  printName(name);
};

+ const printName = (name) => {
+  console.log(name);
+ };
```

局部变量是数据结构（数组、对象）同时对其修改

```diff
export const withLocalVariables = () => {
  const data = {
    name: "test",
  };

-  data.name = "test1";
+  changeDataName(data);

  return data;
};

+ const changeDataName = (data) => {
+   data.name = "test1";
+ };
```

# 对局部变量再赋值

```diff
export const changeLocalVariables = () => {
-  let count = 0
-  count++
+  const count = changeCount();

  console.log(count);

  return count;
};

+ const changeCount = () => {
+   let result = 0;
+   result++;
+   return result;
+ };
```