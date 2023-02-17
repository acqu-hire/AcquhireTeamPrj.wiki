## 디렉토리 구조
![image](https://user-images.githubusercontent.com/117618309/219660738-4c20acb7-bee6-4fb7-9d85-928b35622080.png)


## 레이아웃
- header
- section(body)
- footer

## 코드구성
- header와 footer는 모든페이지에 반복되기 때문에 jsp 태그를 이용한다.
- header에 공통적으로 사용되는 변수나 외부 연결 스크립트,css,라이브러리 등의 코드를 작성한다.
- 특정 페이지에서만 필요한 외부링크는 해당링크에 추가한다. (불필요한 외부링크를 통한 리소스 다운로드 방지)
```
// jsp페이지 상단
<%@ include file="include/header.jsp" %>
...
// jsp페이지 하단
<%@ include file="include/footer.jsp" %>
```