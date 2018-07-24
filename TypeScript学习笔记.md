**# TypeScript学习笔记**

1. TypeScript接口(Interface),用来建立某种代码约定，使得其它开发者在条用某个方法或创建新的类是必须遵循接口所定义的代码约定。

2. TypeScript类型
*    布尔类型和js一样
     `let isData: boolean = false;`
*    数字类型和js一样都是浮点数支持十进制和十六进制，TypeScript还支持二进制和八进制；
    `let num1: number = 6;`
*    字符串支持使用es6的模板字符串；
     `let string1: string = Hello, my name is ${ name }`
*    数组类型
    `let list: number[] = [1, 2, 3];` `let list: Array<number> = [1, 2, 3];`
*    元组类型允许表示一个已知元素数量和类型的数组，各元素的类型不必相同。比如，你可以定义一对值分别为string和number类型的元组。
    `let x: [string, number]; x = ['hello', 10]`，访问越界元素的时候，会使用联合类型替代
    `x[3] = 'world'; // 字符串可以赋值给（string | number）类型`
*    枚举类型是对js标准数据类型的补充；enum
    `enum Color {Red, Green, Blue}; let c: Color = Color.Green;` 
    `enum Color {Red = 1, Green, Blue}; let colorName: string = Color[2]; alert(colorName); // 显示'Green'因为上面代码里它的值是2`
*   Any类型，> 有时候，我们会想要为那些在编程阶段还不清楚类型的变量指定一个类型。 这些值可能来自于动态的内容，比如来自用户输入或第三方代码库。 这种情况下，我们不希望类型检查器对这些值进行检查而是直接让它们通过编译阶段的检查。 那么我们可以使用 any类型来标记这些变量
> 
  