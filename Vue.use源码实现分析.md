在vue初始化函数initGlobalAPI中，有一个initUse函数
``` javascript
function initUse (Vue) {
  Vue.use = function (plugin) {
    // 如果没有installedPlugin这个数组创建一个
    var installedPlugins = (this._installedPlugins || (this._installedPlugins = []));
    // 如果有plugin，则跳过
    if (installedPlugins.indexOf(plugin) > -1) {
      return this
    }

    // additional parameters
    var args = toArray(arguments, 1);
    // 将vue这个实例放在argument的第一个
    args.unshift(this);
    // 如果有plugin.install 这个函数或者plugin本身也是一个函数，运行
    if (typeof plugin.install === 'function') {
      plugin.install.apply(plugin, args);
    } else if (typeof plugin === 'function') {
      plugin.apply(null, args);
    }
    installedPlugins.push(plugin);
    return this
  };
}
```

所以，假设有以下一个例子

``` javascript
// 文件:  src/classes/vue-use/plugins.js
const Plugin1 = {
    install(a, b, c) {
        console.log('Plugin1 第一个参数:', a);
        console.log('Plugin1 第二个参数:', b);
        console.log('Plugin1 第三个参数:', c);
    },
};

function Plugin2(a, b, c) {
    console.log('Plugin2 第一个参数:', a);
    console.log('Plugin2 第二个参数:', b);
    console.log('Plugin2 第三个参数:', c);
}

export { Plugin1, Plugin2 };
```

``` javascript
// 文件: src/classes/vue-use/index.js
import Vue from 'vue';

import { Plugin1, Plugin2 } from './plugins';

Vue.use(Plugin1, '参数1', '参数2');
Vue.use(Plugin2, '参数A', '参数B');
```

``` javascript
// 文件: src/main.js

import Vue from 'vue';

import '@/classes/vue-use';
import App from './App';
import router from './router';

Vue.config.productionTip = false;

/* eslint-disable no-new */
new Vue({
    el: '#app',
    router,
    render: h => h(App),
});
```
最终plugin1和plugin2都会被走到