Fetch是一個HTML5的API，並非來自ECMAScript標準。

不像是AJAX呼叫後，拿到一個回傳值，然後再做之後的資料處理動作。

```
$.get( "https://www.reddit.com/rising/.json", function( r) {
  console.log("r",r);
});
```

Fetch回傳會經過2次處理，

第一個then是先回傳resposne物件，這物件包含回傳的資訊

設定resposne物件轉換成文字或是JSON格式後（依據API吐出的資料格式），

第二個then才是真正的資料本身，範例如下所示：


```
fetch('https://www.reddit.com/rising/.json').then(function(response) {
    /**
  
    type: basic, cors
    url: 回應網址
    status: 狀態碼 (例如: 200, 404, 500...)
    ok: 代表成功的狀態碼 (狀態碼介於200-299)
    statusText: 狀態碼的文字 (例如: OK)

  **/
    let {type,url,status,ok,statusText,headers} = response;

    console.log(type,url,status,ok,statusText);

    // 轉成JSON格式
    return response.json()
}).then(function(r) {
    // `r`會是一個JSON物件
    console.log("r",r)
}).catch(function(err) {
  // Error :(
console.log("error",err)
});


```


最後用ES6箭頭函式簡化

```
fetch('https://www.reddit.com/rising/.json')
.then(response => response.json())
.then(r=>console.log("r",r))
.catch(err=>console.log("error",err));
```



ref:https://eyesofkids.gitbooks.io/javascript-start-from-es6/content/part4/ajax_fetch.html