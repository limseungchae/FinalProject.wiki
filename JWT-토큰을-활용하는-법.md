안녕하세요, hideonbush3 입니다.

[저번 위키](https://github.com/limseungchae/FinalProject/wiki/%EC%B9%B4%EC%B9%B4%EC%98%A4-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4)에서는 카카오 로그인을 성공하고 jwt 토큰을 프론트로 전달하는 과정을 설명했습니다.

이번 위키에서는 전달받은 jwt 토큰을 사용하는 방법을 설명합니다.

jwt 토큰을 요청 헤더에 담아서 해당 유저의 정보를 MEMBER 테이블에서 조회하고

그것을 페이지에 표시하는 것을 간단한 예제로 보여드리겠습니다.

로컬 저장소에 저장했던 토큰의 유무에 따라 페이지 헤더에 로그인, 로그아웃 버튼을 나타내서

로그온, 오프 상태를 표시하는 법은 header.jsx 에서 확인할 수 있습니다. 그것을 참고 바랍니다.
## 토큰을 사용해서 로그온 상태의 유저 정보 가져오기
코드가 길지않아서 전체 코드를 보여드리겠습니다.
```javascript
import axios from "axios";
import { useEffect, useState } from "react";

export default function UseAuthenticatedUserInfo() {
    const token = localStorage.getItem("ACCESS_TOKEN");

    const [userInfo, setUserInfo] = useState({});

    // 유저 정보 요청
    useEffect(() => {
        const fetchUserInfo = async () => {
            try {
                const response = await axios.get("http://localhost:8080/test/user", {
                    headers: {
                        Authorization: `Bearer ${token}` // 토큰을 요청 헤더에 첨부합니다.
                    }
                });

                const userData = response.data;  // 응답에서 유저 정보 추출
                setUserInfo(userData);           // 유저 정보를 userInfo에 저장
            } catch (error) {
                console.error("유저 정보 요청 실패:", error);
            }
        };

        fetchUserInfo().then(r => r);
    }, [token]);

    return (
        <div>
            <div>{userInfo.mbno}</div>
            <div>{userInfo.kakaoid}</div>
            <div>{userInfo.nickname}</div>
            <div>{userInfo.email}</div>
            <div>{userInfo.regdate}</div>
        </div>
    );
}

```

<br>
<br>
헤더에 토큰을 담아서 /test/user 로 요청을 합니다.

```java
@RestController
public class UseAuthenticatedUserInfo {

    @Autowired
    private UserService ussrv;

    @GetMapping("/test/user")
    public ResponseEntity<?> readUserInfo(@AuthenticationPrincipal String mbno){
        User user = ussrv.readUser(mbno);

        return ResponseEntity.ok().body(user);
    }
}

```

<br>
<br>

해당 엔드포인트를 처리하는 컨트롤러가 readUserInfo 메서드를 실행시킵니다.
 
근데 뜬금없이 매개변수로 @AuthenticationPrincipal String mbno 라고 들어가있네요.

### 서블릿 필터, 스프링 시큐리티

JwtAuthenticationFilter 라는 서블릿 필터 클래스를 작성했었습니다.

스프링에서 어플리케이션이 실행되는 과정은 요청을 하게되면 서블릿 컨테이너로 해당 요청이 들어가고

그것이 디스패처 서블릿으로 들어가게 됩니다.

그리고 비즈니스 로직이 수행되고 요청의 응답으로 반환됩니다.

서블릿 필터란 디스패처 서블릿이 실행되기전 실행되는 서블릿입니다.

서블릿 필터를 작성했으니 서블릿 컨테이너에게 이 필터를 사용하라고 알려줘야 합니다.

스프링을 사용할 경우 web.xml에 그것에 대해 작성을 해야합니다.

스프링 부트를 사용할땐 스프링 시큐리티를 사용합니다.

WebSecurityConfig 라는 클래스에서 스프링 시큐리티 설정을 하고 필터를 등록합니다.

그럼 모든 API 요청마다 디스패처 서블릿으로 들어가기전 JwtAuthenticationFilter를 거치게 됩니다.

<br><br>

#### JwtAuthenticationFilter 프로세스

요청 헤더에서 토큰을 추출하는 parseBearerToken 메서드가 실행됩니다.

토큰 값이 존재할경우 validateAndGetUserId() 메서드의 인자로 토큰 값을 지정하고 호출합니다.

유효한 토큰일 경우 ( 어떤식으로 토큰 유효성을 검증하는지는 맨 아래에 설명해놓겠습니다 알고 싶은 분들은 보시길 )

토큰을 생성하는 create() 에서드에서 setSubject()의 인자로 지정했던 mbno를 반환합니다.

<br>
<br>

UsernamePasswordAuthenticationToken 클래스의 생성자에 해당 mbno를 첫번째 인자로 지정하고 객체를 생성합니다.

이 객체를 securityContext의 setAuthentication() 메서드의 인자로 지정하고 호출하면 인증된 사용자가 됩니다.

<br><br>

### 다시 컨트롤러로..
이제 서블릿 필터를 거쳤으니 요청이 디스패쳐 서블릿 단계로 넘어와서 컨트롤러가 실행됩니다.

UsernamePasswordAuthenticationToken 객체를 생성할때 생성자의 첫번째 매개변수로 mbno를 넣었습니다.

이것이 AuthenticationPrincipal 입니다.

스프링이 /test/user 요청을 처리하는 메서드를 부를때 해당 메서드의 인자로 @AuthenticationPrincipal 이 있다면

UsernamePasswordAuthenticationToken 객체를 가져옵니다.

이 객체에서 AuthenticationPrincipal 즉, mbno를 가져와 컨트롤러 메서드에 자동으로 추가해줍니다.

해당 유저의 데이터를 가져오는 Service, DAO, Repository 는 설명이 필요없을거 같아서 아래에 코드로만 보여드립니다.
#### Service
```java
    @Override
    public User readUser(String mbno) {
        return usdao.selectAuthenticatedUser(mbno);
    }
```

#### DAO
```java
    @Override
    public User selectAuthenticatedUser(String mbno) {
        return userRepository.findByMbno(Long.valueOf(mbno));
    }
```

#### Repository
```java
    User findByMbno(Long mbno);
```
이제 UseAuthenticatedUserInfo 컴포넌트의 내용을 보여주기 위해 라우팅 설정까지 하고 페이지를 열어보면

![image](https://github.com/limseungchae/FinalProject/assets/118585802/9805544e-faab-40d2-b5db-cbeff1032442)

잘 나오네요. 

이런식으로 토큰을 활용하시면 됩니다.

<br>
<br>

## 번외. 토큰 유효성을 검증하는 프로세스
### 토큰 생성과정
#### 1. 헤더.페이로드
jwt 토큰을 생성하면 처음엔 헤더.페이로드 형태로 생성됩니다.

토큰을 생성할때 User 객체중 mbno의 정보를 담아 만들었습니다.

#### 2. 헤더.페이로드.(헤더.페이로드를 전자 서명한 결과)
헤더.페이로드를 시크릿 키로 전자 서명을 합니다. 

그럼 헤더.페이로드.(헤더.페이로드를 전자 서명한 결과) 형태로 바뀝니다.

이것을 편의상 헤더.페이로드.A 라고 하겠습니다.

#### 3. 인코딩
생성된 헤더.페이로드.A를 인코딩 후 반환합니다.

sdj.adfhg7asry873895rt23t.adf09gha23w0 (실제론 이것보다 훨씬 김) =>  인코딩된 최종 토큰입니다.

### 유효성 검증
#### 1. 디코딩
받아온 토큰을 디코딩합니다.

#### 2. 전자 서명
디코딩한 결과중 A 부분은 제외하고 헤더.페이로드만 떼서 시크릿 키로 전자 서명을 합니다.

그럼 헤더.페이로드.B 가 만들어지겠죠?

이 B와 A를 비교해서

일치   => 올바른 토큰

불일치 => 조작된 토큰

으로 판단합니다.

화이팅 하십쇼~!