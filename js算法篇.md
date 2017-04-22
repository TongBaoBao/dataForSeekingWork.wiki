## 深拷贝与浅拷贝     
> 如果定义两个变量，一个变量直接等于另一个，由于他们指向同一个地址(引用关系)，在使用时一个变量变化另一个也随着变化。     
 
> 浅拷贝与深拷贝都是开辟另一个地址存储拷贝的变量，但是区别是，在一个对象内部还有对象时，即一个变量是由多层对象组成，浅拷贝时，除第一层变量有新的地址，其他层变量仍是指向一个地址。也就是说，在浅拷贝中，例如第二层变量也会同时变化。      

### 浅拷贝
> `slice(0)`  `concat()` `for hasOwnProperty`    
<pre>
function shadowCopy(source) {
   var result = [];
   for (var key in source) {
      result[key] = source[key];
   }
   return result;
}
</pre>

### 深拷贝
> 需要用到递归   
<pre>
function deepCopy(source) {
  var result = [];
  for (var key in source) {
    result[key] = source[key]===Object?deepCopy(source[key]):source[key];
  }
  return result;
}
</pre>

## 判断一个单词是否是回文     
> 回文就是指一个单词从开头和结尾读是一样的意思，即一个单词轴对称    

> 利用for循环将字母挨个颠倒肯定可以
> 简单的方法就是善于利用字符串的几个常用方法：`split()` `reverse()` `join()`  

<pre>
function checkPalindrom(str) {
  return str == str.split('').reverse().join('');
}
</pre>   

## 数组去重    
> 主要要借助Object的使用，利用Key来进行筛选   

<pre>
function uniqueArr(arr) {
  var result = [];
  var hashTable = {};
  if (arr.length==0) return arr;
  for (var key in arr) {
     if (!hashTable[arr[key]]) {
       hashTable[arr[key]] = arr[key];
       result.push(arr[key]);
    }
  }
  return result;
}
</pre> 

## 数组计算重复元素个数   
> 主要要借助Object的使用，利用Key来进行筛选     

<pre>
function compArrNum(arr) {
  var result = {};
  if (arr.length==0) return [];
  for (var key in arr) {
     if (!result[arr[key]]) {
        result[arr[key]] = 1;
    }else{
        result[arr[key]] ++;
    }
  }
  return result;
}
</pre> 

## 统计一个字符串出现最多的字母     
> 善于利用js字符操作方法`charAt`
> 先统计出每个字母出现的个数，然后再找出个数的最大值   
 


