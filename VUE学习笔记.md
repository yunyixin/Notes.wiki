###一、基本组件架构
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
###二、vue实例中暴露的实例属性和方法。以$开头以便和代理的data区分

````
vm.$data === data
vm.$el === document.getElementById('idname')
vm.$watch('a', function(newVal, oldVal) {
// 这个回调将在‘vm.a’改变后调用
})
````
*注意，实例属性和回调函数中不能使用箭头函数*

###三、实例的生命周期

beforeCreated/created  
beforeUpdated/updated  
before/destoryed  

###四、模板语法

“Mustache” 语法（双大括号） {{ }}数据绑定 
1.指令  
    v-bind v-on v-html v-if v-show v-one  
    v-for="(value,key,index) in/of  items"    遍历对象时，是按 Object.keys() 的结果遍历，但是不能保证它的结果在不同的 JavaScript 引擎下是一致的  
    例如：
    `<a v-bind:href="url"></a>  <a v-on:click="doSomething">`
    缩写语法
    `:href='url'    @click='doSth'`  
2.修饰符  

3.过滤器  
过滤器函数总是接受表达式的值为第一个参数，且可以串联，可以接受其它参数  

4.计算属性（computed）  
计算属性是基于它们的依赖进行缓存的。计算属性只有在它的相关依赖发生改变时才会重新求值

5.观察（watchers）  
应用在数据变化响应，执行异步操作和开销比较大的一些操作中

6.class 与style 绑定  
v-bind:style="styleObject"  直接绑定样式对象，让模板更清晰

五、定义组件
````
Vue.component('child', {
  // 声明 props
  props: ['message'],
  // 就像 data 一样，prop 可以用在模板内
  // 同样也可以在 vm 实例中像“this.message”这样使用
  template: '<span>{{ message }}</span>'
})
````
使用时不能自动传递数据到组件中，因为组件有自己独立的作用域，如下：
````
<my-component
  v-for="(item, index) in items"
  v-bind:item="item"
  v-bind:index="index"
  v-bind:key="item.id">
</my-component>
````


六、自定义事件
####v-on绑定自定义事件  
$on(eventName)   监听事件  
$emit(eventName) 触发事件  



````
<!-- 双向绑定 -->
<child :hello-world.sync="text"></child>
<!-- 单次绑定 -->
<child :hello-world.once="text"></child>
````

