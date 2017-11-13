# 入门与进阶
## ch2
### typeof
但是typeof a并不是在询问“a的类型”，而是“当前a中的值的类型”。在JavaScript中只有值拥有类型；变量只是这些值的简单容器。

### 函数

```js
function foo() {
	return 42;
}

foo.bar = "hello world";

typeof foo;			// "function"
typeof foo();		// "number"
typeof foo.bar;		// "string"
```
同样地，函数也是object的子类型 —— typeof返回"function"，这暗示着"function"是一种主要类型 —— 因此也可以拥有属性，但是你一般仅会在有限情况下才使用函数对象属性（比如foo.bar）

###内建类型的方法

我们刚刚讨论的内建类型和子类型拥有十分强大和有用的行为，它们作为属性和方法暴露出来
```js
var a = "hello world";
var b = 3.14159;

a.length;				// 11
a.toUpperCase();		// "HELLO WORLD"
b.toFixed(4);			// "3.1416"
```
简而言之，有一个String（S大写）对象包装器形式，通常被称为“原生类型”，**与string基本类型配成一对儿**；正是这个对象包装器的原型上定义了toUpperCase()方法

一个string值可以被包装为一个`String`对象，一个number可以被包装为一个`Number`对象，而一个`boolean`可以被包装为一个`Boolean`对象。在大多数情况下，你不担心或者直接使用这些值的`对象包装器`形式 —— 在所有实际情况中首选基本类型值形式，而JavaScript会帮你搞定剩下的一切

###Truthy 与 Falsy
在第一章中，我们简要地提到了值的“truthy”和“falsy”性质：当一个非boolean值被强制转换为一个boolean时，它是变成true还是false。
在JavaScript中“falsy”的明确列表如下：

* `""` （空字符串）
* `0`, `-0`, `NaN` （非法的number）
* `null`, `undefined`
* `false`

任何不在这个“falsy”列表中的值都是“truthy”

