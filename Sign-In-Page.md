## 커서 색깔 바꾸기
**caret-color**
```css
#id, #pw{
    /*불필요한 내용 생략*/
    caret-color: white;
}
```
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/caret-color">참고</a>

---
## backdrop-filter
Applies graphical effects
1. blur
2. filter (color shifting) - invert, sepia, 
```css
backdrop-filter: blur(5px);
backdrop-filter: invert(80%);
backdrop-filter: sepia(90%);
```
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter">참고</a>

---
## input 상자 outline 지우기     
문제: 아무리 input을 담고 있는 container을 예쁘게 꾸며봤자 input 상자를 클릭하면     
![image](https://github.com/APPS-sookmyung/2023-BirdieBuddy/assets/102286920/dc32ab10-fbe8-4bf1-a9cb-ff6485dd6d8f)     
이런 식으로 검정색으로 나 여기있오~~ 를 한다.    
이때, input 상자 누른(focus된) 상태와 안 누른 상태를 다르게 처리해줘야 한다.      
```css
#id, #pw{
    /*불필요 생략*/
    background: transparent;
    border:none;
}
#id:focus, #pw:focus{
    background: transparent;
    outline-width: 0;
}
```     
그냥 있는 그대로의 상태는 **border:none;** 으로 처리해도 좋지만,     
focus된 상태의 input 상자는 <a href="https://developer.mozilla.org/en-US/docs/Web/CSS/outline-width">outline-width: 0;</a>으로 처리해줘야 한다.     
border와 outline 차이는 다음과 같다:     
> An outline is a line that is drawn around an element, outside the border.       

그렇다. border 밖에 위치한 녀석이 outline인 것이다. input 상자가 focus되면 border이 생기는 게 아니라 outline이 생기는 모양인가 보다.

---
## 클릭할 시 사라지는 placeholder
```html
<div class="textborder">
    <input type="text" id="id" autocomplete="off" placeholder="Email" style="color:white">
</div>
<div class="textborder">
    <input type="password" id="pw" autocomplete="off" placeholder="Password" style="color:white">
</div>
```
```css
input::placeholder{
    color: white;
}
input:focus::placeholder {
    color: transparent;
}
```
placeholder이라는 pseudo element가 존재해서 css 내에서 다 해결 가능하다

---
## 다른 오브젝트를 클릭했는데 이 오브젝트에 애니메이션 부여하고 싶다!
에잇! 물론 js로 애니메이션 가능하지만 css에서 애니메이션 만들어서 편하게 이 오브젝트에 때다 붙여버리고 싶다~ 하면     
이미 만들어진 prefab 애니메이션을 html에 사용하지 않은 class에 부여하고    
js에서 단순히 "이 오브젝트"의 classList에 해당 class를 add 해주면 완료!
```html
<img src="./img/leaf.png" class="leaf" id="leftLeaf">
<img src="./img/leaf2.png" class="leaf" id="rightLeaf">
```
```css
#leftLeaf{
    transform-origin: bottom left;
    transform: rotate(-90deg);
    left:0;
    bottom: 0;
}
#rightLeaf{
    transform-origin: bottom right;
    transform: rotate(90deg);
    right: 0;
    bottom: 0;
}
.leftLeafAppear{
    animation: leftLeafAni 3s forwards;
}
.rightLeafAppear{
    animation: rightLeafAni 3s forwards;
}
@keyframes leftLeafAni{
    0%{
        transform: rotate(-90deg);
    }
    20%{
        transform: rotate(0deg);
    }
    80%{
        transform: rotate(0deg);
    }
    100%{
        transform: rotate(-90deg);
    }
}
@keyframes rightLeafAni{
    0%{
        transform: rotate(90deg);
    }
    20%{
        transform: rotate(0deg);
    }
    80%{
        transform: rotate(0deg);
    }
    100%{
        transform: rotate(90deg);
    }
}
```
```js
button.addEventListener("click",()=>{
    leftLeaf.classList.add("leftLeafAppear");
    rightLeaf.classList.add("rightLeafAppear");
    setTimeout(function () {
        location.href = "../EncyclopediaPage/encyclopedia.html";
    }, 3000);
})
```


