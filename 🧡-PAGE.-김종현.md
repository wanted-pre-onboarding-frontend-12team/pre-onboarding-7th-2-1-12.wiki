- [ ] 질환명 검색시 API 호출 통해서 검색어 추천 기능 구현
  - [ ] 사용자가 입력한 텍스트와 일치하는 부분 볼드처리
   
  - [x] 검색어가 없을 시 “검색어 없음” 표출
   + 삼항연산자를 통해 받아온 데이터가 없을 경우 일치하는 검색어가 없다는 안내메세지 렌더링
 
 ```tsx 
  {cacheData ? (
	<>
	 <div className="keywordDiv">
	  <img src="https://cdn1.iconfinder.com/data/icons/hawcons/32/698627-icon-111-search-256.png"></img>
	   <p>{keyword}</p>
	 </div>
	   <p className="title">추천검색어</p>
	 </>
        ) : (
	   <p className="noDataByKeword">일치하는 검색어가 없습니다.</p>
	)}
```

- [ ] API 호출 최적화
  - [ ] API 호출별로 로컬 캐싱 구현
  - [x] 입력마다 API 호출하지 않도록 API 호출 횟수를 줄이는 전략 수립 및 실행
    + 디바운스 유틸함수를 만들고, 인풋창에 입력한 keyword에 바인딩하는 방식으로 API 호출 횟수를 줄이는 전략 실행
    + API 요청하는 로직에 디바운싱하는 방법 대신 인풋값에 디바운싱한 이유는 키보드 입력값을 모두 입력받는 것이 비효율적이라고 판단했기 때문
```tsx
import { useEffect, useState } from 'react';

const useDebounce = (value: string, delay: number) => {
	const [debouncedValue, setDebouncedValue] = useState(value);

	useEffect(() => {
		const timer = setTimeout(() => {
			setDebouncedValue(value);
		}, delay);

		return () => {
			clearTimeout(timer);
		};
	}, [value]);

	return debouncedValue;
};

export default useDebounce;
```
```tsx
const debouncedKeyword = useDebounce(keyword, 500);
```

  - [x] API를 호출할 때 마다 console.info("calling api") 출력을 통해 콘솔창에서 API 호출 횟수 확인이 가능하도록 설정

<img width="643" alt="스크린샷 2022-11-11 오전 2 39 43" src="https://user-images.githubusercontent.com/108744804/201167655-15ca958b-11aa-4297-a705-3c6a72dd2c6b.png">


- [ ] 키보드만으로 추천 검색어들로 이동 가능하도록 구현


- [x] 검색 사이트 UI 구현

<img width="1439" alt="스크린샷 2022-11-11 오전 2 40 42" src="https://user-images.githubusercontent.com/108744804/201167811-5b951577-2390-4db1-9f4f-d72cbb16cfa2.png">

