## 디렉토리 구조
![image](https://user-images.githubusercontent.com/117618309/219695138-6a1880cd-b99d-43eb-8fae-864f28e89e6a.png)

## 코드구성
- form태그 안에 회원가입 정보들은 input태그를 통해 post 방식으로 전송
- 각 가입정보는 jquery를 이용한 유효성 검사(register.js)
- ajax를 이용해 비동기 방식의 중복ID를 체크한다.
- 주소입력은 [공공데이터 포털 행정안전부 주소기반산업지원서비스 주소API](https://business.juso.go.kr/addrlink/main.do?cPath=99MM) 사용

## register_form.jsp 코드
1. id중복체크(ajax)
```html
<form method="post" action="./register">
  <div class="form-group row">
    <input type="text" name="항목" id="항목">
  </div>
...
...
  <div class="form-group row">
    <input type="text" id="id" class="form-control" name="id" placeholder="ID">
  </div>
  <button type="button" class="btn btn-warning" id="dbIdCheck">중복체크</button>
  <input type="hidden" name="idCheck" id="idCheck">
...
```
```js
// register.js 파일
/* 중복체크 확인 */
		if($("#idCheck").val() != 1) {
			alert("아이디 중복체크를 해주세요.");
			$("input[name='id']").focus();
			return false;
		}
...
/* 아이디 중복체크 */
$(function(){
	$("#dbIdCheck").on("click",function() {
		var id = $("#id").val();
		if (id.search(/\s/) != -1) {
			alert("아이디에는 공백이 들어갈 수 없습니다.");
		} else {
			if (id.trim().length != 0) {
				$.ajax({
					url : './idCheck',
					type : 'post',
					data : {id : id},
					dataType : 'json',
					success : function(result) {
						console.log("아이디 값 - " + result);
						if ($.trim(result) == 1) {
							alert("이미 등록된 아이디 입니다.");
							$("#id").focus();
						} else {
							alert("등록할 수 있는 아이디입니다.");
							$("#idCheck").val("1");
							$("#password").focus();
						}
					}
				});
			} else {
				alert("아이디를 입력해주세요.");
			}
		}
	});
})
```
```java
public class MemberController {
  @Autowired
  MemberService service;

  @PostMapping("/idCheck")
  @ResponseBody
  public int idCheck(String id) {
    int result = service.idCheck(id);
    return result;
  }
```
- 중복체크 버튼을 누르면 id값이 "id"인 input태그의 내용을 id변수에 담는다. -> var id = $("#id").val();
- 자바스크립트 search함수를 이용해 정규표현식과 주어진 스트링(id변수의 값)간에 첫번째로 매치되는 것의 인덱스를 반환한다. 찾지 못하면 -1 를 반환한다.
- \s 공백 정규식 -> if (id.search(/\s/) != -1) {
- ajax(비동기) 방식으로 변수 id를 JSON형태로 /idCheck 매핑url을 통해 전송한다.
- 매핑된 Controller를 통해 DB조회 후 결과를 반환한다.
- DB로 조회한 결과(result)가 중복된 아이디가 없을 경우 id값이 "idCheck"인 input태그의 value를 1로 적용한다.
- 유효성 검사를 통해 hidden타입의 input의 id값이 "idCheck"인 값을 확인해 value가 1이 아니면 alert 창을 통해 중복확인을 하도록 한다.

2. 공공데이터포털 주소API
```
<div class="form-group row">
  <label for="address" class="col-md-4 col-form-label text-md-right"><span class="text-danger adr-line">*</span>주소</label>
  <div class="col-md-2">
    <input type="text" id="zipNo" name="zipNo" placeholder="우편번호" class="form-control input-md" readonly>
  </div>
  <div>
    <input type="button" onclick="goPopup();" value="우편번호 찾기" id="findPostalcode">
  </div>
</div>
<div class="form-group row">
<label for="address" class="col-md-4 col-form-label text-md-right"></label>
<div class="col-sm-5">
<input type="text" id="roadAddrPart1" name="roadAddrPart1" placeholder="주소" class="form-control input-md" readonly>
<input type="text" id="addrDetail" name="addrDetail" placeholder="상세주소" class="form-control input-md">
<input type="text" id="roadAddrPart2" name="roadAddrPart2" placeholder="참고항목" class="form-control input-md" readonly>
<input type="hidden" id="address" name="address">
</div>
</div>
```

## 스토리보드
![image](https://user-images.githubusercontent.com/117618309/219698943-5b7a2c1c-be73-4b0b-82e1-1b482bae382e.png)
