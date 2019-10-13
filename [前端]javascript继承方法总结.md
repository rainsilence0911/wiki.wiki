本文用来记录古往今来Js实现继承的方法
1.原型链继承
```javascript
function Animal() {
}
function Cat() {
}
Cat.prototype = new Animal();
// true
console.log(new Cat() instanceof Animal);
```
