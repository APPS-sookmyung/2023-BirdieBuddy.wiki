## Connecting Backend with Frontend

결국 Backend의 서버에 POST, GET 같은 작업을 하는 과정이고, HTTP request를 만들어야 한다는 소리다. 
<img src="https://static.javatpoint.com/servletpages/servletterminology/images/servlet-http-requests6.png" width="500px">
<img src="https://static.javatpoint.com/servletpages/servletterminology/images/servlet-http-requests7.png" width="500px">



예전에는 <a href="https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest">XMLHttpRequest</a>을 썼다고 하는데 (XML외의 다른 데이터를 불러오는 게 가능하다고 한다) 이제는 다음과 같은 이유로 XMLHttpRequest 대신에 fetch를 사용한다.    
[링크](http://hacks.mozilla.or.kr/2015/05/this-api-is-so-fetching/)를 참고하면, 10년이 넘는 세월동안 사용된 XMLHttpRequest 대신 fetch가 생겨난 배경에 대해 소개한다.
```
- XHR은 입력, 출력, 그리고 상태 모두를 하나의 객체로 관리해야 했다.
- XHR의 상태 값은 이벤트를 통해 추적해야 했다.
- 이벤트 기반 모델은 요즘의 Promise 기반 비동기 프로그래밍 방식과 그다지 잘 어울리지 않습니다.
(Promise 내부 동작도 알아보자!)
Fetch API 는 HTTP 프로토콜의 모든 개념을 JS 에 똑같이 도입함으로써 문제를 해결합니다. Fetch API 는 유틸리티 함수 fetch() 를 도입합니다.   
fetch() 함수는 네트워크로부터 리소스를 가져오는 동작을 간결하게 표현합니다.
```
참고자료: https://velog.io/@shinychan95/42          
<br><br>
                         
내 코드에서는 이렇게 되어 있다
```js
fetch('//3.36.205.170:8080/PictureEncyclopediaPage')
    .then((response) => response.json())
    .then((json) => {return json["data"].sort((a,b) => (a.name > b.name) ? 1 : ((b.name > a.name) ? -1 : 0))})
    .then((sorted)=>{sorted.forEach(sort=>encyclopedia.push(sort)); addEncyclopediaLog(sorted)})
```
이때, 그냥 단순히 데이터를 GET만 할거면   
fetch(서버URL).then(res => res.json())해도 상관없긴 한데,   
POST하거나 특수 제한을 걸어 놓을 거라면

```js
const myInit = {
  method: "POST", // *GET, POST, PUT, DELETE, etc.
  mode: "cors", // no-cors, *cors, same-origin
  cache: "no-cache", // *default, no-cache, reload, force-cache, only-if-cached
  credentials: "same-origin", // include, *same-origin, omit
  headers: {
    "Content-Type": "application/json",
    // 'Content-Type': 'application/x-www-form-urlencoded',
  },
  redirect: "follow", // manual, *follow, error
  referrerPolicy: "no-referrer", // no-referrer, *no-referrer-when-downgrade, origin, origin-when-cross-origin, same-origin, strict-origin, strict-origin-when-cross-origin, unsafe-url
  body: JSON.stringify(data), // body data type must match "Content-Type" header
};
fetch(서버URL, myInit).then((response) => {
  // …
});
```
이런 식으로 제한을 정리해둔 object를 fetch의 parameter로 넣어주면 된다.
이 object에서 지정할 수 있는 정보는
1. method: "*GET", "POST", "PUT", "DELETE" 등과 같은 method 이름
2. headers:  Any headers you want to add to your request, contained within a [Headers](https://developer.mozilla.org/en-US/docs/Web/API/Headers) object or an object literal with [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) values.    
3. body: Any body that you want to add to your request: this can be a [Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob), an [ArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer), a [TypedArray](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray), a [DataView](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView), a [FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData), a [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams), string object or literal, or a [ReadableStream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream) object    
4. mode: The [mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/mode) you want to use for the request; 예를 들어 *"cors", "no-cors", or "same-origin"
5. credentials: Controls what browsers do with credentials ([cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies), [HTTP authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication) entries, and TLS client certificates); 다음 중 하나다 "omit", *"same-origin", "include"
6. cache: A string indicating how the request will interact with the browser's [HTTP cache](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching); 가능한 값은 다음과 같다 "default", "no-store", "reload", "no-cache", "force-cache", and "only-if-cached"      
     
그 외의 parameter은 밑에 링크에서 확인하자:
https://developer.mozilla.org/en-US/docs/Web/API/fetch
     
(astriks indicate default value)

---
## Mixed Content: The page at 'https://...' was loaded over HTTPS, but requested an insecure resource ... 에러
   
암호화된 HTTPS 페이지에 암호화되지 않은 HTTP를 통해 요청할 때 발생하는 에러라고 한다.
HTTPS로 돌아가는 github 배포 사이트가 HTTP로 돌아가는 서버에서 데이터 요청을 해서 받을 때 믿을 수 없는 사이트라고 던지는 에러이다.    
해당 경고를 제거하기 위해서는 아래 메타 태그를 추가하면 된다.     
<a href="https://velog.io/@nemo/mixed-content-error">참고 링크</a>
```html
<head>
    <meta http-equiv="Content-Security-Policy" content="upgrade-insecure-requests" />
</head>
```
아쉽게도 그래도 에러가 계속 났다. Mixed Content 에러는 사라졌지만   
![image](https://github.com/APPS-sookmyung/2023-BirdieBuddy/assets/102286920/5d0614a2-f585-4295-a035-aeb73bde0519)    
net::ERR_SSL_PROTOCOL_ERROR가 나버렸다. 

---
## net::ERR_SSL_PROTOCOL_ERROR 에러     
https://suzxc2468.tistory.com/151     
https://stackoverflow.com/questions/39245165/how-can-i-load-http-from-https     
https://www.hostinger.com/tutorials/err_ssl_protocol_error     
https://stackoverflow.com/questions/9082499/custom-domain-for-github-project-pages     
... 아직 해결 중     

---
## 가나다 순으로 정렬하기     
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort">sort()</a>함수를 사용한다.     
이때 sort()는 원본 array를 alter하며,    
만일 원본 array가 바뀌지 않았으면 한다면 toSorted()를 사용하도록 하자.    

### 숫자 정렬하기
```js
var number = [ 100, 30, 35, 110, 25, 73, 10 ];
var numberString = [ "100", "30", "35", "110", "25", "73", "10"];
function compare ( a , b ) {   return a - b;   } 
number.sort ( compare );
numberString.sort ( compare );
```

### 가나다 정렬하기
```js
var korean = [ "퍼블리셔", "디자이너", "개발자", "프론트앤드" ];
var english = [ "publisher", "designer", "developer", "frontend"];
var all = [ "publisher","퍼블리셔", "디자이너", "designer", "developer","개발자", "frontend", "프론트앤드"];
var number = [ 100, 30, 35, 110, 25, 73, 10 ];
var numberString = [ "100", "30", "35", "110", "25", "73", "10"];
function ascending ( a , b ) { return ( a < b ) ? -1 : ( a == b ) ? 0 : 1; } 
//약식은 (a,b) => (a > b) ? 1 : ((b > a) ? -1 : 0)
korean.sort ( ascending );
english.sort ( ascending ); 
```

이게 가능한 이유는 다음과 같다:     
```js
sort()
sort(compareFn)
```
**compareFn (Optional)**     
A function that defines the sort order. The return value should be a number whose sign indicates the relative order of the two elements: negative if a is less than b, positive if a is greater than b, and zero if they are equal. NaN is treated as 0. The function is called with the following arguments:

a: The first element for comparison. Will never be undefined.     
b: The second element for comparison. Will never be undefined.     
If omitted, the array elements are converted to strings, then sorted according to each character's Unicode code point value.

---
## import/export js function Not Working Error     
### 1. export가 잘 됐는지 확인하기
js 파일에 export할 function이 한 개 뿐이라면
```js
export default myfunction
```
을 사용한다.    
만일 js 파일에 export할 function이 두 개 이상이라면
```js
export { myfunction1, myfunction2}
``` 
을 이용한다. 

### 2. import가 잘 됐는지 확인하기   
```js
import {$} from '../src/util.js'
import {buttonline} from '../src/buttonline.js';
import * as say from './say.js';

buttonline();
say.sayHi('John');
say.sayBye('John');
```
이런 식으로 import하기

### 3. HTML에 type="module" 해주기
```html
<script src="./pictureEncyclopedia.js" type="module"></script>
```
import를 받는 js 파일이 연결하는 html 파일에 type="module"을 넣어 준다.

<a href="https://ko.javascript.info/import-export">참고</a>

---
## 탭에 보이는 페이지 로고 (favicon)         
```html
<link rel="icon" href="../StartPage/birdOfKoreaLogo.png" type="image/x-icon">
```  
Its that little icon on the left side of a tab or a browser window:       
![image](https://github.com/APPS-sookmyung/2023-BirdieBuddy/assets/102286920/ba7877d5-4192-465e-a1c1-1f7c591d8e33)

---
## Spellcheck 빨간 줄 없애기     
![image](https://github.com/APPS-sookmyung/2023-BirdieBuddy/assets/102286920/83e39b24-2294-4297-b896-861b57099858)      
별로 안 예뻐 보인다.  
이거는 <a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/spellcheck">spellcheck="false"</a>로 해결한다.
```html
<input type="text" spellcheck="false">
```
   
---
## Autocomplete 끄기
![image](https://github.com/APPS-sookmyung/2023-BirdieBuddy/assets/102286920/3a788f5c-a64f-4ebc-a162-4590a7680a55)      
난잡해 보인다.     
이거는 <a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete">autocomplete="off"</a>로 해결한다.
```html
<input type="text" id="id" autocomplete="off" placeholder="Email" style="color:white">
```




