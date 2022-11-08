## 컴포넌트 최적화 & 렌더링 속도 개선하기

### 전체 페이지 구성

<table>
  <tr>
    <td align="center"><img width='60%' src="https://user-images.githubusercontent.com/40523487/199995573-1a5f71cb-10d3-4a9e-8fbc-fc228c239a17.gif" alt="confirmLook" /><p><b> 검색하기 🚓</b></p><sub><b>차량 목록 페이지(`초기 렌더링 페이지`)</b></sub></td>
     <td align="center"> <img width='60%' src="https://user-images.githubusercontent.com/40523487/199990979-3ebd1446-7e51-48fa-ba40-68e1761ad9b1.gif" alt="makeLook" /><p><b> 상세 보기 🚗</b></p><sub><b>차량 상세 페이지</b></sub></td>
  </tr>
</table>

### 개선전 네트워크 정보(with. 개발자 도구)

`차량 목록 페이지(초기 렌더링 페이지) - 로컬 캐시 적용 X`

<img width="900" alt="image" src="https://user-images.githubusercontent.com/50790145/200529783-ff9efec8-100f-4a7b-9a0f-5a8a3fe4253e.png">

`차량 목록 페이지 -> 차량 상세 페이지 전환 시 - 로컬 캐시 X`

<img width="900" alt="image" src="https://user-images.githubusercontent.com/50790145/200532454-0a4caf22-2b21-45c6-bde4-aa2410b916b5.png">

`차량 목록 페이지(초기 렌더링 페이지) - 로컬 캐시 적용 O`

<img width="900" alt="image" src="https://user-images.githubusercontent.com/50790145/200529899-143ffd70-c47c-438b-b186-d10cae041a67.png">

`차량 목록 페이지 -> 차량 상세 페이지 전환 시 - 로컬 캐시 O`

<img width="900" alt="image" src="https://user-images.githubusercontent.com/50790145/200532755-36728e6f-f068-4769-ba7e-a561c2fbd88a.png">

### 개선전 Google Lighthouse Performance 상황

<img width="500" alt="image" src="https://user-images.githubusercontent.com/50790145/200534816-1581ca0e-1f99-4546-950c-296d199e61f3.png">


## 과제하면서 아하모먼트

### 전역 상태 관리는 무조건 전역 상태관리 라이브러리 or Context API ?

> NO !

+ 쿼리스트링(Query String)
+ 브라우저 스토리지(LocalStorage, SessionStorage)