## 模块语法风格
### ES6
```
import MyModule from './my-module.js';
import { NamedExport } from './other-module.js';

export NamedExport 
```

### CommonJS
在浏览器之外的JS指定一个生态系统
```
// **require**
// 从其他模块同步检索exports，编辑器会确认在输出包中依赖是可用的
var $ = require(dependency: String);

// **require.resolve**
// 同步检索模块ID，编辑器会确认在输出包中可用
var ID = require.resolve(dependency: String);

// **require.cache**
// 对同一个模块的多次require，只有一个模块执行并且只有一次导出，因为在运行期间存在cache
var d1 = require('dependency');
require('dependency') === d1;
delete require.cache[require.resolve('dependency')]; // 从cache中移除值这会导致新的模块执行以及新的导出
require('dependency') !== d1;

// **require.ensure**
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

```
// //

```