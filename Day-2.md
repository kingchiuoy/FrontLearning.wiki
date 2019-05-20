## 什么是CSS CSS是如何工作的
1. CSS即是层叠样式表
2. 当浏览器显示文档时，它必须将文档的内容与其样式信息结合。
3. 浏览器分两个阶段处理文档：
- 浏览器将HTML和CSS转化成**DOM（文档对象模型）**。DOM在内存中就表示成文档，此时它已经将内容和样式结合在一起。
- 浏览器显示的是DOM的内容。
![处理文档图片](https://wx3.sinaimg.cn/mw690/006SaJdKgy1g385npbzbbj30j307qq3c.jpg)

4. 应用CSS的三种方法
    - 外部样式表
    - 内部样式表
    - 内联样式 `<h1 style="color: blue;">`

---
## CSS的基本语法
1. 属性：值

---
## CSS选择器
- 简单标签选择器 `p {color:red;}`
- id选择器 `#id {color:red;}`
- 类选择器 `.class {color: red;}`
- 属性选择器 `[shuxing] {text-decoration: line-through;}`