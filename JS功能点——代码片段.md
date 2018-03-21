## 数组操作 ##
1.  **flatten函数**  
````
// 如果数组的元素都是数字，可以使用 toString 方法：
const flattenNumber2 = arr => arr.toString().split(',')
const flattenNumber = arr => Array.from(arr.toString()).filter(value => value !== ',')
const flatten = arr => arr.reduce((ac,v) => ac.concat(v), [])  // 一层嵌套
const flattenDeep = array => array.reduce((accumulator, value) => { // 多层嵌套
	   return accumulator.concat(Array.isArray(value) ? flattenDeep(value) : value)
	}, [])
````  

2. **去重**    
    1. **过滤非唯一值**  
    ```
    const getUnique = arr => arr.filter(v => arr.indexOf(v)  === arr.lastIndexOf(v))
    ```  
    2. **方法1(Set)**  
    ````
    const unique = arr => Array.from(new Set(arr))
    const unique = arr => [...new Set(arr)]
    ````  
    3. **Map方法**  
    ````
    function unique (arr) {
        const seen = new Map()
        return arr.filter((a) => !seen.has(a) && seen.set(a, 1))
    }
    ````  
    4. **方法2(indexOf)**  
    ```
    var array = [1, 2, 1, 1, '1'];
    function unique(array) {
        var res = array.filter(function(item, index, array){
            // console.log('we', array.indexOf(item),item, index)
            return array.indexOf(item) === index;
        })
        return res;
    }
    console.log(unique(array));
    ```  
    5. **排序去重(sort)**  
    ```
    var array = [1, 2, 1, 1, '1'];
    function unique(array) {
        return array.concat().sort().filter(function(item, index, array){
            return !index || item !== array[index - 1]
        })
    }
    console.log(unique(array)); // [1, 2，'1']
    ```  
    6. **键值唯一性(obj)**  
    ```
    //不能区分字符串和数值
    var array = [1, 2, 1, 1, '1'];
    function unique(array) {
        var obj = {};
        return array.filter(function(item, index, array){
            return obj.hasOwnProperty(item) ? false : (obj[item] = true)
        })
    }
    console.log(unique(array)); // [1, 2]
    ```  
3. **求最大值**  
    > const arrMax = arr => Math.max(...arr)  
4. **截取数组**
    1. **删除数组最后一位**  
    ```
    const initial = arr => arr.slice(0, -1)
    cosnt initial = arr => arr.silce(0, arr.length-1)
    ```  
    2. **删除数组最后一位**  
    > const initial = arr => arr.slice(1)  
    3. *返回数组倒数第n位**  
    > const last = arr => arr.slice(-n)[0]  
    4. **初始化数组**  
    ```
    const initializeArrayRange = (end, start = 0) => Array.apply(null, Array(end - start)).map((v,i) => i)
    const initializeArray = (count, value = 0) => Array(n).fill(value)
    ```  
    5. **转换数组为键值对**
    >  const objFromPairs = arr => arr.reduce((a, v) => (a[v[0]] = v[1], a), {})  
5. **随机数**
    ```
    // 获取范围内的随机整数
    const randomIntergetInRange = (min. max) => Math.floor(Math.random() * (max-min+1)) + min
    // 获取范围内的随机数
    const randomInRange = (min. max) => Math.random() * (max -min) + min
    ```  
6. **验证数值型**
    > const validateNumber = n => !isNaN(parseFloat(n) && isFinite(n))  
7. **RGB到16进制**  
    > const rgbToHex = (r,g,b) => ((r << 16) + (g << 8) + b).toString(16).padStart(6, '0')  
8. **转换url参数为键值对**  
    ```
    constgetUrlParameters = url => {
        const reg = /([^?=&]+)(=([^&]*))?/g
        const arr = url.match(reg)).map(m =>
	    Object.assign(...url.match(reg)).map(m =>{[f,v] = m.split('='); return {[f]: v}}))
     }  
    ```  
9. **测试某个函数的运行时间**  
    ```
    const timeTaken = (func, ...args) => {
	const t0 = performance.now()
	const result = func(...args)
	console.log(func.name, '运行时间：', performance.now() - t0)
	return result
    }
    ```  

