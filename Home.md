**Welcome to the Swift wiki!** 没有不好的程序，只有不合适的应用场景

* Swift语言于2014/06于WWDC大会上公开
* Swift是一门强类型语言
* 变量与常量var&let
* 初始值 或 类型

  ` var str = "Hello, World" // 类型推断`

  `var str:String = "Hello, World" // 显示类型与赋值本身类型要一致`

  `2.8 为类型值（即字面量）`

* Foundation基础类型：String&&Character,Int,Double&&Float,Bool,
* 值类型和引用类型 `在Swift中大多数是值类型 !?`
* 可选optional 即泛型<T> , nil为Swift中的关键字

`var val:Int? 或 var val:Optional<Int> // 可选变量不会返回任何东西！`
`var val:Int? = nil // 可选变量或常量默认会初始化为nil`

* 字符串插值 `var val:Int?; println("value is \(val)")`
* 隐式解析! `var str:String! = "Hello, World"`
* ??操作符 等同于?:构成的表达式

* 元组 

` let (appType,appName) = ("game","2048") `
` let myProject = (one:"game",two:2048); myProject.one 或myProject.0`