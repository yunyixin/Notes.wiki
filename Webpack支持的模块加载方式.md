## 模块语法风格
### ES6
```
import MyModule from './my-module.js';
import { NamedExport } from './other-module.js';

export NamedExport 
```

### CommonJS
在浏览器之外的JS指定一个生态系统

**require**
```
// 从其他模块同步检索exports，编辑器会确认在输出包中依赖是可用的
var $ = require(dependency: String);
```

**require.resolve**
```
// 同步检索模块ID，编辑器会确认在输出包中可用
var ID = require.resolve(dependency: String);
```

**require.cache**
```
// 对同一个模块的多次require，只有一个模块执行并且只有一次导出，因为在运行期间存在cache
var d1 = require('dependency');
require('dependency') === d1;
delete require.cache[require.resolve('dependency')]; // 从cache中移除值这会导致新的模块执行以及新的导出
require('dependency') !== d1;
```

**require.ensure**
```
// 分隔指定的依赖到单独的包，异步加载，执行中运行，内部依赖promise
require.ensure(
     dependencies: String[],
     callback: function(require), // require作为callback的参数，在函数中可以使用require去引入其他的依赖。
     errorCallback: function(error),
     chunkName: String // 给通过require.ensure()创建的包名指定一个名字
   )

if ( module.hot ) {
  require.ensure(['b'], function(require) {
    var c = require('c');
 
    // Do something special...
  });
 require.ensure
```
### AMD
AMD是一个JavaScript规范，它为书写模块，加载模板定义了接口。在webpack中支持如下的AMD方法

**define**
``` 
// 不能在异步中使用
// webpack会忽略name,如果dependencies没有被提供，factoryMethod会带着require, exports 和 module被调用
define([name: String], [dependencies: String[]], factoryMethod: function(...))

define(['jquery', 'my-module'], function($, myModule) {
  // Do something with $ and myModule...
 
  // 如果这个函数有返回值，这个值会作为模块的输出
  return function doSomething() {
    // ...
  };
});
```

**require**
```
// 与require.ensure()类似。它会分隔dependencies到一个独立中包中，并且这个包会被异步加载
require(dependencies: String[], [callback: function(...)])

require(['b'], function(b) {
  var c = require('c');
});
```

### webpack自带模块语法

**require.context**
```
require.context(
  directory: String,
  includeSubdirs: Boolean /* optional, default true */,
  filter: RegExp /* optional, default /^\.\/.*$/, any file */,
  mode: String  /* optional, 'sync' | 'eager' | 'weak' | 'lazy' | 'lazy-once', default 'sync' */
)
```

**require.include**
```
require.include(dependency: String)

// 在不执行依赖项的情况下包含依赖项.在优化性能时非常有用
require.include('a');
require.ensure(['a', 'b'], function(require) { /* ... */ });
require.ensure(['a', 'c'], function(require) { /* ... */ });

```
 这会生成如下输出:

入口chunk:file.js 和 a<br>
异步chunk:b<br>
异步chunk:c<br>
如果没有使用require.include('a')。a会被复制在两个anonymous chunk中


