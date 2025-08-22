### 1. 회원가입 시 500 에러 발생
<details>
<summary>문제 상황</summary>
회원가입 요청 시, 내부 로직은 정상적으로 실행되었지만 클라이언트에서는 아래와 같은 응답을 받음<br>

<code> {
"success" : false,
"data" : null,
"code" : "E999,
"message" : "의도하지 않은 오류가 발생하였습니다.",
"status" : 500
}
</code>
</details>
<details> 
<summary> 원인 분석</summary>
JPA는 findBy... 쿼리 메서드를 사용할 때 반환 타입으로 boolean을 허용하지 않음<br>
반환 타입이 Users, Optional<Users>여야 함<br>
boolean으로 선언 시 내부적으로 타입 매핑 실패로 런타임 예외 발생<br>
결국 500 Internal Server Error 응답 발생<br>
</details>