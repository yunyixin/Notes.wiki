## ES5 ##

encodeURI  编码  
decodeURI  解码  
eval('以js语句执行')  
isFinite() 有限数值  
isNaN()    如果给定值为NaN，则返回true  
parseFloat 解析一个字符串参数并返回浮点数（小数部分）  
parseInt  解析一个字符串参数并返回整数部分   

**原型**  
> 每个函数都有预设的prototype属性  
> 实例.__proto__ => 类名.prototype  

```
student.prototype = Object.create(Person.prototype)  
student.prototype.constrctor = student
```  
**模块化**
```
muduleA = function() {
  var prop = 1;
  function() {}
  return {
    func: func,
    prop:prop
  }
}()
```  
**ES3执行上下文**  
> excution context 执行上下文EC  
> varable object   变量对象 VO  
>    1. 变量  
>    2. 函数声明（形参）
>         
> activity obj  激活对象 AO = { arguments: <Arg0>}  

**执行顺序**
1. 变量初始化阶段  
    VO顺序：
    1. 函数参数，若未传入，初始值undefined  
    2. 函数声明，冲突时覆盖  
    3. 变量声明， 初始值undefined， 冲突忽略  
2. 代码执行阶段  
   顺序执行 
 
**创建函数方法**  
1. 函数声明  
2. 函数表达式（函数字面量）  
3. 构造器 new Function  
4. call apply bind  

**this作用域**  
1. 全局this === windows  
2. 作为对象方法的函数this， 调用者this  
3. get/set  
4. call apply bind  
5. bind与this （>=ie9）  


## ES6
**Null Undefiend Boolean Number String Symbel**

### module  
Module 是动态的加载，导入的是变量的 只读引用 ，而不是拷贝

### 数组  
**for...of允许多重循环，注：新数组会立即在内存中生成**
<code>
- Array.from()  // 将 类数组对象（array-like obj）和可遍历对象(iterable) 转为真正数组
- Array.of()    // 将 一组值转换为数组
- // entries()，keys()和values()
</code>

### 对象
- object.is() 同（===）, only: +0 !== -0 NaN === NaN
- object.assign()
- proto 读取和设置当前对象的prototype对象  同 （Object.setPrototypeOf, Object.getPrototypeOf）
- Proxy用于修改某些操作的默认行为

````
// for more usage,  please google
var person = {
  name: "张三"
};

var proxy = new Proxy(person, {
    get: function(target, property) {
        return property in target ? target[property] : "米有";
    }
});

proxy.name // "张三"
proxy.title // "米有"
````
- rest运算符 ...+变量名形式与...+数组形式相当于互逆操作
- Set类似数组，但成员值唯一（内部使用精确匹配，不会发生类型转换） **NaN等于自身。这意味着，两个对象总是不相等的**
- WeakSet 成员只能是具有iterable接口对象，用于储存DOM节点，不会引发内存泄漏
- Promise Promise.all()，Promise.race()
````
var promise = new Promise(function(resolve, reject) {
  if (/* 异步操作成功 */){
    resolve(value);
  } else {
    reject(error);
  }
});

promise.then(function(value) {
  // success
}, function(value) {
  // failure
});
````
- 继承类的prototype和proto
    - 子类的proto属性，表示构造函数的继承，总是指向父类
    - 子类prototype属性的proto属性，表示方法的继承，总是指向父类的prototype属性
    ````
    class B extends A {
    }

    B.__proto__ === A // true
    B.prototype.__proto__ === A.prototype // true
    ````
- async-await 简洁 es7

- ES6 两个新特性 Proxy 和 Reflect 是 JavaScript 关于对象元编程能力的扩展。