箭頭函式是ES6提供的一種快速簡化function的語法。

不用再一定要function開頭 return每個都寫好寫滿，

可以更精簡程式碼，讓程式更易懂。

範例1：ES5/ES6 定義funciton方式

```
//ES5
var square = function(num){
	return num*num;
}
console.log(square(2)); //會印出 4


//ES5=>ES6
//步驟1：移除function 
//步驟2：移除 {return  變成 =>
//步驟3：移除}
var square = (num) => num*num;
console.log(square(2)); //會印出 4
```

範例2：ES5/ES6 函式傳送單值時


```
var square = (num) => num*num;
console.log(square(2)); //會印出 4

//當傳送單值時，參數傳入時可以省略()
var square = num => num*num;
console.log(square(2)); //會印出 4
```


範例3：ES5/ES6 回傳值為物件


```
//ES5
var apple_lang= function(){
	return {tw:"蘋果", en:"apple"};
}
console.log(apple_lang().tw); //會印出 蘋果
console.log(apple_lang().en); //會印出 apple


//ES6
//回傳物件時，除了之前轉換步驟外，最後需要加上()
var apple_lang= ()=> ({tw:"蘋果", en:"apple"});
console.log(apple_lang().tw); //會印出 蘋果
console.log(apple_lang().en); //會印出 apple

```




