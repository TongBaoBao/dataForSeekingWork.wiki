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
   return [].concat(quickSort(leftArr),middleE,quickSort(rightArr));
}
</pre>  