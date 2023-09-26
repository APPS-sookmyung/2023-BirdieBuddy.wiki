## 1. input type file 누를 때의 함수
### -file에 어떻게 여러 이미지들을 로딩하나요?
**문제:**   
한 개 말고 여러 이미지들을 로딩하고 싶음  
<br>
**해결책:**  
multiple = "multiple"
```javascript
<input type="file" class="file" multiple="multiple" accept=".jpg, .jpeg, .png">
```
-> 특정 파일 형식만 받고 싶다면 accept=".jpg, .jpeg, .png"처럼 해준다.   
<br>

### -file에서 로딩한 이미지들을 어떻게 읽나요?
**문제:**  
file을 querySelector로 받아내고   
file.files를 하고 console.log()를 하면 url 요소가 없어서   
img src와 연결할 요소가 없다.   
<br>
**해결책:**  
src와 연결할게 없으면 *file.files를 url로 전환*이라도 시켜야한다. 
=> **readAsDataURL()** 메서드를 쓰자    
![image](https://github.com/APPS-sookmyung/2023-BirdieBuddy/assets/102286920/ddb83884-891e-4f89-80a7-6822aa3180a6)   
(사실 addEventListener 말고도 onLoad써도 된다.)
1. new FileReader()을 만든다
2. FileReader이 실행됐을 때 그 결과로 무엇을 할 지가 적힌 함수를 적는다.
3. FileReader의 어떤 기능을 실행시킬 지 정해준다. 
   * readAsArrayBuffer
   * readAsBinaryString
   * readAsDataURL
   * readAsText

```javascript
for (let i=0; i<files.length; i++){
   let reader = new FileReader();
   reader.onload = ()=>{
      data[1].Birds[index].Photos.push(reader.result);
      if (i==0){
         allInitPhotos[index].src = reader.result;
         allInitPhotos[index].style.width = "8vw";
         allInitPhotos[index].style.height = "auto";
      }
   }
   reader.readAsDataURL(files[i]);
}
```

p.s. 이런 filereader의 유의점이 있다. _하나의 filereader에 여러 개의 파일을 읽히지 마라._    
When you drop multiple files, it is probably busy with the first file (and the second crashes).
   
<br>

### -왜 자꾸 이전 file 로딩에서 얻은 이미지 파일들이 다시 나타날까?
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

### -Array 내용 리셋하기   
딱히 문제가 된 건 아니었지만, 그냥 신기해서 필기해본다.  
https://stackoverflow.com/questions/1232040/how-do-i-empty-an-array-in-javascript
```javascript
arrayName = []
```
도 되지만
```javascript
arrayName.length = 0
``` 
역시 가능하다고 한다.    
<br>

### -쉬프트 + 클릭을 file에 하면 file창이 안 뜨게 하려면 어떻게 해야 할까요?
**문제:**    
쉬프트 + 클릭을 file에 하면 해당 사진이 전체화면에 크게 뜨게 하고 싶어서   
file창이 안 뜨게 만들어야 했다. 
<br>
**해결책:**   
![image](https://github.com/APPS-sookmyung/2023-BirdieBuddy/assets/102286920/5f119671-2133-45c9-89c5-e40419a346de)
```javascript
if (e.shiftKey){
     //file창 안 뜨게 만들기
     e.target.disabled = true;

     const imgFullScreen = $("#imgFullScreen")
     imgFullScreen.style.display = "flex";
     $("#fsImg").src = e.target.parentElement.querySelector(".photo").src;
     imgFullScreen.addEventListener("click",()=>{
          //전체화면 이미지를 클릭하면 전체화면 취소를 하고 다시 file창 뜰 수 있게 만들기
          imgFullScreen.style.display = "none";
          e.target.disabled = false;
     })
}
```
<br>

### -어떻게 쉬프트 이벤트를 인식하게 할까?
**문제:**  
쉬프트 + 클릭을 file에 하면 해당 사진이 전체화면에 크게 뜨게 하고 싶어서  
쉬프트를 인식하게 하고 싶음
<br>

**해결책:**  
https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/shiftKey
$('className').addEventListener("click", (e)=>{**e.shiftKey**})    
-> Returns boolean

```javascript
$(".add")
    .addEventListener("click",(e)=>{
        //...생략
        if (e.target.className == "file"){    
            changePhoto(e.target);
            //왼쪽 쉬프트 누르고 파일 버튼 누르면 전체 화면 뜨는 코드
            if (e.shiftKey){
                //...
                })
            }
        }
```

<br>

### -아주 예쁜 팝업창 만들기
```css
position: fixed;
top: 50%;
left: 50%;
transform: translate(-50%, 50%);
```
그렇지만 우리 전체 화면 이미지 보는 팝업창은   
말 그대로 "전체 화면"을 차지할 것이라   
top 다음의 코드들은 굳이 쓰지 않았다. 


 