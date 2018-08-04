Lambda: In programming languages such as Lisp, Python and Ruby lambda is an operator used to denote `anonymous functions`(匿名函数) or `closures`(闭包), following the usage of lambda calculus.

## Lambda的优点
* 支持参数是一个函数，返回值也是一个函数（`Java 8` 之前参数是`数据类型`或者是`对象的引用`，返回值也是数据类型或者是对象引用）
* 表达式可以使代码变的更加简洁紧凑

## Lambda表达式的作用
* Lambda表达式为Java添加了缺失的函数式编程特性，使我们能将函数作为一等公民看待
* 在将函数作为一等公民的语言中，Lambda表达式的类型是函数。但在Java中，Lambda表达式是对象，他们必须依附于一类特别的对象类型——函数式接口(functional interface)

## Lambda表达式基本结构：
```java
(param1,param2,param3,…)-> {
    // do someting
}
```

> 参考  
[Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)