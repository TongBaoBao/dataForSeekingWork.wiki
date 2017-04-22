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

[十大算法考题](https://mp.weixin.qq.com/s?__biz=MzAxODE2MjM1MA==&mid=2651551427&idx=1&sn=209ca1873f33c95572b919b2a5940dc9&chksm=8025a102b752281459f7b6d26ffba3c03a826ee3041fcb50f67bc2cb1147d8b4e5780886bd7b&mpshare=1&scene=1&srcid=04228r7OXxASQTnsGbxNyRf8&key=d161bd8ed7735c956228ff2b428dc91c06863e4e117cf2687ff55a365395af72401b2de516f2602ec9abb7451d589487bedfbc755136b350058f1d143ae71eb8e789231c39db6f1c61424dfcf06f4e4d&ascene=0&uin=MjMzNTU2OTQ4MQ%3D%3D&devicetype=iMac+MacBookPro12%2C1+OSX+OSX+10.10.5+build(14F27)&version=11000003&pass_ticket=QWigDgnfV9e9haQhYL2hor42amfvoVsyhFG6miocG4txpW%2FFfZcXzEV7E%2FnEy%2FkO)   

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
 
<pre>
function findMaxDuplicateChar(str) {
   if(str.length==1||str.length==0) return str;
   var charObj = {};
   for(var i=0;i<str.length;i++) {
      if(!charObj[str.charAt(i)]){
         charObj[str.charAt(i)] = 1;
      }else{
         charObj[str.charAt(i)]++;
      }
   }
console.log(charObj)
   var resultChar = '';
   var maxValue = 1;
   for(var key in charObj) {
      if(charObj[key]>maxValue){
         resultChar = key;
         maxValue = charObj[key];
      }
   }
   return resultChar+':'+maxValue
}
</pre>

## 冒泡排序   
<pre>
function bubbleSort(arr){
   if(arr.length<=1) return arr;
   var l = arr.length;
   for(var i=0;i<l-1;i++){
      for(var j=i+1;j<l;j++){
         if(arr[i]>arr[j]){
            var tmp = arr[j];
            arr[j] = arr[i];
            arr[i] = tmp;
         }
      }
   }
   return arr;
}
</pre>

## 快速排序   
<pre>
function quickSort(arr){
   if(arr.length<=1) return arr;
   var l = arr.length;
   var leftArr = [];
   var rightArr = [];
   var middleE = arr[0];
 for(var i=1; i<l; i++) {
      if(arr[i]<middleE){
        leftArr.push(arr[i]);
      }else{
         rightArr.push(arr[i]);
      }
   }
   for(var i=1; i<l; i++) {
      if(arr[i]<middleE){
        leftArr.push(arr[i]);
      }else{
         rightArr.push(arr[i]);
      }
   }
   return [].concat(quickSort(leftArr),middleE,quickSort(rightArr));
}
</pre>  