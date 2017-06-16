在ES6中 設定變數的方法區分為const與let 2種，

與現在javascript透過var設定變數不同。

**var 設定的變數，一旦被設定出來，就會一直存在與分享，是一種全域變數的概念。**

**let 設定的變數，一旦被設定出來，只能存在建立它出來的區塊，且不予許重複定義。**

範例1：
```
for(var i=0;i<10;i++){

     var a = '我設定在for迴圈中';

     let b = '我也設定在for迴圈中';

}

console.log("a=",a);  //a= 我設定在for迴圈中

console.log("b=",b); //error:b is not defined
```
範例2：

```
for (var i = 0; i < 3; i++) {
    setTimeout(function () {
      console.log(i)  //3 3 3
    }, 1000);
}

for (let i = 0; i < 3; i++) {
    setTimeout(function () {
      console.log(i) //0 1 2
    }, 1000);
}
```

範例3： let 不能重複定義相同變數

```
let a = 'a';
let a = 'b'; //error
console.log("a=",a)


var a = 'a';
var a = 'b'; 
console.log("a=",a) //a= b
```

**const 所定義的變數是常數，一旦給予值後就無法被修改**

範例4： var, let, const 定義參數後，修正值

```
var a = 'a';
a = 'b';
console.log(a); //b


let a = 'a';
a = 'b'; //在chrome會有錯誤發生 error：Identifier 'a' has already been declared 
console.log(a);//b 當瀏覽器為FF時

const a = 'a';
a = 'b';//error：Identifier 'a' has already been declared
console.log(a);
```
這個範例4原本只是想測試let 出來的變數是可以修改的！

但是跑在chrome的開發者模式中，居然是錯誤的！ 

但是跑在FF中是正確的！

黑人問號？


在網路上查資料發現，原來要在chrome透過開發者模式執行ES6語法，要透過實驗性功能。
需要在chrome網址列填上chrome://flags/ 
透過開發者模式執行程式就沒有問題了

```
let a = 'a';
a = 'b'; 
console.log(a);//b chrome在chrome://flags/ 時
```



