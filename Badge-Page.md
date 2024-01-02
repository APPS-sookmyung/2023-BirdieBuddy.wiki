## 화면 크기에 따른 폰트 크기 조절
> 문제: 화면 크기를 작게 하면
> 1. width가 픽셀로 고정되어 있을 시, 폰트가 부모를 뚫고 지나감
> 2. 폰트가 화면 크기에 비해 너무 커 보임
> 3. 자꾸 @media screen and (max-width:1200px){}

1번 문제는 width: <a href="https://developer.mozilla.org/en-US/docs/Web/CSS/fit-content">fit-content</a>하면 되지만,     
2번 문제는 저 방법으로 해결되지 않는다.     
이는 다른 해결 방법이 있는데:     

**clamp:**     
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/clamp">clamp</a>는 화면 크기에 따라 폰트를 자동으로 크기 조절 해 준다.    
```css
font-size: clamp(1rem, 2.5vw, 2rem); 
/*clamp(min, val, max) 형식*/
```

---
## postion: relative 전제 조건
부모가 positon: static만 아니면 된다.    
이때 relative의 시작점은 부모 위치이다.     

> static: 기준 없음 (배치 불가능 / 기본값)     
> relative: 요소 자기 자신을 기준으로 배치     
> absolute: 부모(조상) 요소를 기준으로 배치     
> fixed: 뷰포트 기준으로 배치     
> sticky: 스크롤 영역 기준으로 배치   

---
## Scrollbar 꾸미기
```css
#main::-webkit-scrollbar { 
    display: none;  /* Safari and Chrome */
}
```  
> Note: The ::-webkit-scrollbar vendor-prefixed pseudo-element is not supported on all browsers (see [Browser compatibility](https://developer.mozilla.org/en-US/docs/Web/CSS/::-webkit-scrollbar#browser_compatibility)). The [scrollbar-color](https://developer.mozilla.org/en-US/docs/Web/CSS/scrollbar-color) and [scrollbar-width](https://developer.mozilla.org/en-US/docs/Web/CSS/scrollbar-width) standard properties may be used as an alternative for browsers that do not support this pseudo-element.      
    
![image](https://github.com/APPS-sookmyung/2023-BirdieBuddy/assets/102286920/72177c18-87ff-4042-95c3-f218f88d6754)             
1) ::-webkit-scrollbar : 스크롤바 전체     
2) ::-webkit-scrollbar-thumb : 드래그 가능한 스크롤 핸들 막대     
3) ::-webkit-scrollbar-track : 스크롤바 트랙 (스크롤이 움직이는 영역 / 스크롤 진행률 표시줄)     
4) ::-webkit-scrollbar-button : 스크롤바의 방향 버튼 (= 위/아래 표시 화살표)     
5) ::-webkit-scrollbar-track-piece : 스크롤 진행률 표시줄에서 스크롤 핸들 막대 부분을 제외한 남은 빈 공간     
6) ::-webkit-scrollbar-corner : 수평/수직 스크롤 막대가 만나는 스크롤 막대의 하단 모서리     
7) ::-webkit-resizer : 요소의 하단 모서리에 나타나는 크기 조정 핸들     

-webkit-scrollbar 선택자에 대해선 IE와 파이어폭스 제외한 주요 최신 브라우저 모두 지원한다고 보면 된다. 사람들이 가장 많이 사용하는 브라우저를 뽑는다면 크롬과 엣지, 웨일 일테니 스크롤바를 스타일링 할 경우가 생길경우 왠만하면 이 속성을 이용하면 된다.

<a href="https://inpa.tistory.com/entry/CSS-🌟-스크롤-바Scrollbar-꾸미기-속성-총정리">출처1</a>
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/::-webkit-scrollbar">출처2</a>

