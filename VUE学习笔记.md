### 一、基本组件架构
````
var app = new vue({
   el: 'id',
   data: {},
   watch: {
       变量：function(){}
   },
   methods: {
       方法name: function() {}
   },
   components: {'name': child}
}) 
````
### 二、vue实例中暴露的实例属性和方法。以$开头以便和代理的data区分

````
vm.$data === data
vm.$el === document.getElementById('idname')
vm.$watch('a', function(newVal, oldVal) {
// 这个回调将在‘vm.a’改变后调用
})
````
*注意，实例属性和回调函数中不能使用箭头函数*  

**实例属性**  
vm.$data  
vm.$el  
vm.$options  
vm.$parent  
vm.$children  
vm.$root  
vm.$slots.name  
vm.$refs 只读 一个对象，其中包含了所有拥有 ref 注册的子组件

### 三、实例的生命周期

##### 1.beforeCreate    
在实例初始化之后，数据观测(data observer) 和 event/watcher 事件配置之前被调用。

##### 2.created         
实例已完成以下的配置：数据观测(data observer)，属性和方法的运算， watch/event 事件回调。然而，挂载阶段还没开始，$el 属性目前不可见。

##### 3.beforeMount    
该钩子在服务器端渲染期间不被调用。

##### 4.mounted         
el 被新创建的 vm.$el 替换，并挂载到实例上去之后调用该钩子。如果 root 实例挂载了一个文档内元素，当 mounted 被调用时 vm.$el 也在文档内。

##### 5.beforeUpdate    
数据更新时调用，发生在虚拟 DOM 重新渲染和打补丁之前。你可以在这个钩子中进一步地更改状态，这不会触发附加的重渲染过程。

##### 6.updated          
当这个钩子被调用时，组件 DOM 已经更新，所以你现在可以执行依赖于 DOM 的操作。然而在大多数情况下，你应该避免在此期间更改状态，因为这可能会导致更新无限循环。

##### 7.beforeDestroy    
实例销毁之前调用。在这一步，实例仍然完全可用

##### 8.destroyed       
Vue 实例销毁后调用。调用后，Vue 实例指示的所有东西都会解绑定，所有的事件监听器会被移除，所有的子实例也会被销毁。

activated keep-alive 组件激活时调用    
deactivated keep-alive 组件停用时调用

### 四、特性

##### 1.指令    
    `v-bind v-model v-on v-html v-if v-show v-one `   
    `v-for="(value,key,index) in/of  items" // 按照 Object.keys() 的结果遍历，但不能保证该结果在不同的 JavaScript 引擎下一致 `   
    完整写法：  
    `<a v-bind:href="url"></a>  <a v-on:click="doSomething">  <comp :foo.sync="bar"></comp>`  
    缩写语法：  
    `:href='url'    @click='doSth' <comp v-model="bar"></comp>`  
    
    // 上面一行代码会被会被扩展为下面这一行：  
    **<comp :foo="bar" @update:foo="val => bar = val"></comp>**
##### 2.修饰符  
   .sync   
   .stop - 调用 event.stopPropagation()  
   .prevent - 调用 event.preventDefault()  
   .capture - 添加事件侦听器时使用 capture 模式  
   .self - 只当事件是从侦听器绑定的元素本身触发时才触发回调    
   .lazy - 取代 input 监听 change 事件  
   .number - 输入字符串转为数字  
   .trim - 输入首尾空格过滤  
   ````
<!--  串联修饰符 -->
<button @click.stop.prevent="doThis"></button>
<!-- 键修饰符，键别名 -->
<input @keyup.enter="onEnter">
<!-- 键修饰符，键代码 -->
<input @keyup.13="onEnter">
   ````

##### 3.过滤器  
过滤器函数总是接受表达式的值为第一个参数，且可以串联，可以接受其它参数  

##### 4.计算属性（computed）  
计算属性是基于它们的依赖进行缓存的。计算属性只有在它的相关依赖发生改变时才会重新求值

##### 5.观察（watchers）  
应用在数据变化响应，执行异步操作和开销比较大的一些操作中

##### 6.class 与style 绑定  
v-bind:style="styleObject"  直接绑定样式对象，让模板更清晰

### 五、定义组件
````
Vue.component('child', {
  // 声明 props
  props: ['message'],
  // 就像 data 一样，prop 可以用在模板内
  // 同样也可以在 vm 实例中像“this.message”这样使用
  template: '<span>{{ message }}</span>'
})
````
*使用时不能自动传递数据到组件中，因为组件有自己独立的作用域*  
如下：
````
<my-component
  v-for="(item, index) in items"
  v-bind:item="item"
  v-bind:index="index"
  v-bind:key="item.id">
</my-component>
````

### 六、自定义事件
#### v-on绑定自定义事件  
- 使用$on()监听事件
- 使用$emit()在它上面触发事件
- 使用$dispatch()派发事件，事件沿着父链冒泡
- 使用$broadcast()广播事件，事件向下传导给所有的后代  
- vm.$once  
- vm.$off  

````
<!-- 双向绑定 -->
<child :hello-world.sync="text"></child>
<!-- 单次绑定 -->
<child :hello-world.once="text"></child>
````

### 七、注意事项
- *以 _ 或 $ 开头的属性 不会 被 Vue 实例代理，因为它们可能和 Vue 内置的属性、 API 方法冲突。你可以使用例如 vm.$data._property 的方式访问这些属性*  
- *如果需要，可以通过将 vm.$data 传入 JSON.parse(JSON.stringify(...)) 得到深拷贝的原始数据对象。*
- *同时使用 $parent 和 $children 有冲突 - 他们作为同一个入口 。更推荐用 props 和 events 实现父子组件通信*
- *data/compute/method/watcher/lifecircle都不能使用箭头方法来定义*

### 其他

#### VUE原理  
每个组件实例都有相应的 watcher 程序实例，它会在组件渲染的过程中把属性记录为依赖，之后当依赖项的 setter 被调用时，会通知 watcher 重新计算，从而致使它关联的组件得以更新  

#### FQA  
1、props 是单向数据传递，父组件把数据传递给子组件，需要尤其注意的是，传递的数据如果是引用类型（比如数组和对象），那么默认就是双向数据绑定，子组件的更改都会影响到父组件里面？   
方法一：  
定义一个局部变量，并用 prop 的值初始化它  
````
props: ['initialCounter'],  
data: function () {  
  return { counter: this.initialCounter }
}  
````

方法二：  
定义一个计算属性，处理 prop 的值并返回  
````
props: ['size'],  
computed: {  
  normalizedSize: function () {
    return this.size.trim().toLowerCase()
  }
}
````
