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

那么，有没有办法让 Generator 函数返回一个正常的对象实例，既可以用next方法，又可以获得正常的this？

```
function* F() {
  this.a = 1;
  yield this.b = 2;
  yield this.c = 3;
}
var f = F.call(F.prototype);

f.next();  // Object {value: 2, done: false}
f.next();  // Object {value: 3, done: false}
f.next();  // Object {value: undefined, done: true}

f.a // 1
f.b // 2
f.c // 3
```

`但是上面的情况，会不会影响生成器返回的其他遍历器对象？`


### [Class 的继承](https://github.com/liuyanhongwl/es6tutorial/blob/gh-pages/docs/class-extends.md)

super这个关键字，既可以当作函数使用，也可以当作对象使用。
- super作为函数调用时，代表父类的构造函数。
- super作为对象时，在普通方法中，指向父类的原型对象；在静态方法中，指向父类。

大多数浏览器的 ES5 实现之中，每一个对象都有__proto__属性，指向对应的构造函数的prototype属性。Class 作为构造函数的语法糖，同时有prototype属性和__proto__属性，因此同时存在两条继承链。
- 子类的__proto__属性，表示构造函数的继承，总是指向父类。
- 子类prototype属性的__proto__属性，表示方法的继承，总是指向父类的prototype属性。

```
class A {
}

class B {
}

// B 的实例继承 A 的实例
Object.setPrototypeOf(B.prototype, A.prototype);

// B 的实例继承 A 的静态属性
Object.setPrototypeOf(B, A);

const b = new B();
```

extends关键字后面可以跟多种类型的值。
- 其他类
- 函数
- 原生构造函数