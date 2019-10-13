本文用来记录古往今来Js实现继承的方法。总体而言分为两大类，原型链继承和对象替换
- 下文1,2,3,4,5展示了原型链继承的方法, 6显示了对象替换的所谓继承方法

1. ES5之前的原始原型链继承
```javascript
function Animal() {
}
function Cat() {
}
Cat.prototype = new Animal();
// true
console.log(new Cat() instanceof Animal);
```

2. ES5 利用Object.create方法的原型链继承
```javascript
function Animal() {}
function Cat() {}
Cat.prototype = Object.create(Animal.prototype, {
    constructor: {
        value: Animal,
        enumerable: false,
        writable: false,
        configurable:true
    }
});
```

3. ES6 使用类extends实现继承
```javascript
class Animal{}
class Cat extends Animal {}
console.log(new Cat() instanceof Animal);
```

4. ES6 使用setPrototypeOf实现继承
```javascript
class Animal {}
function Dog() {}
var d = new Dog();
// false
console.log(d instanceof Animal);
Object.setPrototypeOf(d, Animal.prototype);
// true
console.log(d instanceof Animal);
```

5. ES6 类似于上面的方法，直接set对象的__proto__实现继承
```javascript
class Animal {}
function Dog() {}
var d = new Dog();
// false
console.log(d instanceof Animal);
d.__proto__ = Animal.prototype;
// true
console.log(d instanceof Animal);
```

6. 对象替换
```javascript
function Animal(name) {
    this.name = name;
}
function Cat(name, age, color) {
    Animal.call(this, name);
    this.age = age;
    this.color = color;
}
```
使用此法无法用instanceof来区分，仅仅只是将父类的this代替成了子类