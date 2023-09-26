## 1. input type file 누를 때의 함수
### 왜 자꾸 이전 file 인터렉트에서 얻은 이미지 파일들이 다시 나타날까?
**문제**:   
input type file에 처음으로 이미지 파일들을 fileReader로 읽을 때는 분명 문제가 없었다.    
그런데 두 번째, 세 번째 이미지 파일들을 로드 할 때   
자꾸만 첫 번째 로딩 때 얻은 이미지 파일들이 photo 클래스의 img에 떴다.   
![image](https://github.com/APPS-sookmyung/2023-BirdieBuddy/assets/102286920/b677ec97-8fcc-43b6-a6e1-24677edde013)  
<br> 
**해결책**:   
$(".file").value = ''  
<br>
https://stackoverflow.com/questions/65921423/js-filereader-duplicating-itself-with-previous-values
> Basically we should only create the input once and add onchange event once, then just reuse it.   
>Then, everytime handleImage is called, we first clear **what's inside of _file_** before opening the file dialog for new selection.   
```javascript
//target 안에 e.target이라는 형태로 input type='file' 오브젝트가 전달됨
function changePhoto(target){
     //...생략
     target.value = '';
}
```
<br>
### 왜 자꾸 이전 file 인터렉트에서 얻은 이미지 파일들이 다시 나타날까?

 