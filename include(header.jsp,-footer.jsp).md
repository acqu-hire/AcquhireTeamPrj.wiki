## ✔️디렉토리 구조
![image](https://user-images.githubusercontent.com/117618309/219660738-4c20acb7-bee6-4fb7-9d85-928b35622080.png)

## ✔️코드구성
- header와 footer는 모든페이지에 반복되기 때문에 jsp 태그를 이용한다.
- header에 공통적으로 사용되는 변수나 외부 연결 스크립트,css,라이브러리 등의 코드를 작성한다.
- 특정 페이지에서만 필요한 외부링크는 해당링크에 추가한다. (불필요한 외부링크를 통한 리소스 다운로드 방지)
```jsp
// jsp페이지 상단
<%@ include file="include/header.jsp" %>
...
// jsp페이지 하단
<%@ include file="include/footer.jsp" %>
```

### 📌header.jsp 코드
1. ${contextPath}
```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>

<c:set var="contextPath" value="${pageContext.request.contextPath}" />
...
<script src="${contextPath}/resources/js/jquery-3.5.1.min.js" type="text/javascript"></script>
<script src="${contextPath}/resources/js/bootstrap.min.js" type="text/javascript"></script>
```
- context이름을 상대주소로 사용하기 위해 사용
- 상대주소이기 때문에 context 이름이 변경되어도 수정할 필요가 없다.

2. ${url}
```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/functions" prefix="fn" %>
<c:set var="url_" value="${requestScope['javax.servlet.forward.servlet_path']}" />
<c:set var="url" value="${fn:toLowerCase(url_)}" />
```
- reqeust객체의 URL값을 가져옴 -> ${requestScope['javax.servlet.forward.servlet_path']}
- jstl functions 태그를 이용해 가져온 url(매핑주소)을 소문자로 바꿈

3. 세션
```jsp
<c:choose>
  <c:when test="${!empty sessionScope.id}">
    <li class="nav-item">
      <a class="nav-link ${fn:contains(url ,'notice')?'active':''}" href="<c:url value='/notice/select_all_view'/>">공지사항</a>
    </li>
    <li class="nav-item">
      <a class="nav-link ${fn:contains(url ,'qna')?'active':''}" href="<c:url value='/QnA/list' />">QnA</a>
    </li>
    <li class="nav-item">
      <a class="nav-link ${fn:contains(url ,'event')?'active':''}" href="<c:url value='/Event/list' />">이벤트</a>
    </li>
    <li class="nav-item">
      <a class="nav-link ${fn:contains(url ,'community')?'active':''}" href="<c:url value='/community/list' />">커뮤니티</a>
    </li>
    <li class="nav-item dropdown">
      <a class="nav-link dropdown-toggle" href="#" role="button" data-toggle="dropdown">
        ${sessionScope.name}님
      </a>
    <div class="dropdown-menu">
      <a class="dropdown-item" href="<c:url value='/member/detail?id=${sessionScope.id}'/>">회원정보</a>
        <div class="dropdown-divider"></div>
      <a class="dropdown-item" id="logout" href="#">로그아웃</a>
    <c:if test="${sessionScope.id == 'admin'}">
      <a class="dropdown-item" href="#"><i class="fa-solid fa-user-tie"></i>관리자 페이지</a>
    </c:if>
    </div>
    </li>
  </c:when>
  <c:otherwise>
    <li class="nav-item">
      <a class="nav-link ${fn:contains(url ,'notice')?'active':''}" href="<c:url value='/notice/select_all_view'/>">공지사항</a>
    </li>
    <li class="nav-item">
      <a class="nav-link ${fn:contains(url ,'qna')?'active':''}" href="<c:url value='/QnA/list' />">QnA</a>
    </li>
    <li class="nav-item">
      <a class="nav-link ${fn:contains(url ,'event')?'active':''}" href="<c:url value='/Event/list' />">이벤트</a>
    </li>
    <li class="nav-item">
      <a class="nav-link ${fn:contains(url ,'community')?'active':''}" href="<c:url value='/community/list' />">커뮤니티</a>
    </li>
    <li class="nav-item">
      <a class="nav-link ${fn:contains(url ,'register')?'active':''}" href="<c:url value='/member/register'/>">회원가입</a>
    </li>
    <li class="nav-item">
      <a class="nav-link ${fn:contains(url ,'login')?'active':''}" href="<c:url value='/login/login'/>">로그인</a>
    </li>
  </c:otherwise>
</c:choose>
```
- jstl core 라이브러리의 choose태그를 이용해 session에 키 "id"를 확인하여 로그인 여부를 확인해 메뉴구성을 달리한다.
- 앞서 저장한 URL(매핑주소)에 메뉴명이 포함되었을시 활성화(active) -> ${fn:contains(url ,'notice')?'active':''}
- 세션 키 "id"의 값이 "admin"일 경우 관리자 페이지 드롭다운 메뉴가 생긴다. -> <c:if test="${sessionScope.id == 'admin'}">(관리자 페이지 미구현)
### 📌footer.jsp 코드
- 회사나 단체의 정보와 저작권 등을 표시
```jsp

	<!-- Footer -->
<hr>
<footer class="page-footer font-small teal pt-2">

	<!-- Footer Text -->
  <div class="container-fluid text-center text-md-center">

	<!-- Grid row -->
	<div class="row">

	<!-- Grid column -->
	  <div class="col-md-5 mx-auto">

	<!-- Content -->
	    <h5 class="text-uppercase font-weight-bold">Enjoy Life</h5>
		  <p>
			<small> 
			  Team Acquhire <br> 
			  25, Sinheung-ro 258beon-gil, Uijeongbu-si, Gyeonggi-do, Republic of Korea<br> 
			  business license number : 111-00-22222<br> 
			  day off : <font color="red">SAT,SUN</font><br>
			  tel : 031-0000-0000<br>
			</small>
		  </p>

		</div>
	  </div>
	<!-- Grid row -->

  </div>
	<!-- Footer Text -->

	<!-- Copyright -->
  <div class="footer-copyright text-center py-3">
    © 2020 Copyright: <font color="blue"><b>Team Acquhire</b></font>
  </div>

</footer>
```