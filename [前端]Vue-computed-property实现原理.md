Vue代码:
``` vue
<template>
  <div>
     <input type="button" @click="add" value="add">
     <div>{{sumProp}}</div>
  </div>
</template>
<script>
export default {
  name: 'Log',
  computed: {
    sumProp() {
      return this.sumValue;
    }
  },
  data() {
    return {
      sumValue: 0
    };
  }，
  methods: {
    add() {
      this.sumValue++;
    }
  }
}
</script>
```
在一开始初始化的时候，即第一次调用computed中的sumProp的时候，做了dependency依赖
``` javascript
function defineReactive (
  obj,
  key,
  val,
  customSetter,
  shallow
) {
  var dep = new Dep();

  var property = Object.getOwnPropertyDescriptor(obj, key);
  if (property && property.configurable === false) {
    return
  }

  // cater for pre-defined getter/setters
  var getter = property && property.get;
  var setter = property && property.set;

  var childOb = !shallow && observe(val);
  Object.defineProperty(obj, key, {
    enumerable: true,
    configurable: true,
    get: function reactiveGetter () {
      // 这句调用sumProp中的sumValue。
      var value = getter ? getter.call(obj) : val;
      // 这句是一个dep.target是一个stack的current value。当上面一句执行完，Dep.target=sumProp。
      if (Dep.target) {
        // 如果存在target，则在属性sunValue中加入依赖sumProp
        dep.depend();
        if (childOb) {
          childOb.dep.depend();
          if (Array.isArray(value)) {
            dependArray(value);
          }
        }
      }
      return value
    },
    // 这里是执行add方法内部，this.sumValue++的时候会被调用到。
    set: function reactiveSetter (newVal) {
      var value = getter ? getter.call(obj) : val;
      /* eslint-disable no-self-compare */
      if (newVal === value || (newVal !== newVal && value !== value)) {
        return
      }
      /* eslint-enable no-self-compare */
      if (process.env.NODE_ENV !== 'production' && customSetter) {
        customSetter();
      }
      if (setter) {
        setter.call(obj, newVal);
      } else {
        val = newVal;
      }
      childOb = !shallow && observe(newVal);
      // 关键是这句话，通知依赖更新。
      dep.notify();
    }
```
值得一提的是，这里的computed属性和一般的data用的都是getter，但是，data的getter不带target,而computed属性带target，会增加依赖。