---
## CSS Variables (Value of Custom Variable)     
### HTML에서 variable 값 정의해주기
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/var">var()</a>   
```html
<div class="shelfLine hidden" style="--order:1"></div>
<div class="shelfLine hidden" style="--order:2"></div>
```
```css
.hidden{
    transform:translateY(100%);
    animation: slideIn 1s calc(200ms*var(--order)) forwards;
}
```
### CSS 내에서 Global Variable처럼 사용하기   
```css
:root {
  --blue: #1e90ff;
  --white: #ffffff;
}

body { background-color: var(--blue); }

h2 { border-bottom: 2px solid var(--blue); }

.container {
  color: var(--blue);
  background-color: var(--white);
  padding: 15px;
}

button {
  background-color: var(--white);
  color: var(--blue);
  border: 1px solid var(--blue);
  padding: 5px;
}
```
이때 :root는 생전 처음 보는 pseudo-class이다.      
[:root](https://developer.mozilla.org/en-US/docs/Web/CSS/:root)
Represents an element that is the root of the document. In HTML this is usually the <html> element.

> Pseudo-class:      
A CSS pseudo-class is a keyword, preceded by a colon (:), added to the end of selectors to specify you want to style the selected elements, and only when they are in certain state. For example, you might want to style an element only when it is being hovered over by the mouse pointer, or a checkbox when it is disabled or checked, or an element that is the first child of its parent in the DOM tree.     
Examples:     
:active     
:checked     
:nth-child()     
:first     
:hover     
     
> Pseudo-elements ::       
Pseudo-elements are very much like pseudo-classes, but they have differences. They are keywords, this time preceded by two colons (::), that can be added to the end of selectors to select a certain part of an element.     
Examples:     
::after     
::before     
::first-letter      
::first-line     
::selection     
::backdrop     

<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes">참고1</a>   <a href="https://stackoverflow.com/questions/41867664/what-is-the-difference-between-pseudo-classes-and-pseudo-elements">참고2</a>

---
## CSS 내에서 계산하기
**calc()**
```css
.hidden{
    transform:translateY(100%);
    animation: slideIn 1s calc(200ms*var(--order)) forwards;
}
```
내 실제 코드에서 가져온 녀석이다.     
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/calc">calc()</a> lets you perform calculations when specifying CSS property values.
     
ps. Animation에서 만약 애니메이션 결과 위치에 오브젝트가 자리 잡았으면 한다면 animation: **forwards**를 하자!

---

## 화면 스크롤/view에 따라 애니메이션 부과

1. animation-timeline     
```css
/* Keyword */
animation-timeline: none;
animation-timeline: auto;

/* Single animation named timeline */
animation-timeline: --timeline_name;

/* Single animation anonymous scroll progress timeline */
animation-timeline: scroll();
animation-timeline: scroll(scroller axis);

/* Single animation anonymous view progress timeline */
animation-timeline: view();
animation-timeline: view(axis inset);

/* Multiple animations */
animation-timeline: --progressBarTimeline, --carouselTimeline;
animation-timeline: none, --slidingTimeline;

/* Global values */
animation-timeline: inherit;
animation-timeline: initial;
animation-timeline: revert;
animation-timeline: revert-layer;
animation-timeline: unset;
```
대충 정리하자면
- animation-timeline: scroll();은 부모(scroll 당하는 container)에게 scroll-timeline-name을 정해주고, 자식(animation 당하는 object)에서 animation-timeline으로 부모에서 정한 scroll timeline 이름을 사용해서 애니메이션을 부여하는 원리이다.   
```css
#parent {
  overflow-y: scroll;
  scroll-timeline-name: --squareTimeline;
}
#child {
  /*불필요 내용 생략*/
  animation-name: rotateAnimation;
  animation-duration: 1ms; /* Firefox requires this to apply the animation */
  animation-direction: alternate;
  animation-timeline: --squareTimeline;
  position: absolute;
  bottom: 0;
}
```
- 이때, scroll-timeline-name을 굳이 안 정해줘도 되는 방법이 있다!     
그냥 자식(animation 당하는 녀석)한테 **scroll(block nearest)**하면 된다.
```css
animation-timeline: scroll(block nearest);
```

- 반면 animation-timeline: view();는 부모 같은 거 상관 없이 animation 대상이 "view"한지 안 한지 확인하면서 애니메이션 부여하는 것이기 때문에 그 대상한테만 css 코드를 적어준다. 이때, 애니메이션 대상한테 view-timeline-name을 해서 이름을 붙이고 바로 animation-timeline에서 사용해준다.    
```css
.animation {
  view-timeline-name: --subjectReveal;
  animation-timeline: --subjectReveal;

  animation-name: appear;
  animation-fill-mode: both;
  animation-duration: 1ms; /* Firefox requires this to apply the animation */
}
```

- view()에서 이름을 굳이 적고 싶지 않다면:     
```css
.animation {
  animation-timeline: view();

  animation-name: appear;
  animation-fill-mode: both;
  animation-duration: 1ms; /* Firefox requires this to apply the animation */
}
```
     
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timeline">참고</a>
     
2. animation-range     
https://scroll-driven-animations.style/tools/view-timeline/ranges/#range-start-name=cover&range-start-percentage=5&range-end-name=cover&range-end-percentage=100&view-timeline-axis=block&view-timeline-inset=0&subject-size=smaller&subject-animation=reveal&interactivity=clicktodrag&show-areas=yes&show-fromto=yes&show-labels=yes     
이거 보고 연구하자
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/animation-range">참고</a>


