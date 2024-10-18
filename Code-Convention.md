Pascal Case : ”MyName”, 일반적으로 클래스명, Exception에 자주 사용

camelCase : ”myName”, 변수, 함수, 메서드 등등에 자주 사용

snake_case : ”my_name”, 변수, 함수, 메서드 등등에 자주 사용

kebab-case : ”my-name”, 파일, 폴더 명에 주로 사용

UPPER_CASE : “MY_NAME”, 상수 변수에 주로 사용

1. 기본적으로 변수, 함수, 메서드 명은 `camelCase`로 작성하기!
2. 메서드 명은 기본적으로 동사 + 명사 형태로 작성하기! 
    
    예: `getSchedule`, `getSchedules`, `getAllSchedule`
    
3. Boolean타입 변수는 `is`를 붙여서 작성하기
    
    예: `isEmpty`, `isSchedule`, `isScheduleEmpty` 
    
4. 들여쓰기는 tab으로만 사용하기
5. 괄호에 대해서는 다음과 같이 작성하기
    
    `if {`
    
    `return a;`
    
    `}`
    
6. 코드 길이가 너무 길어질 경우 나누어서 쓰기
    
    `schedule.getAssignedUsers()`
    
    `.stream()`
    
    `.map(AssignedUsersResponseDto::new)`
    
    `.toList());`
    
7. 주석의 경우
    1. // : 한 줄 짜리에 사용
    2. /**/ : 여러 줄에 사용 (`ctrl+shift+/` 로 전체 주석이 가능하다!)

친구의 게시물 조회

1. 데이터베이스 명, 테이블 명, 컬럼 명은 snake_case로 작성
2. uri 작성시에 동사를 사용해서는 안되고 대문자 안됨, 길어지면 ‘-’ 사용하여 구분하기
    
    예: /api/users/getusername 아니면 /api/users/get-username 둘 중 하나의 형식으로
    
3. REST API 작성 시에 복수형으로 작성하기
    
    예: (POST) /api/users , (GET) /api/users/{id}