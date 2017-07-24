Welcome to the es6tutorial wiki!

## es6阅读笔记

### [Iterator 和 for...of 循环](https://github.com/liuyanhongwl/es6tutorial/blob/gh-pages/docs/iterator.md)

并不是所有类似数组的对象都具有 Iterator 接口。

- 对于普通的对象，for...of结构不能直接使用，会报错，必须部署了 Iterator 接口后才能使用。
- 扩展运算符（`注意是[...]`）也会调用默认的 Iterator 接口。 
- 对象的扩展运算符（`注意是{...}`）用于取出参数对象的所有可遍历属性，拷贝到当前对象之中。

- 除了for...of循环以外，扩展运算符（[...]）、解构赋值（[x,y]）和Array.from方法内部调用的，都是遍历器接口。这意味着，它们都可以将 Generator 函数返回的 Iterator 对象，作为参数。
- 实际上，任何数据结构只要有 Iterator 接口，就可以被yield*遍历。


### [Generator 函数的语法](https://github.com/liuyanhongwl/es6tutorial/blob/gh-pages/docs/generator.md)

- Generator 函数总是返回一个遍历器，ES6 规定这个遍历器是 Generator 函数的实例，也继承了 Generator 函数的prototype对象上的方法。
- 但是，如果把g当作普通的构造函数，并不会生效，因为g返回的总是遍历器对象，而不是this对象。

