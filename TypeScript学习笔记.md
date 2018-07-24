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
*   Any类型，> <有时候，我们会想要为那些在编程阶段还不清楚类型的变量指定一个类型。 这些值可能来自于动态的内容，比如来自用户输入或第三方代码库。 这种情况下，我们不希望类型检查器对这些值进行检查而是直接让它们通过编译阶段的检查。 那么我们可以使用 any类型来标记这些变量>
`let notSure: any = 4; notSure = 'maybe a string instead' notSure = false; // 正确`
* Void类型；表示没有任何类型，当一个函数没有返回值的时候，其返回值类型为void
`function warnUser(): void {
   alert('This is my warning message');
}`
声明一个void类型的变量没有什么大用，因为你只能为他赋予undefined和null:`let unusable: void = undefined;`
* Null和Undefined;默认情况下null和undefined是所有类型的子类型。--strictNullChecks标记
* Never类型表示的是那些永不存在的值得类型。列如，never类型是那些总是会抛出异常或根本就不会返回值的函数表达式或箭头函数表达式的返回值类型；变量也可能是never类型，当它们被永不为真的类型保护所约束时。never类型是任何类型的子类型，也可以赋值给任何类型；然而没有类型是never的子类型或可以赋值给never类型（除了never本身之外）。即使any也不可以赋值给never。
* 类型断言；相当于类型转换，但不进行特殊的数据检查和解构；有两种形式的写法：
`let someValue: any = 'this is a string'; 
let strLength: number = (<string>someValue).length; 
let strLength: number = (someValue as string).length;`
在TypeScript里使用JSX时，只有 as语法断言是被允许的。