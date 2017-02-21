**Welcome to the Swift wiki!** 没有不好的程序，只有不合适的应用场景

[https://swift.org](https://swift.org)
[http://wiki.jikexueyuan.com/project/swift](http://wiki.jikexueyuan.com/project/swift)

* Swift语言于2014/06于WWDC大会上公开
* Swift是一门强类型语言
* 变量与常量var&let
* 初始值 或 类型

        var str = "Hello, World" // 类型推断
        var str:String = "Hello, World" // 显示类型与赋值本身类型要一致
        2.8 为类型值（即字面量）

* Foundation基础类型：String&&Character,Int,Double&&Float,Bool,

        String //
        ==, += 

* 值类型和引用类型 `在Swift中大多数是值类型 !?`
* 可选optional 即泛型<T> , nil为Swift中的关键字


        var val:Int? 或 var val:Optional<Int> // 可选变量不会返回任何东西！
        var val:Int? = nil // 可选变量或常量默认会初始化为nil

        var tableView:UITableView? // 声明一个可选变量 默认为nil
        self.tableView = UITableView(UITableViewCell.self,forCellReuseIdentify:"cell")
        self.tableView?.delegate = self // ?修饰表明tableView可能为空
        self.tableView!.dataSource = self // !修饰表明此时确定tableView已定存在

        ?和! 主要给编译器使用

* 字符串插值 `var val:Int?; println("value is \(val)")`
* 隐式解析! `var str:String! = "Hello, World"`
* ??操作符 等同于?:构成的表达式

* 元组 

      let (appType,appName) = ("game","2048") 
      let myProject = (one:"game",two:2048); myProject.one 或myProject.0

* typealias关键字 `如 typealias A = B`

* 强制类型转换 ` 如 Int(12.4) `

* 断言assert()函数 ` assert(a < 0, "出错了...") `

* 运算符
  
   ` a !==  b // a和b 是否引用同一个对象 `
   ` 区间运算符 ...  如 for idx in 0...5 {}`

* 数组 ` var list = [String]() 或 Array<String>()`
* 字典 `var dic = Dictionary<String,Int>()`
* struct,enum,class
* 函数参数，返回值
[http://wiki.jikexueyuan.com/project/swift/chapter2/06_Functions.html](http://wiki.jikexueyuan.com/project/swift/chapter2/06_Functions.html)
[https://developer.apple.com/library/content/documentation/Swift/Conceptual/Swift_Programming_Language/Declarations.html#//apple_ref/doc/uid/TP40014097-CH34-ID545](https://developer.apple.com/library/content/documentation/Swift/Conceptual/Swift_Programming_Language/Declarations.html#//apple_ref/doc/uid/TP40014097-CH34-ID545)

        func someFunction(argumentLabel parameterName: Int) -> String {
           // 在函数体内，parameterName 代表参数值
        }
        
        // 省略外部参数（参数标签）
        func someFunction(_ parameterName: Int) -> String {
           // 在函数体内，parameterName 代表参数值
        }

        // 默认参数值
        func someFunction(parameterWithoutDefault: Int, parameterWithDefault: Int = 12) {
             // 如果你在调用时候不传第二个参数，parameterWithDefault 会值为 12 传入到函数体中。
         }
       
        // inout关键字 即’参数引用‘？ 
        func someFunction(argumentLabel parameterName: inout Int) -> String {
           // 在函数体内，parameterName 代表参数值
        }
        var value = 3
        someFunction(argumentLabel &value)

          

        // 返回值可选
         func someFunction(_ parameterName: Int) -> String？ {
           // 在函数体内，parameterName 代表参数值
        }

* 函数类型

        // 函数类型 作为变量类型
        var mathFunction: (Int, Int) -> Int
        // 函数类型 作为形参
        func printMathResult(_ mathFunction: (Int, Int) -> Int, _ a: Int, _ b: Int) {
            print("Result: \(mathFunction(a, b))")
        }
        // 函数类型 作为返回值
        func chooseStepFunction(backward: Bool) -> (Int) -> Int {
             return backward ? stepBackward : stepForward
        }
* 闭包 && 内联闭包 &&尾随闭包 [http://wiki.jikexueyuan.com/project/swift/chapter2/07_Closures.html](http://wiki.jikexueyuan.com/project/swift/chapter2/07_Closures.html)

        // 闭包表达式语法有如下的一般形式
        { (parameters) -> returnType in
          statements
        }

* lazy关键字

        // 懒加载
        lazy var importer = DataImporter()

* 类继承 [http://wiki.jikexueyuan.com/project/swift/chapter2/13_Inheritance.html](http://wiki.jikexueyuan.com/project/swift/chapter2/13_Inheritance.html)