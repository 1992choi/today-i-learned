## JSP vs Servlet
- Servlet이란?
  - 자바 코드로 작성되어 요청을 처리하는 클래스로, HTML을 만들려면 `System.out.println("<html>...")`처럼 자바 코드 안에 HTML 문자열을 직접 작성(HTML in JAVA)해야 한다.
  - 로직 처리에는 강점이 있지만, 화면(View)을 구성하는 HTML을 자바 코드 문자열로 다뤄야 해서 화면 구조가 복잡할수록 가독성과 유지보수성이 크게 떨어진다.
- JSP(JavaServer Pages)란?
  - HTML 문서 안에 `<% %>`와 같은 스크립트릿 태그로 자바 코드를 블록화하여 삽입한 것(JAVA in HTML)으로, 화면을 표현하는 데 특화되어 있다.
  - 실행되기 전, JSP 컨테이너(웹 컨테이너)에 의해 내부적으로 서블릿 클래스(.java)로 변환되고 컴파일된 뒤 실행된다. 즉 JSP도 결국 서블릿의 한 형태이다.
- 등장 배경과 발전
  - 초기에는 서블릿 하나로 로직 처리와 화면 출력을 모두 담당했으나, 화면이 복잡해질수록 자바 코드 속에 섞인 HTML이 가독성을 심하게 해쳤다.
  - 이를 개선하기 위해 화면 표현에 특화된 JSP가 등장했지만, 반대로 JSP 안에 비즈니스 로직(자바 코드)까지 섞어 쓰다 보면 화면과 로직이 뒤섞이는 문제가 다시 발생했다.
  - 이러한 문제를 해결하기 위해 로직 처리는 서블릿(Controller)이, 화면 표현은 JSP(View)가 각자의 역할만 담당하도록 분리한 것이 Model 2(MVC 패턴)이며, 현재 스프링 MVC와 같은 프레임워크의 기본 구조가 되었다.
- 정리
  - Servlet은 로직 처리에 특화되어 있고, JSP는 화면(View) 표현에 특화되어 있다는 점에서 역할이 다르며, 실무에서는 각자의 역할에 맞게 서블릿(Controller)과 JSP/템플릿 엔진(View)을 분리하여 사용하는 것이 일반적이다.
- Ref.
[effiRin](https://velog.io/@effirin/Servlet%EA%B3%BC-JSP%EC%97%90-%EB%8C%80%ED%95%B4)
<br><br><br>



## Servlet과 Servlet 컨테이너
- Servlet(서블릿)이란?
  - 서블릿(Servlet)이란 동적 웹 페이지를 만들 때 사용되는 자바 기반의 웹 애플리케이션 프로그래밍 기술이다.
  - 서블릿은 WAS 내의 서블릿 컨테이너에서 동작하며, 요청(Request)을 받으면 요청에 맞는 로직을 실행하고 클라이언트에게 HTTP 형식으로 응답(Response)하게 된다.
- Servlet(서블릿)의 주요 특징
  - 클라이언트의 요청에 동적으로 응답하는 웹 애플리케이션 컴포넌트이다.
  - HTML, JSON, XML 등 다양한 형태의 동적 콘텐츠를 생성하여 응답한다.
  - JAVA의 스레드를 이용한다.
  - MVC 패턴의 Controller 역할을 맡는다.
- Servlet(서블릿) 동작 과정
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/2efde5cc-ccd1-499e-ac82-3cee4395f600)
    1. 클라이언트 요청
    2. HttpServletRequest, HttpServletResponse 객체 생성
    3. web.xml 또는 애노테이션(@WebServlet) 기반의 매핑 정보를 통해 어느 서블릿에 대해 요청한 것인지 탐색 (Spring MVC에서는 DispatcherServlet이 이 역할을 대신한다.)
    4. 해당하는 서블릿에서 service() 메서드 호출 
    5. doGet() 또는 doPost() 호출 
    6. 동적 페이지 생성 후 ServletResponse 객체에 응답 전송
    7. HttpServletRequest, HttpServletResponse 객체 소멸
- Servlet 컨테이너란?
  - 서블릿을 담고 관리해주는 컨테이너이다.
  - 서블릿 컨테이너는 서블릿 객체를 자동으로 생성, 호출, 종료시켜 준다. 즉, 라이프 사이클을 관리해준다.
- Ref.
[NKLCWDT](https://github.com/NKLCWDT/cs/blob/main/Spring/Servlet.md),
[Song's DLog](https://velog.io/@falling_star3/Tomcat-%EC%84%9C%EB%B8%94%EB%A6%BFServlet%EC%9D%B4%EB%9E%80),
[코드 연구소](https://code-lab1.tistory.com/210)
<br><br><br>



## Session과 Cookie
- Session
  - 저장 위치 : 웹 서버
  - 브라우저를 종료하면 Session ID를 담고 있던 세션 쿠키가 사라져 더 이상 그 세션을 찾을 수 없게 된다. 다만 서버에 저장된 세션 객체 자체는 그 즉시 삭제되는 것이 아니라, 설정된 타임아웃이 지나거나 서버가 명시적으로 무효화(`invalidate()`)할 때 제거된다.
  - 각 클라이언트에 고유 Session ID를 부여하고, 이 Session ID로 클라이언트를 구분한다.
  - 동작 순서
    1. 클라이언트가 페이지를 요청한다.
    2. 서버는 접근한 클라이언트의 Request-Header 필드인 Cookie를 확인하고, 클라이언트가 해당 Session ID를 보냈는지 확인한다.
    3. Session ID가 존재하지 않는다면, 서버는 Session ID를 생성한 후 클라이언트에게 전달한다.
    4. 서버에서 클라이언트로 돌려준 Session ID를 클라이언트가 쿠키로 저장한다.
    5. 클라이언트 접속 시, 세션 쿠키를 이용하여 Session ID 값을 서버에 전달한다.
- Cookie
  - 저장 위치 : 클라이언트(=접속자 PC)
  - 사용자 인증이 유효한 시간을 명시할 수 있으며, 유효 시간이 정해지면 브라우저가 종료되어도 인증이 유지된다.
  - 동작 순서
    1. 클라이언트가 페이지를 요청한다.
    2. 웹 서버는 쿠키를 생성하고 정보를 담은 후 HTTP 화면을 돌려줄 때 같이 클라이언트에게 반환한다.
    3. 클라이언트가 이후 서버에 요청할 때 요청과 함께 쿠키를 전송한다.
    4. 동일 사이트 재방문 시, 클라이언트의 PC에 해당 쿠키가 있을 경우 요청 페이지와 함께 쿠키를 전송한다.
- 쿠키의 주요 보안 속성
  - `HttpOnly` : 자바스크립트(`document.cookie`)로 쿠키에 접근할 수 없게 막는다. XSS 공격으로 스크립트가 삽입되더라도 세션 쿠키를 탈취할 수 없게 되므로, 세션 ID를 담는 쿠키에는 필수적으로 설정해야 한다.
  - `Secure` : HTTPS 연결에서만 쿠키를 전송한다. 평문 HTTP로는 전송되지 않아 중간에서 패킷을 가로채 쿠키를 훔치는 것(스니핑)을 방지한다.
  - `SameSite` : 다른 사이트에서 발생한 요청에 쿠키를 함께 보낼지 제어한다. `Strict`는 외부 사이트에서 온 요청에 쿠키를 아예 보내지 않고, `Lax`는 안전한 최상위 내비게이션(링크 클릭 등)에만 허용하며, `None`은 항상 보내되 `Secure`가 필수다. CSRF 공격을 완화하는 핵심 수단이다.
  - `SameSite`를 생략했을 때의 동작은 브라우저마다 다르다. Chrome·Edge 등 크로미움 계열은 `Lax`를 기본값으로 적용하지만 모든 브라우저가 그렇지는 않으므로, 브라우저 기본값에 기대지 말고 **명시적으로 설정하는 것**이 안전하다.
  - `Domain`/`Path` : 쿠키가 전송될 범위를 제한한다. 불필요하게 넓게 열어두면 서브도메인 간 쿠키 노출 위험이 생긴다.
  - `Expires`/`Max-Age` : 만료 시점을 지정한다. 설정하지 않으면 브라우저 종료 시 사라지는 세션 쿠키가 된다.
  - (XSS·CSRF 공격 자체의 동작 원리는 아래 `웹 보안 취약점` 항목에서 정리한다.)
- 세션 방식(Stateful) vs 토큰 방식(Stateless)
  - 세션은 인증 상태를 **서버가 저장**하고 클라이언트는 Session ID만 들고 다닌다. 반면 JWT 같은 토큰 방식은 인증 정보를 **토큰 자체에 담아** 클라이언트가 보관하므로 서버가 상태를 저장하지 않는다. (토큰 구조와 검증 방식은 아래 `JWT` 항목 참고)
  - 서버 확장성 : 세션은 서버 메모리에 상태가 있어 서버를 여러 대로 늘리면 "A 서버에서 로그인했는데 B 서버로 요청이 가면 세션이 없는" 문제가 생긴다. 토큰 방식은 어느 서버로 요청이 가도 토큰만 검증하면 되므로 수평 확장에 유리하다.
  - 세션의 확장 문제를 푸는 방법으로는 특정 사용자를 항상 같은 서버로 보내는 Sticky Session, 서버 간에 세션을 복제하는 세션 클러스터링, 그리고 Redis 같은 **외부 세션 저장소를 두는 방식**(가장 일반적)이 있다.
  - 즉시 무효화 : 세션은 서버가 들고 있으므로 삭제하면 즉시 로그아웃·강제 탈퇴가 반영된다. 반면 JWT는 발급된 토큰을 서버가 회수할 수 없어, 만료 시간을 짧게 두고 Refresh Token으로 갱신하거나 별도의 블랙리스트를 관리해야 한다. 이 "무효화 문제"가 토큰 방식의 가장 큰 약점이다.
  - 저장 위치의 보안 : 토큰을 `localStorage`에 저장하면 XSS로 탈취될 수 있어, `HttpOnly` 쿠키에 담는 방식이 더 안전하다고 평가된다. 다만 쿠키에 담으면 CSRF 대비가 필요해져 `SameSite` 설정이 중요해진다.
- Ref.
[bolee](https://velog.io/@octo__/%EC%BF%A0%ED%82%A4Cookie-%EC%84%B8%EC%85%98Session)
<br><br><br>



## Framework와 Library
- Framework
  - 뼈대가 되는 부분을 미리 구현한 클래스, 인터페이스, 메서드 등의 집합체이다.
  - 개발자가 소프트웨어를 개발함에 있어 코드를 구현하는 개발 시간을 줄이고, 코드의 재사용성을 증가시키기 위하여 클래스 묶음이나 뼈대, 틀을 제공하는 것을 말한다.
  - Framework의 특징
    - 개발자가 따라야 하는 가이드를 제공한다.
    - 개발할 수 있는 범위가 정해져 있다.
    - 정형화되어 있어 일정 수준 이상의 품질을 기대할 수 있다.
- Library
  - 자주 쓰일 만한 기능들을 따로 구현하여 모아 놓은 클래스의 집합체이다.
- 차이점
  - Framework와 Library의 차이는 제어 흐름에 대한 주도성이 누구에게 있는가에 있다.
  - 프레임워크는 그 스스로 제어 흐름의 주도성을 갖는 반면, 라이브러리는 개발자가 가지고 있다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/9cfbb7e6-9208-4f54-b6f2-4fd7121d0bb3)
- Ref.
[Coding Planet](https://sharonprogress.tistory.com/169)
<br><br><br>



## 스프링 개념
- 스프링이란?
  - 자바 엔터프라이즈 개발을 편하게 해주는 오픈소스
  - 경량급 애플리케이션 프레임워크
- 특징
  - 경량 컨테이너로서 자바 객체를 직접 관리한다.
    - 객체 생성, 소멸과 같은 라이프 사이클을 관리하며 스프링으로부터 필요한 객체를 얻어올 수 있다.
  - 스프링은 Plain Old Java Object 방식의 프레임워크이다.
    - 일반적인 J2EE 프레임워크와 비교해봤을 때, 구현을 위하여 특정 인터페이스를 구현하거나 상속받을 필요가 없기 때문에 기존에 존재하는 라이브러리 등을 지원하기에 용이하고 가볍다.
  - 스프링은 제어 반전(IoC : Inversion of Control)을 지원한다.
    - 컨트롤의 제어권이 사용자가 아니라 프레임워크에 있어서 필요에 따라 스프링에서 사용자의 코드를 호출한다.
  - 스프링은 의존성 주입(DI : Dependency Injection)을 지원한다.
    - 각각의 계층이나 서비스들 간에 의존성이 존재할 경우 프레임워크가 서로 연결시켜 준다.
  - 스프링은 관점 지향 프로그래밍(AOP : Aspect-Oriented Programming)을 지원한다.
    - 트랜잭션이나 로깅, 보안과 같이 여러 모듈에서 공통적으로 사용하는 기능의 경우 해당 기능을 분리하여 관리할 수 있다.
- 스프링 구조
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/d38101c3-087a-4248-8a61-1847d11dde7a)
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/5)
<br><br><br>



## 스프링 MVC
- 스프링 MVC란?
  - MVC 패턴에 기반을 둔 웹 프레임워크이다.
- MVC 패턴
  - Model, View, Controller의 약자이며, 클라이언트와 상호작용하는 소프트웨어를 설계함에 있어서 세 가지 요소로 나누어 설계하는 것을 뜻한다.
    - Model
      - Model은 애플리케이션의 정보, 데이터의 가공을 책임지며 데이터베이스와 상호작용하여 비즈니스 로직을 처리하는 모듈.
      - 즉, 컴포넌트를 뜻한다.
    - View
      - View는 클라이언트 단에서 보이는 결과 화면을 반환하는 모듈.
      - 즉, 사용자 인터페이스 요소를 뜻한다.
    - Controller
      - Controller는 클라이언트로부터 요청이 들어왔을 때, 어떤 로직을 실행시킬 것인지 판단하며 Model(모델)과 View(뷰)를 연결해주며 제어하는 모듈.
- 스프링 MVC의 구성 요소와 동작 순서
  ![image](https://github.com/1992choi/today-i-learned/assets/27760576/e675f1ab-e106-415c-a02a-df22a2bf5112)
  - 구성 요소
    - Dispatcher Servlet
      - 클라이언트의 요청을 받아 컨트롤러에게 전달한다.
      - 컨트롤러가 리턴한 결과값을 View에 전달한다.
    - Handler Mapping
      - 클라이언트의 요청 URL을 확인하여 요청을 처리할 컨트롤러를 결정한다.
    - Handler Adapter
      - DispatcherServlet의 처리 요청을 변환해서 컨트롤러에게 전달한다.
    - Controller
      - 클라이언트의 요청에 대한 처리를 하고 결과를 리턴한다.
    - ModelAndView
      - 컨트롤러가 처리한 결과 정보 및 뷰 선택에 필요한 정보를 담고 있다.
    - View Resolver
      - 컨트롤러의 처리 결과를 생성할 뷰를 결정한다.
    - View
      - 컨트롤러의 처리 결과를 보여줄 화면을 생성한다.
  - 동작 순서
    - 1. 클라이언트로부터 요청이 발생하면 모든 요청은 Dispatcher Servlet으로 전달된다.
    - 2. 요청에 대하여 Handler Mapping은 처리를 할 Controller가 있는지 탐색한다. 
    - 3. Controller가 결정되면 Dispatcher Servlet은 Handler Adapter에게 요청 처리를 위임한다.
    - 4. Handler Adapter에 의해서 컨트롤러가 호출되고 비즈니스 로직이 수행된다. 
    - 5. Controller는 비즈니스 로직을 처리하고 그 결과를 Model 객체에 저장하여 View 페이지명과 함께 응답한다. 
    - 6. Dispatcher Servlet은 view name을 View Resolver에게 전달하여 View 객체를 얻는다.
    - 7. View를 호출하면 템플릿 엔진이 동작하여 HTML을 구성한다.
    - 8. 최종적으로 View의 내용이 클라이언트에게 전달된다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/6)
<br><br><br>



## 스프링 DI
- DI란?
  - 의존성 주입(Dependency Injection)이란, 객체가 필요로 하는 의존 객체(협력 객체)를 직접 생성하는 것이 아니라, 외부(스프링 컨테이너)에서 생성한 객체를 주입받아 사용하는 방식을 뜻한다.
  - 객체 스스로 의존 관계를 결정하지 않고 외부에서 결정해주기 때문에, 제어의 역전(IoC)의 한 형태로 볼 수 있다.
- 주입 방법
  - 필드 주입(Field Injection)
    - ``` java
      @Service
      public class OrderService {
          @Autowired
          private OrderRepository orderRepository;
      }
      ```
    - 필드에 직접 `@Autowired`를 붙이는 가장 간단한 방식이지만, 외부에서 필드를 변경할 방법이 없어 순수 자바 코드(테스트 코드 등)에서 DI 컨테이너 없이 객체를 생성하고 의존성을 주입하기 어렵다는 단점이 있다.
    - 필드가 final로 선언될 수 없어 불변성을 보장할 수 없고, 순환 참조(A가 B를 의존하고 B가 A를 의존)가 있어도 애플리케이션 구동 시점에는 에러가 나지 않고 런타임에 문제가 드러날 수 있어 권장되지 않는다.
  - 수정자 주입(Setter Injection)
    - ``` java
      @Service
      public class OrderService {
          private OrderRepository orderRepository;

          @Autowired
          public void setOrderRepository(OrderRepository orderRepository) {
              this.orderRepository = orderRepository;
          }
      }
      ```
    - setter 메서드를 통해 의존성을 주입하는 방식으로, 선택적인 의존관계이거나 주입받은 이후에도 값을 변경할 가능성이 있는 경우에 사용한다.
    - 객체 생성 이후에도 외부에서 의존성을 임의로 변경할 수 있어, 불변성을 보장하기 어렵고 실수로 값이 바뀔 위험이 있다.
  - 생성자 주입(Constructor Injection)
    - ``` java
      @Service
      public class OrderService {
          private final OrderRepository orderRepository;

          // 생성자가 1개뿐이면 @Autowired 생략 가능
          public OrderService(OrderRepository orderRepository) {
              this.orderRepository = orderRepository;
          }
      }
      ```
    - 생성자를 통해 의존성을 주입하는 방식으로, 스프링 공식 문서에서도 권장하는 방식이다.
- 생성자 주입이 권장되는 이유
  - 객체 생성 시점에 필요한 의존성이 모두 주입되어야 하므로, 필드를 `final`로 선언할 수 있어 불변성을 보장할 수 있다.
  - 생성자의 인자를 빠뜨리면 컴파일 자체가 되지 않아 실수를 즉시 알 수 있고, 주입할 빈이 등록되어 있지 않거나 순환 참조가 있는 경우에는 애플리케이션 구동 시점(컨텍스트 초기화 시점)에 바로 예외가 발생하여 문제를 빠르게 발견할 수 있다. (런타임에 특정 요청이 들어왔을 때야 비로소 NPE로 드러나는 필드 주입과 대비되는 지점이다.)
  - 순수 자바 코드(단위 테스트 등)에서도 스프링 컨테이너 없이 `new OrderService(mockRepository)`처럼 생성자를 직접 호출해 필요한 의존성을 주입할 수 있어 테스트가 용이하다.
- 장점
  - 코드의 재사용성, 유연성이 높아진다.
  - 객체 간 결합도가 낮기 때문에 한 클래스를 수정했을 때, 다른 클래스도 수정해야 하는 상황을 막아준다.
  - 유지보수가 쉬워지며, 테스트가 용이해진다.
  - 확장성을 가진다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/13)
<br><br><br>



## 스프링 IoC
- IoC (Inversion of Control)란?
  - Bean의 생성과 의존 관계 설정, 사용, 제거 등의 작업을 애플리케이션 코드 대신 스프링 컨테이너가 담당하여 관리하는 것을 뜻한다.
  - 즉, 객체를 제어하고 관리하는 역할이 개발자로부터 스프링 컨테이너로 역전된다는 뜻이다.
- Bean과 스프링 컨테이너
  - Bean
    - 스프링 컨테이너가 관리하는 자바 객체를 뜻한다.
  - 스프링 컨테이너
    - 스프링에서 빈(Bean)을 관리하는 공간을 뜻한다.
    - 스프링 컨테이너는 IoC 컨테이너 혹은 DI 컨테이너라고도 불리는데, 이는 스프링 컨테이너가 IoC 혹은 DI를 도맡아 진행하기 때문이다.
    - 스프링 컨테이너는 크게 두 종류(BeanFactory, ApplicationContext)로 나눌 수 있다.
    - ApplicationContext 컨테이너가 BeanFactory의 기능을 포괄하면서 추가적인 기능을 제공하기 때문에 대부분의 경우에는 ApplicationContext를 사용한다.
      - BeanFactory와 ApplicationContext 관계
        ![image](https://github.com/1992choi/today-i-learned/assets/27760576/846e9d7f-aa86-464f-8628-560cc2ac2b8a)
      - BeanFactory
        - 스프링 컨테이너의 최상위 인터페이스이다.
        - 스프링 빈을 관리하고 조회하는 역할을 담당한다.
      - ApplicationContext
        - BeanFactory 기능을 모두 상속받아서 제공한다.
        - 다음과 같은 부가기능들을 제공한다.
          1. 메시지 소스를 활용한 국제화 기능
          2. 환경변수 - 로컬, 개발, 운영 등을 구분해서 처리
          3. 애플리케이션 이벤트 관리
          4. 편리한 리소스 조회
- IoC 사용 이점
  - 의존성 관리를 IoC 컨테이너가 하므로 개발자는 비즈니스 로직에만 신경을 쓰면 된다.
  - 객체의 생성과 소멸 등 생명주기를 관리해주므로 메모리를 효율적으로 사용할 수 있다.
  - 라이프사이클 인터페이스를 이용하여 원하는 작업을 할 수 있다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/14)
<br><br><br>



## IoC와 DL/DI
- IoC와 DL/DI 관계도
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/73277fd2-3dfd-42bd-9e8a-cab7add2353d)
- DL(Dependency Lookup)
  - 의존성 검색(DL)이란, Bean에 접근하기 위해 컨테이너가 제공하는 API를 이용하여 Bean을 Lookup하는 것이다.
  - 자신이 필요로 하는 오브젝트를 능동적으로 찾지만, 어떤 클래스의 오브젝트를 이용할지는 결정하지 않는다.
  - ApplicationContext를 통해 필요한 빈을 검색할 수 있다.
  - 스프링이 추구하는 개발은 특정 환경과 기술에 종속되지 않은 POJO 방식인데, 이 방식은 스프링에 종속성이 생기게 되므로 권고되는 방식은 아니다.
- DI(Dependency Injection)
  - 의존성 주입(DI)이란, 객체를 직접 생성하는 것이 아니라 외부에서 객체를 생성한 후 주입시켜 주는 방식을 뜻한다.
- Ref.
[행복한 백수 개발자](https://happy-playboy.tistory.com/entry/%EB%B0%B1%EC%88%98%EC%9D%98-%EC%8A%A4%ED%94%84%EB%A7%81-IoC%EC%99%80-DI%EC%97%90-%EB%8C%80%ED%95%B4%EC%84%9C),
[Hong JinHyung](https://hjhng125.github.io/spring/dependency-lookup/)
<br><br><br>



## 스프링 AOP
- AOP(Aspect Oriented Programming)란?
  - Aspect Oriented Programming의 약자로 관점 지향 프로그래밍이라고 불린다.
  - 흩어진 관심사(Crosscutting Concerns)를 모듈화하여 제공하는 프로그래밍 기법이다.
- AOP 핵심 용어
  - Aspect
    - 여러 핵심 기능에 적용될 관심사 모듈을 뜻한다.
    - Aspect는 구체적인 기능을 구현한 Advice와 Advice가 어디에서 적용될지를 결정하는 Pointcut의 포괄적인 개념이다.
  - JoinPoint
    - 추상적인 개념으로 Advice가 적용될 수 있는 모든 위치를 뜻한다.
    - 애플리케이션의 어떤 지점에 AOP를 사용하여 추가적인 로직을 삽입할지 정의한다.
  - Advice
    - JoinPoint에서 실행되는 코드를 말한다.
    - 로그 출력이나 트랜잭션 관리 등의 코드가 기술된다.
  - Target
    - Aspect를 적용할 대상을 뜻한다.
    - 적용 방식에 따라 클래스, 메서드 등이 될 수 있다.
  - Pointcut
    - JoinPoint 중에서 Advice가 적용될 위치를 선별하는 기능이다.
    - 이를 통해 메서드명에 'service'라는 문자열이 있을 때만 어드바이스가 호출되도록 기술하는 것이 가능해진다.
  - Advisor
    - 스프링 AOP에서만 사용되는 용어로 Advice + Pointcut 한 쌍을 일컫는다.
  - Weaving
    - Pointcut으로 결정한 타겟의 JoinPoint에 Advice를 적용하는 것을 뜻한다.
- 코드 예시
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/85197023-e16a-482a-8150-3da98f9ae049)
- 적용 방식
  - 컴파일 시점
    - .java 파일을 컴파일러를 통해 .class를 만드는 시점에 부가 기능 로직을 추가하는 방식이다.
    - 모든 지점에 적용 가능하다.
    - AspectJ가 제공하는 특별한 컴파일러를 사용해야 하기 때문에 특별한 컴파일러가 필요한 점과 복잡하다는 단점이 있다.
  - 클래스 로딩 시점
    - .class 파일을 JVM 내부의 클래스 로더에 보관하기 전에 조작하여 부가 기능 로직을 추가하는 방식이다.
    - 모든 지점에 적용 가능하다.
    - 특별한 옵션과 클래스 로더 조작기를 지정해야 하므로 운영하기 까다롭다.
  - 런타임 시점
    - 스프링이 사용하는 방식으로 컴파일이 끝나고 클래스 로더에 이미 다 올라가 자바가 실행된 다음에 동작하는 런타임 방식이다.
    - 실제 대상 코드는 그대로 유지되고 프록시를 통해 부가 기능이 적용된다.
    - 프록시는 메서드 오버라이딩 개념으로 동작하기 때문에 메서드에만 적용 가능하다.
    - 특정 컴파일러, 복잡한 옵션, 클래스 로더 조작기 등을 사용하지 않아도 스프링만 있으면 AOP를 적용할 수 있다.
- 스프링 AOP 특징
  - 순수 자바로 구현되었기 때문에 특별한 컴파일 과정이 필요하지 않다.
  - 프록시 기반 AOP를 지원한다.
  - Spring AOP는 메서드 조인 포인트만 지원한다.
- 스프링 AOP Advice 종류
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/2c3dae3f-f8b6-4f69-b5ec-c54e52a16b29)
  - @Before
    - JoinPoint가 실행되기 이전 시점에 실행된다.
  - @After
    - JoinPoint의 정상 완료 여부에 상관없이 항상 실행된다.
  - @AfterReturning
    - JoinPoint가 정상 완료된 후 실행된다.
  - @Around
    - JoinPoint 실행 전/후 모두에 적용할 수 있으며, ProceedingJoinPoint.proceed()를 직접 호출하여 대상 메서드의 실행 여부, 실행 시점, 전달 인자, 반환값까지 제어할 수 있는 가장 강력한 Advice이다.
  - @AfterThrowing
    - 메서드가 예외를 던지는 경우 실행된다.
- 장점
  - 중복된 코드를 최대한 제외하여 기능이 필요할 때만 호출하여 쓰기 때문에 재사용성이 높다.
  - 애플리케이션 전체에 흩어진 공통 기능이 하나의 장소에서 관리되어 보다 유지보수가 수월하다.
  - 핵심 로직과 부가 기능의 명확한 분리로, 개발자는 핵심 로직에 집중할 수 있게 된다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/17),
[baekgom.log](https://velog.io/@baekgom/Spring-AOP)
<br><br><br>



## 스프링 AOP와 Proxy
- 스프링 AOP와 Proxy
  - 스프링에서는 프록시를 이용해 AOP를 지원한다.
  - 스프링 AOP에서 사용하는 프록시 방식에는 JDK Proxy(=JDK Dynamic Proxy)와 CGLib Proxy가 있다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/3e9696e2-29c2-4b92-a8b3-260b924ad2cb)
  - JDK Dynamic Proxy
    - Interface를 기반으로 Proxy를 생성해주는 방식이다.
    - Reflection을 이용해 Proxy를 생성한다.
  - CGLib Proxy
    - Code Generator Library의 약자로, JDK Dynamic Proxy와는 다르게 인터페이스가 아닌 클래스 기반으로 바이트코드를 조작하여 프록시를 생성하는 방식이다.
    - Reflection이 아닌 바이트코드 조작을 사용하기 때문에 메서드 호출 시점에 Reflection 오버헤드가 없어 일반적으로 JDK Dynamic Proxy보다 메서드 호출 성능이 좋다고 알려져 있다. 다만 프록시 객체 생성 비용은 CGLIB이 더 크며, 최신 JVM에서는 두 방식의 실제 성능 차이가 크지 않을 수 있다.
- 스프링과 스프링부트에서의 채택
  - 스프링 AOP에서는 기본적으로 JDK Dynamic Proxy를 사용한다. 하지만 JDK Dynamic Proxy는 인터페이스가 있어야만 사용할 수 있기 때문에 인터페이스가 없는 경우에는 CGLIB Proxy를 사용한다.
  - 스프링 부트에서는 설정을 통해 프록시 방식을 선택할 수 있다.
  - JDK 방식은 AOP 적용을 위해 반드시 인터페이스를 구현해야 한다는 제약이 있는데, 인터페이스가 있는 빈과 없는 빈이 혼재할 경우 프록시 방식이 서로 달라지면서 타입 캐스팅 이슈 등이 발생할 수 있다. 스프링 부트 2.0에서는 인터페이스 유무와 관계없이 일관된 프록시 전략을 제공하기 위해 기본 방식으로 CGLib 방식을 채택하였다.
- Ref.
[펲로그](https://suyeonchoi.tistory.com/81),
[제이온](https://steady-coding.tistory.com/608)
<br><br><br>



## 스프링 PSA
- PSA(Portable Service Abstraction)란?
  - 일관성 있는 서비스 추상화를 뜻한다.
  - 추상화를 통해 하위 시스템을 알지 못하거나 변경이 있더라도 일관된 방식으로 접근할 수 있게 한다.
  - 스프링에서의 대표적 PSA 예로는 트랜잭션이 있다.
- 스프링의 트랜잭션 추상화 계층
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/2b9889f3-3921-44b7-9243-1ae3763c576e)
  - 스프링에서는 위의 그림과 같이 'JDBC/Connection', 'JTA/UserTransaction', 'Hibernate/Transaction' 등 다양한 트랜잭션 기능을 제공하고 있다.   
  - 개발자는 DB와 관련된 기능 개발 시, DB 접근 기술에 따라 알맞은 트랜잭션 기술을 선택해야 한다.   
    만약 DB 접근 기술이 바뀐다면 변경된 기술에 맞는 트랜잭션으로 변경이 필요하다.   
    하지만 PSA가 접목되어 있다면 DB 접근 기술과 관계없이 일관된 방식으로 트랜잭션을 제어할 수 있다.
  - Ex) @Transactional은 각각의 TransactionManager를 구현하고 있는 것이 아니라 최상위 PlatformTransactionManager를 사용하여 필요한 TransactionManager를 DI로 주입받아 사용한다. 이 때문에 @Transactional을 사용하여 트랜잭션을 관리할 경우, DB 접근 기술이 JDBC에서 JPA로 변경되어도 트랜잭션에 대한 수정 없이 트랜잭션 처리를 보장받을 수 있는 것이다.
- Ref.
[사바라다는 차곡차곡](https://sabarada.tistory.com/127)
<br><br><br>



## 스프링 POJO
- POJO (Plain Old Java Object)란?
  - '오래된 방식의 간단한 자바 객체' = '단순한 자바 오브젝트'라는 뜻이다.
  - 객체 지향적인 원리에 충실하면서 환경과 기술에 종속되지 않고 필요에 따라 재활용될 수 있는 방식으로 설계된 객체를 말한다.
- POJO의 조건
  - 특정 규약에 종속되면 안 된다.
  - 특정 환경에 종속되면 안 된다.
  - 객체 지향적 원리를 지켜야 한다.
- Ref.
[미노드로그](https://onpups.pe.kr/386)
<br><br><br>



## 빈 스코프(Bean Scope)
- 빈 스코프(Bean Scope)란?
  - 스프링이 관리하는 빈이 생성되고, 존재하고, 적용되는 범위를 뜻한다.
- 종류
  - `* 웹 스코프 : 웹 스코프는 웹 환경에서만 동작한다.`
  - Singleton
    - 기본 스코프, 스프링 컨테이너의 시작과 종료까지 유지되는 가장 넓은 범위의 스코프
  - Prototype
    - 스프링 컨테이너는 프로토타입 빈의 생성과 의존관계 주입까지만 관여하고 더는 관리하지 않는 매우 짧은 범위의 스코프
    - Prototype 스코프는 Singleton 스코프와 달리 컨테이너에서 빈을 받아올 때마다 매번 인스턴스를 새로 생성한다.
  - Request (* 웹 스코프)
    - HTTP 요청 하나가 들어오고 나갈 때까지 유지되는 스코프
    - 각각의 HTTP 요청마다 별도의 빈 인스턴스가 생성되고 관리된다.
  - Session (* 웹 스코프)
    - HTTP Session과 동일한 생명주기를 가지는 스코프
  - Application (* 웹 스코프)
    - 서블릿 컨텍스트(ServletContext)와 동일한 생명주기를 가지는 스코프
  - WebSocket (* 웹 스코프)
    - 웹 소켓과 동일한 생명주기를 가지는 스코프   
- 싱글톤 빈에 프로토타입 빈을 주입하면 생기는 문제
  - 프로토타입 빈은 "요청할 때마다 새 인스턴스"를 주는 스코프인데, 이를 싱글톤 빈의 필드로 주입하면 **싱글톤 빈이 생성되는 시점에 단 한 번만 주입**되고 그 인스턴스가 계속 재사용된다.
  - 결과적으로 프로토타입으로 선언했음에도 싱글톤처럼 동작하게 된다. 주입은 "빈을 사용할 때"가 아니라 "주입받는 빈이 만들어질 때" 일어나기 때문이다.
  - 해결책은 주입 시점이 아니라 **사용 시점마다 컨테이너에서 새로 받아오게** 하는 것이다.
    - `ObjectProvider<T>` : 스프링이 제공하며, `getObject()`를 호출할 때마다 컨테이너에서 새 프로토타입 빈을 조회해 반환한다. (의존성 조회 DL 기능만 제공하는 가벼운 방식)
    - `Provider<T>`(JSR-330) : 자바 표준 스펙으로 `get()` 호출 시 동일하게 동작한다. 별도 라이브러리 의존이 필요하지만 스프링에 종속되지 않는다.
  - ``` java
    @Component
    public class SingletonService {
        private final ObjectProvider<PrototypeBean> prototypeBeanProvider;

        public SingletonService(ObjectProvider<PrototypeBean> prototypeBeanProvider) {
            this.prototypeBeanProvider = prototypeBeanProvider;
        }

        public void logic() {
            PrototypeBean bean = prototypeBeanProvider.getObject(); // 호출할 때마다 새 인스턴스
            bean.addCount();
        }
    }
    ```
- request 스코프 빈을 싱글톤 빈에 주입할 때 (스코프 프록시)
  - request 스코프 빈은 HTTP 요청이 들어와야 생성되는데, 싱글톤 빈은 애플리케이션 구동 시점에 만들어지므로 주입할 대상이 아직 존재하지 않아 에러가 발생한다.
  - `@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)`를 지정하면, 스프링이 **가짜 프록시 객체**를 미리 만들어 주입해둔다. 이 프록시는 실제 메서드가 호출되는 시점에 현재 HTTP 요청에 해당하는 진짜 빈을 찾아 위임한다.
  - 이 방식은 `ObjectProvider`와 목적이 같다. 둘 다 "진짜 객체의 조회를 꼭 필요한 시점까지 지연시킨다"는 아이디어다.
- 프로토타입 빈의 생명주기 주의점
  - 스프링 컨테이너는 프로토타입 빈을 생성하고 의존관계를 주입한 뒤 클라이언트에게 넘겨주면 더 이상 관리하지 않는다.
  - 따라서 `@PreDestroy` 같은 **소멸 콜백이 호출되지 않으므로**, 종료 처리가 필요한 자원이라면 클라이언트 코드가 직접 정리해야 한다.
- Ref.
[코드 연구소](https://code-lab1.tistory.com/186)
<br><br><br>



## @Transactional
- 트랜잭션이란?
  - 트랜잭션은 데이터베이스의 상태를 변환시키는 하나의 논리적 기능을 수행하기 위한 작업의 단위 또는 한꺼번에 수행되어야 할 일련의 연산을 의미한다.
- 트랜잭션 특징(ACID)
  - 원자성 (Atomicity)
    - 트랜잭션의 연산은 데이터베이스에 모두 반영되든지 아니면 모두 반영되지 않아야 한다.
    - 트랜잭션 내의 모든 명령은 반드시 완벽히 수행되어야 하며, 하나라도 오류가 발생하면 트랜잭션 전부가 취소되어야 한다. 
  - 일관성 (Consistency)
    - 트랜잭션 처리 전과 처리 후 데이터 모순이 없는 상태를 유지하는 것을 의미한다.
    - 예를 들어서 티스토리 게시판에 글을 쓰는데 제목의 글자 제한이 255자라고 하자. 트랜잭션이 일어나면 이러한 조건을 만족해야 하는 것이다. 만약 이를 위반하는 트랜잭션이 있다면 거부해야 한다.
  - 독립성 (Isolation)
    - 둘 이상의 트랜잭션이 동시에 실행되는 경우 다른 트랜잭션의 연산이 끼어들 수 없다.
    - 수행 중인 트랜잭션은 완전히 완료될 때까지 다른 트랜잭션에서 수행 결과를 참조할 수 없다.
  - 지속성 (Durability)
    - 성공적으로 완료된 트랜잭션의 결과는 영구적으로 반영되어야 한다.
- @Transactional
  - @Transactional 어노테이션은 스프링에서 많이 사용되는 선언적 트랜잭션 방식이다.
  - 클래스 또는 메서드 위에 @Transactional을 붙이면 트랜잭션 기능이 적용된 프록시 객체가 생성되며, 트랜잭션 성공 여부에 따라 Commit 또는 Rollback 작업이 이루어진다.
  - @Transactional에는 Spring AOP의 Proxy 방식이 사용된다.
  - Proxy 기반으로 동작하기 때문에 다음과 같은 제약사항이 있다.
    - 메서드 가시성에 제약이 있다. 인터페이스 기반 프록시(JDK Dynamic Proxy)에서는 반드시 `public`이어야 하고, 클래스 기반 프록시(CGLIB)에서는 Spring 5까지 `public`만 적용되었으나 **Spring 6.0부터는 `protected`와 package-private 메서드도 기본적으로 트랜잭션이 적용된다.** 다만 `private`·`final`·`static` 메서드는 프록시로 재정의할 수 없어 어느 방식에서도 적용되지 않는다.
    - Self-Invocation(자기 자신 호출) 문제 : 같은 클래스 내부에서 this.method()와 같이 다른 메서드를 호출하면 프록시 객체를 거치지 않고 실제 객체가 직접 호출되기 때문에 트랜잭션이 적용되지 않는다.
- 격리 수준 (Isolation Level)
  - DEFAULT
    - 데이터베이스에서 설정된 기본 격리 수준을 따른다. 
  - READ_UNCOMMITTED
    - 트랜잭션이 아직 커밋되지 않은 데이터를 읽을 수 있다.
    - 세 가지 동시성 부작용(Dirty read, Nonrepeatable read, Phantom read)이 모두 발생한다.
  - READ_COMMITTED
    - Dirty Read를 방지하기 위해 Commit된 데이터만 읽을 수 있다.
    - 나머지 부작용(Nonrepeatable read, Phantom read)은 여전히 발생할 수 있다.
  - REPEATABLE READ
    - 같은 데이터를 여러 번 조회해도 트랜잭션이 끝날 때까지 일관된 결과를 보장한다(Non-Repeatable Read 방지).
    - 이 보장을 구현하는 방식은 DB마다 다르다. 락 기반(2PL) 구현에서는 조회한 데이터에 공유 락을 걸어 다른 트랜잭션의 수정을 막지만, MySQL InnoDB나 PostgreSQL처럼 MVCC를 쓰는 DB에서는 **락을 걸지 않고 트랜잭션 시작 시점의 스냅샷을 읽는 방식**으로 보장한다. 즉 "조회한 모든 데이터에 공유 락이 걸린다"는 설명은 MVCC 기반 DB에는 해당하지 않는다. (아래 MVCC 관련 설명 및 `03-database.md`의 MVCC 항목 참고)
    - ANSI SQL 표준 기준으로는 Phantom read 부작용이 여전히 발생한다. 다만 DBMS 구현에 따라 다를 수 있는데, 예를 들어 MySQL InnoDB의 REPEATABLE READ는 next-key lock(레코드 락 + 갭 락)을 사용하여 대부분의 Phantom read를 방지한다.
  - SERIALIZABLE
    - 가장 엄격한 트랜잭션 격리 수준으로, 완벽한 읽기 일관성 모드를 제공한다.
    - 이 격리 수준에서는 PHANTOM READ 상태가 발생하지 않지만 동시성 처리 성능이 급격히 떨어질 수 있다.
- 전파 옵션 (Propagation)
  - REQUIRED
    - 이미 시작된 트랜잭션이 있으면 참여하고, 없으면 새로운 트랜잭션을 시작한다.
  - SUPPORTS
    - 이미 시작된 트랜잭션이 있으면 참여하고, 없으면 트랜잭션 없이 처리한다.
  - MANDATORY
    - 이미 시작된 트랜잭션이 있으면 참여하고, 없으면 예외를 발생시킨다.
    - 독립적으로 트랜잭션을 진행하면 안 되는 경우 사용한다.
  - NEVER
    - 트랜잭션을 사용하지 않도록 강제한다.
    - 이미 진행 중인 트랜잭션 또한 허용하지 않으며, 있다면 예외를 발생시킨다.
  - NOT_SUPPORTED
    - 트랜잭션을 사용하지 않고 처리하도록 한다. 이미 진행 중인 트랜잭션이 있다면 잠시 보류시킨 후 트랜잭션 없이 진행한다.
  - REQUIRES_NEW
    - 항상 새로운 트랜잭션을 시작한다.
    - 이미 진행 중인 트랜잭션이 있다면 잠시 보류시킨다.
  - NESTED
    - 이미 실행 중인 트랜잭션이 있다면 중첩하여 트랜잭션을 진행한다.
    - 부모 트랜잭션은 중첩 트랜잭션에 영향을 주지만 중첩 트랜잭션은 부모 트랜잭션에 영향을 주지 않는다.
- rollbackFor, noRollbackFor
  - rollbackFor
    - 특정 예외가 발생하면 강제로 Rollback한다.
  - noRollbackFor
    - 특정 예외가 발생하더라도 Rollback하지 않는다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/139)
<br><br><br>



## Spring Filter vs Interceptor
- 요청 처리 흐름에서의 위치
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/d84d0e77-2367-4f49-ae76-4c102288cd41)
  - 클라이언트의 요청은 `Filter → DispatcherServlet → Interceptor → Controller` 순서로 전달되며, 응답은 역순으로 되돌아간다.
- Filter
  - 관리 컨테이너: 서블릿(웹) 컨테이너. 스프링 컨텍스트가 아닌 서블릿 스펙에 정의된 기술이므로, 스프링과 무관하게 순수 서블릿 환경에서도 사용할 수 있다. (패키지는 스프링 부트 2.x까지 `javax.servlet.Filter`, Jakarta EE로 전환된 스프링 부트 3.x부터는 `jakarta.servlet.Filter`다.)
  - DispatcherServlet에 요청이 도달하기 이전(더 바깥쪽)에 동작하기 때문에, 스프링이 관리하는 요청(HandlerMapping, Controller 등)과 무관하게 모든 요청에 적용되는 전역적인 처리에 적합하다.
  - `init()`, `doFilter()`, `destroy()` 메서드를 가지며, `doFilter()` 내부에서 `chain.doFilter(request, response)`를 호출해야 다음 필터(또는 서블릿)로 요청이 전달된다. 호출하지 않으면 요청이 그 지점에서 중단된다.
  - 주로 인코딩 변환 처리, CORS 처리, XSS 방어, 요청/응답 로깅 등 스프링의 비즈니스 로직과 무관한 공통 처리에 사용된다.
- Interceptor
  - 관리 컨테이너: 스프링 컨테이너. `HandlerInterceptor` 인터페이스를 구현하며, 스프링 빈으로 등록되기 때문에 스프링이 관리하는 다른 빈(서비스 등)을 자유롭게 주입받아 사용할 수 있다.
  - DispatcherServlet이 요청을 받은 이후, 실제 Handler(Controller)로 요청을 전달하기 전/후 시점에 개입한다.
  - `preHandle()`(컨트롤러 실행 전, false를 반환하면 요청이 중단된다), `postHandle()`(컨트롤러 실행 후, View 렌더링 전), `afterCompletion()`(View 렌더링까지 완료된 후, 예외 발생 여부와 무관하게 항상 호출됨) 세 시점에 로직을 끼워 넣을 수 있다.
  - 어떤 Handler(Controller)로 요청이 전달되는지 알고 있기 때문에, 특정 컨트롤러/메서드 단위로 더 세밀하게 적용 여부를 설정할 수 있다.
  - 주로 로그인 체크, 권한 체크, API 실행 시간 측정, 공통 로깅 등 스프링 비즈니스 로직과 연관된 공통 관심사 처리에 사용된다.
- 어떤 경우에 무엇을 사용하는가?
  - 서블릿 컨테이너 레벨에서 처리해야 하거나 스프링과 무관하게 항상 적용되어야 하는 기능(인코딩, CORS 등)은 Filter를, 스프링이 관리하는 빈이나 컨트롤러 정보에 접근해야 하는 기능(인증/인가, 로깅 등)은 Interceptor를 사용하는 것이 일반적이다.
- Ref.
[망나니개발자](https://mangkyu.tistory.com/173)
<br><br><br>



## ORM, JPA, Hibernate, Spring Data JPA 개념
- ORM이란?
  - ORM이란 Object-Relational Mapping의 약자로, 객체(Object)와 관계형 데이터(Relational data)를 매핑하기 위한 기술이다.
- ORM과 SQL Mapper의 차이점
  - ORM
    - Object와 DB 테이블을 매핑하여 데이터를 객체화하는 기술이다.
    - SQL 문을 직접 작성하지 않아도 메서드로 데이터를 조작할 수 있다. (객체 간 관계를 바탕으로 SQL문을 자동으로 생성한다.)
    - DBMS에 종속적이지 않다.
    - 관련 기술 : JPA, Hibernate
  - SQL Mapper
    - Object와 SQL의 필드를 매핑하여 데이터를 객체화하는 기술이다.
    - SQL 문으로 직접 디비를 조작한다.
    - DBMS에 종속적이다.
    - 관련 기술 : MyBatis, jdbcTemplate
- JPA란?
  - JPA는 Java Persistence API의 약자로, 자바 애플리케이션에서 관계형 데이터베이스를 사용하는 방식을 정의한 인터페이스이다.
  - 여기서 중요하게 여겨야 할 부분은 JPA는 특정 기능을 가지고 있는 라이브러리가 아니고 말 그대로 인터페이스라는 점이다.
  - 따라서 JPA를 사용하기 위해서는 JPA를 구현한 Hibernate, EclipseLink, DataNucleus와 같은 ORM 프레임워크를 사용해야 한다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/27a0e8c2-59de-42fc-bda0-d76fa1957350)
- Hibernate란?
  - JPA 구현체의 한 종류이다. 
  - JPA와 Hibernate는 마치 자바의 interface와 해당 interface를 구현한 class와 같은 관계이다.
- Spring Data JPA란?
  - Spring Data JPA는 Spring Framework에서 제공하는 모듈 중 하나로, 개발자가 JPA를 더 쉽고 편하게 사용할 수 있도록 도와주는 기술이다.
- JPA, Hibernate, Spring Data JPA 관계
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/86508652-90c4-4618-9353-0fe473fcc54b)
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/140)
<br><br><br>



## 단위테스트와 통합테스트
- 테스트의 개념
  - 테스트란?
    - 테스트란 개발자가 작성한 코드가 의도대로 정확히 동작하는지를 검증하는 절차이다.
  - 작성해야 하는 이유
    - 개발 과정 중 예상치 못한 문제를 미리 발견할 수 있다.
    - 작성한 코드가 의도한 대로 작동하는지 검증할 수 있다.
    - 코드 수정이 필요한 상황에서 유연하고 안정적으로 대응할 수 있게 해준다.
    - 리팩토링 시 기능 구현이 동일하게 되었다는 판단을 내릴 수 있다.
    - 문서로서의 역할이 가능하다.
- 테스트의 종류
  - Unit Test(단위 테스트)
    - 하나의 모듈을 기준으로 독립적으로 진행되는 가장 작은 단위의 테스트이다.
    - 단위 테스트는 애플리케이션을 구성하는 하나의 기능, 하나의 함수가 올바르게 동작하는지를 독립적으로 테스트하는 것으로, 각각의 조건에 대한 유효성을 검증한다.
  - Integration Test(통합 테스트)
    - 모듈을 통합하는 과정에서 서로 다른 모듈 혹은 클래스 간 상호작용의 유효성을 검증하는 테스트이다.
    - 단위 테스트보다 더 넓은 범위의 종속성까지 테스트함으로써 단위 테스트보다 좀 더 유의미한 테스트가 되는 경우도 많다.
- 테스트별 장·단점
  - Unit Test(단위 테스트)
    - 장점 1. WebApplication 관련된 Bean들만 등록하기 때문에 통합 테스트보다 빠르다.
    - 장점 2. 통합 테스트가 어려운 테스트를 진행할 수 있다.
    - 단점 1. 요청부터 응답까지 모든 테스트를 Mock 기반으로 테스트하기 때문에 실제 환경에서는 제대로 동작하지 않을 수 있다.
  - Integration Test(통합 테스트)
    - 장점 1. 스프링 부트 컨테이너를 띄워 테스트하기 때문에 운영 환경과 가장 유사한 테스트가 가능하다.
    - 장점 2. 전체적인 Flow를 쉽게 테스트할 수 있다.
    - 단점 1. 애플리케이션의 설정, 모든 Bean을 로드하기 때문에 시간이 오래 걸리고 무겁다.
    - 단점 2. 테스트 단위가 커 디버깅이 어렵다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/141)
<br><br><br>



## 단위테스트
- F.I.R.S.T 원칙
  - F.I.R.S.T 원칙이란 좋은 단위 테스트를 하기 위한 5가지 요소를 뜻한다.
    - Fast
      - 빠르게 실행되고 빠르게 결과를 알아야 한다. 이를 위해서는 하는 일의 단위가 최대한 작아야 한다.
      - 빠른 테스트를 위해 실제 서버나 데이터베이스를 이용하지 않고 가짜 데이터(모의 데이터)를 만들어서 테스트를 진행해야 한다.
    - Independent
      - 독립적이어야 하고 다른 테스트에 의존하거나 영향을 주어선 안 된다.
    - Repeatable
      - 유닛 테스트는 반복 가능해야 하며, 몇 번을 진행하든 똑같은 결과가 나와야 한다.
    - Self-Validating
      - 자체 검증 가능해야 한다.
      - 테스트 자체로 통과인지 실패인지 결과가 나와야 하며 이것은 자동적으로 이뤄져야 한다.
    - Thorough / Timely
      - 유닛 테스트는 철저하고 적절한 때에 작성되어야 한다.
      - 철저하다는 것은 모든 데이터를 검사해야 하므로 최소에서 최대까지 범위를 포함하고, 역할(사용자일 때 혹은 관리자일 때)에 따라서 바뀌는 데이터를 모두 테스트할 수 있어야 하며 어떤 케이스가 실패(예외나 오류)하는지도 테스트해야 한다.
- 단위테스트와 JUnit
  - JUnit
    - 자바에는 JUnit이라는 단위 테스트를 위한 테스팅 프레임워크가 존재한다.
    - JUnit을 활용하여 단위테스트를 진행한다면, 테스트 결과를 문서로 남기는 것이 아니라 Test Class 자체를 남기기 때문에 코드에 대한 History를 남길 수 있다는 장점이 있다.
- JUnit 주요 단언(Assertion) 메서드
  - assertEquals(expected, actual) / assertNotEquals(unexpected, actual)
    - 실제 값(actual)이 기대하는 값(expected)과 같은지 / 같지 않은지 검사한다.
  - assertSame(Object expected, Object actual) / assertNotSame(Object unexpected, Object actual)
    - 두 객체가 동일한 / 동일하지 않은 객체인지 검사한다.
  - assertTrue(boolean condition) / assertFalse(boolean condition)
    - 값이 true / false인지 검사한다.
  - assertNull(Object actual) / assertNotNull(Object actual)
    - 값이 null인지 / null이 아닌지 검사한다.
  - assertThrows(Class<T> expectedType, Executable executable)
    - executable을 실행한 결과로 지정한 타입의 익셉션이 발생하는지 검사한다.
- JUnit 주요 어노테이션
  - @Test
    - 해당 메서드를 테스트 대상으로 지정한다.
  - @BeforeAll
    - 모든 테스트 시작 전에 수행되는 로직에 붙는 어노테이션으로 static을 붙여줘야 하며 접근 제어자는 default 이상이어야 한다.
  - @AfterAll
    - 모든 테스트 종료 후에 수행되는 로직에 붙는 어노테이션으로 static을 붙여줘야 하며 접근 제어자는 default 이상이어야 한다.
  - @BeforeEach
    - 모든 @Test 어노테이션이 붙은 테스트 대상 메서드 수행 전마다 수행된다.
  - @AfterEach
    - 모든 @Test 어노테이션이 붙은 테스트 대상 메서드 수행 종료 시마다 수행된다.
- Mockito
  - Mock이란 실제 객체를 만들어 사용하기에 시간, 비용 등의 Cost가 높거나 혹은 객체 서로 간의 의존성이 강해 구현하기 힘들 경우 가짜 객체를 만들어 사용하는 방법이다.
  - 이러한 가짜(Mock) 객체를 만들 수 있도록 지원하는 프레임워크 중 Mockito라는 테스트 프레임워크가 있다.
- Mockito 주요 어노테이션
  - @ExtendWith
  - @Mock
  - @Spy
  - @InjectMocks
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/142),
[Caffeine Overflow](https://caffeineoverflow.tistory.com/143)
<br><br><br>



## 테스트 커버리지
- 테스트 커버리지(Test Coverage)란?
  - 작성한 테스트 코드가 전체 소스 코드 중 얼마나 많은 부분을 실행(검증)했는지를 나타내는 지표이다.
  - 커버리지가 높다고 해서 코드의 품질이나 정확성이 보장되는 것은 아니며, 어떤 로직을 어떻게 검증했는지가 더 중요하다.
- 커버리지 측정 기준
  - Line Coverage(라인 커버리지) : 전체 코드 라인 중 테스트가 실행한 라인의 비율
  - Branch Coverage(분기 커버리지) : if, switch 등 조건문의 분기 중 테스트가 실행한 분기의 비율
  - Condition Coverage(조건 커버리지) : 각 조건식이 true/false로 평가된 비율
- 유의점
  - 커버리지 수치를 억지로 높이기 위한 무의미한 테스트(Assert가 없는 테스트 등)는 오히려 유지보수 비용만 증가시킬 수 있다.
  - 커버리지는 참고 지표로 활용하되, 핵심 비즈니스 로직과 예외 케이스 검증에 집중하는 것이 중요하다.
- Ref.
[GwanMtCat](https://velog.io/@xeropise1/%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80%EB%9E%80)
<br><br><br>



## Private 메소드 테스트
- Private 메소드를 테스트하는 방법
  - Java Reflection API 이용
    - 리플렉션을 이용하면 정적으로 고정된 메소드의 코드를 메타정보로 추상화한 Method를 얻어낼 수 있으며 직접 호출 또한 가능하다.
    - 테스트하고자 하는 클래스로부터 Method를 추출하여 해당 메소드를 직접 invoke해주면 된다.
  - ReflectionTestUtils 이용
    - Spring에 내장되어 있는 ReflectionTestUtils를 사용해서 간단히 테스트를 할 수 있다.
- Private 메소드 테스트를 지양해야 하는 이유
  - Private 메소드는 내부를 감추어 클라이언트와의 결합도를 낮춰주는데, 클라이언트인 테스트 클래스가 내부 메소드를 알고 있으니 결합도가 높아진다.
  - 이는 유지보수할 때 테스트에 대한 비용을 증가시키는 요인이 될 수 있는데, 메소드 이름이나 파라미터 등을 변경할 때 실패하게 된다.
  - Private 메소드를 테스트해야 하는 상황이라면 무언가 책임이 이상하거나 설계가 잘못되었다는 신호로 받아들이고 점검을 해볼 필요가 있다. 이는 리팩토링의 신호이다.
- Ref.
[망나니개발자](https://mangkyu.tistory.com/235)
<br><br><br>



## 어노테이션(Annotation)
- 어노테이션(Annotation)이란?
  - Annotation(@)은 사전적 의미로는 주석이라는 뜻이다.
  - 자바에서 Annotation은 코드 사이에 주석처럼 쓰이며 특별한 의미, 기능을 수행하도록 하는 기술이다.
  - 프로그램에게 추가적인 정보를 제공해 주는 메타데이터라고 볼 수 있다.
- 스프링의 주요 어노테이션
  - @ComponentScan
    - 빈으로 등록될 준비를 마친 클래스들을 스캔하여, 빈으로 등록해 주는 어노테이션이다.
    - @Component, @Service, @Repository, @Controller, @Configuration이 그 대상이 된다.
  - @Component
    - 개발자가 생성한 Class를 Spring의 Bean으로 등록할 때 사용하는 어노테이션이다.
  - @Bean
    - 개발자가 직접 제어가 불가능한 외부 라이브러리 등을 Bean으로 만들려 할 때 사용하는 어노테이션이다.
  - @Configuration
    - 설정 클래스임을 명시하거나 Bean을 등록하고자 할 때 사용하는 어노테이션이다.
    - @Configuration을 클래스에 적용하고 @Bean을 해당 Class의 method에 적용하면 @Autowired로 Bean을 부를 수 있다.
  - @Autowired
    - 속성(field), setter method, constructor(생성자)에서 사용하며 Type에 따라 알아서 Bean을 주입해 준다.
  - @Controller
    - Presentation Layer의 MVC Controller에 사용한다.
    - 스프링 웹 서블릿에 의해 웹 요청을 처리하는 컨트롤러 빈으로 선정한다.
  - @RestController
    - @Controller와 유사하나 컨트롤러가 REST 방식을 처리하기 위한 것임을 명시한다.
    - View로 응답하는 것이 아니라 반환 결과를 JSON 형태로 반환한다.
  - @Service
    - Service Class에서 쓰인다.
    - 비즈니스 로직을 수행하는 Class라는 것을 나타내는 용도이다.
  - @Repository
    - DAO 또는 Repository 클래스에 사용한다.
    - DataAccessException 자동 변환과 같은 AOP 적용 대상을 선정하기 위해 사용한다.
  - @Value
    - properties와 같은 설정 파일에서 값을 가져와 적용할 때 사용한다.
  - @Valid
    - 유효성 검증이 필요한 객체임을 지정한다.
  - @RequestBody
    - 요청 데이터(JSON이나 XML 형식)를 바로 Class나 model로 매핑하기 위한 Annotation이다.
  - @ResponseBody
    - HttpMessageConverter를 이용하여 JSON 혹은 xml로 요청에 응답할 수 있게 해주는 Annotation이다.
    - view가 아닌 JSON 형식의 값을 응답할 때 사용하는 Annotation으로, 문자열을 리턴하면 그 값이 http response header가 아닌 response body에 들어간다.
  - @Transactional
    - 데이터베이스 트랜잭션을 설정하고 싶은 method에 Annotation을 적용하면 method 내부에서 일어나는 데이터베이스 로직이 전부 성공하게 되거나 데이터베이스 접근 중 하나라도 실패하면 다시 롤백할 수 있게 해주는 Annotation이다.
  - @Cacheable (`org.springframework.cache.annotation`)
    - method 앞에 지정하면 해당 method를 최초에 호출하면 캐시에 적재하고 다음부터는 동일한 method 호출이 있을 때 캐시에서 결과를 가져와서 return하므로 method 호출 횟수를 줄여주는 Annotation이다.
    - 아래 `[JPA] 2차 캐시` 항목에 나오는 `jakarta.persistence.Cacheable`과 이름만 같고 전혀 다른 기술이다. 이쪽은 스프링의 캐시 추상화로 **임의의 메서드 반환값**을 캐싱하는 것이고, 그쪽은 JPA가 **엔티티**를 2차 캐시에 올리도록 지정하는 것이다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/145)
<br><br><br>



## @Value VS @ConfigurationProperties
- 용도
  - 스프링의 properties나 yaml에 있는 값들을 사용하기 위한 어노테이션이다.
- @Value
  - 단일 값 주입만 할 수 있다.
  - RelaxedBinding이 불가능하다.
  - SpEL 적용이 가능하다.
- @ConfigurationProperties
  - 복수의 값을 바인딩할 수 있다.
  - RelaxedBinding이 가능하다.
  - SpEL 적용이 불가능하다.
- RelaxedBinding과 SpEL
  - RelaxedBinding
    - 프로퍼티 값의 이름이 조금 달라도 유연하게 바인딩을 시켜주는 규칙을 의미한다.
    - Environment 프로퍼티 값과 Bean 프로퍼티 이름이 정확히 일치할 필요가 없다.
    - 프로퍼티와 환경 변수들의 구분을 어느 정도 유연한 규칙으로 동일하게 인식하기 때문이다.
    - 프로퍼티의 값이 root.path=/dev와 같이 정의되어 있다고 가정할 때, Bean 프로퍼티 이름이 String rootPath여도 유연한 규칙을 통해 동일하게 인식해서 값을 매핑시켜 준다.
  - SpEL
    - Spring Expression Language는 SpEL로 많이 표기한다.
    - SpEL 표현식은 # 기호로 시작하며 중괄호로 묶어서 표현한다. : #{표현식}
    - Ex)
      ``` java
      @Value("#{1 == 1}") // true
      private boolean boolTmp;

      @Value("#{some.property != null ? some.property : 'test'}") // null인 경우 test 주입
      private String strTmp;
      ``` 
- Ref.
[dhkim's development blog](https://velog.io/@dhkim1522/SpringBoot-%EC%99%B8%EB%B6%80-%ED%94%84%EB%A1%9C%ED%8D%BC%ED%8B%B0-%EC%A0%81%EC%9A%A9-Value-ConfigurationProperties),
[호준송](https://hojunking.tistory.com/125)
<br><br><br>



## 주요 HTTP 메서드(GET, POST, PUT, PATCH, DELETE)
- GET
  - GET 메서드는 리소스의 조회를 위해 사용한다.
  - 서버에 전달하고 싶은 데이터가 있다면 query(쿼리 파라미터, 쿼리 스트링)에 담아 보낸다.
- POST
  - POST 메서드는 요청 데이터의 처리를 목적으로 사용한다.
  - 메시지 바디를 통해 서버로 요청 데이터를 전달하면, 서버는 정해진 로직에 따라 요청 데이터를 처리한다.
  - 주로, 전달된 데이터를 이용하여 신규 리소스를 등록하거나 프로세스를 처리한다.
- PUT
  - PUT 메서드는 리소스 전체를 대체한다. 즉, 덮어쓰기를 수행한다고 볼 수 있다.
  - 기존 리소스가 없을 경우 새로 생성한다.
  - POST와의 차이점은 클라이언트가 리소스의 위치를 알고 URI를 명시해야 한다는 점이다.
- PATCH
  - PATCH 메서드는 리소스를 부분 변경한다.
  - 부분 변경이 필요한 상황에서 PATCH를 사용할 수 없다면 POST를 사용한다.
- DELETE
  - DELETE 메서드는 리소스를 제거한다.
- 멱등성(Idempotent)과 안전성(Safe)
  - 멱등성(Idempotent) : 동일한 요청을 여러 번 수행해도 결과가 동일하게 유지되는 성질을 의미한다.
    - GET, PUT, DELETE는 멱등성을 만족한다.
    - POST, PATCH는 멱등성을 만족하지 않는다.
  - 안전성(Safe) : 요청을 수행해도 서버의 리소스 상태를 변경하지 않는 성질을 의미한다.
    - GET, HEAD, OPTIONS는 안전한 메서드이다.
- Ref.
[woply](https://velog.io/@woply/HTTP-%EC%A3%BC%EC%9A%94-%EB%A9%94%EC%84%9C%EB%93%9C-5%EA%B0%80%EC%A7%80-%EC%A0%95%EB%A6%ACGET-POST-PUT-PATCH-DELETE)
<br><br><br>



## REST(Representational State Transfer)와 RESTful
- REST(Representational State Transfer)란?
  - 자원을 이름(자원의 표현)으로 구분하여 해당 자원의 상태(정보)를 주고받는 모든 것을 의미한다.
  - HTTP URI를 통해 자원을 명시하고, HTTP Method(POST, GET, PUT, DELETE)를 통해 해당 자원에 대한 CRUD를 수행한다.
- REST의 구성 요소
  - 자원(Resource) : HTTP URI
  - 자원에 대한 행위(Verb) : HTTP Method
  - 자원에 대한 행위의 내용 (Representations) : HTTP Message Payload
- RESTful이란?
  - REST의 원리를 따르는 시스템을 의미한다.
- RESTful의 제약조건
  - 클라이언트-서버(Client-Server)
    - 관심사의 명확한 분리가 선행되면 서버의 구성 요소가 단순화되고, 확장성이 향상되어 여러 플랫폼을 지원할 수 있다.
  - 무상태성(Stateless)
    - 서버에 클라이언트의 상태 정보를 저장하지 않는 것을 말한다.
    - 단순히 들어오는 요청만 처리하여 구현을 더 단순화시킨다.
  - 캐시 가능(Cacheable)
    - 클라이언트의 요청에 대한 응답을 캐시할 수 있어야 한다.
  - 계층화 시스템(Layered System)
    - 서버는 중개서버나 로드 밸런싱, 공유 캐시 등의 기능을 사용하여 확장성 있는 시스템을 구성할 수 있다.
  - 코드 온 디맨드(Code on demand)
    - 클라이언트 서버에서 자바 애플릿, 자바스크립트 실행 코드를 전송받아 기능을 일시적으로 확장할 수 있다.
  - 인터페이스 일관성(Uniform interface)
    - URI로 지정된 리소스에 균일하고 통일된 인터페이스를 제공한다.
    - 아키텍처를 단순하게 분리하여 독립적으로 만들 수 있다.
- Ref.
[soom](https://velog.io/@soom/REST-Representational-State-Transfer),
[슬기로운 개발생활](https://dev-coco.tistory.com/m/97?category=1009704)
<br><br><br>



## Hateoas(Hypermedia As The Engine Of Application State)
- Hateoas란?
  - 클라이언트의 요청으로부터 응답을 할 때, 요청 이외의 관련된 URI를 응답에 추가적으로 포함시켜 반환하는 개념이다.
  - 예를 들어, 클라이언트가 사용자를 조회했을 때 사용자 정보만 응답하는 것이 아니라 '사용자 수정', '사용자 삭제' 등을 처리할 수 있는 링크를 같이 포함하여 응답하는 것을 예시로 들 수 있다.
- 장점
  - 요청 URI가 변경되더라도 클라이언트는 이에 대응하여 코드를 변경하지 않아도 된다.
  - Resource가 포함된 URI를 보여주기 때문에, Resource에 대한 신뢰도를 높일 수 있다.
- 단점
  - 전달되는 data의 크기가 커져서 네트워크 오버헤드가 생길 수 있다.
  - 링크가 복잡해질 수 있다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/28)
<br><br><br>



## CORS
- CORS란?
  - 교차 출처 리소스 공유(Cross-origin Resource Sharing)는 추가 HTTP 헤더를 사용하여, 한 출처에서 실행 중인 웹 애플리케이션이 다른 출처의 선택한 자원에 접근할 수 있는 권한을 부여하도록 브라우저에 알려주는 체제이다.
- 출처(Origin)란?
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/ab8e57b2-8ff9-454c-9f3e-d62489c8fe3a)
  - 출처(Origin)란 위의 URL 구조에서 Protocol, Host, Port를 합친 것을 의미한다.
  - 즉, 다른 출처란 Protocol, Host, Port 중 한 개라도 다른 것을 의미한다.
- 동일 출처 정책(Same-Origin Policy)이란?
  - CORS policy 오류가 발생하는 이유는 브라우저가 동일 출처 정책(Same-Origin Policy, SOP)을 지켜서 다른 출처의 리소스 접근을 금지하기 때문이다.
- Simple Request와 Preflighted Request
  - Simple Request
    - GET, HEAD, POST 중 하나의 메서드를 사용하고, Content-Type이 제한된 값(예: text/plain, multipart/form-data, application/x-www-form-urlencoded) 중 하나이며, 커스텀 헤더를 사용하지 않는 등 특정 조건을 만족하는 경우, Preflight 요청 없이 바로 본 요청을 전송한다.
  - Preflighted Request
    - 위 조건을 만족하지 않는 요청(PUT, DELETE 등의 메서드 사용, application/json Content-Type 사용, 커스텀 헤더 사용 등)의 경우, 브라우저가 실제 요청을 보내기 전에 OPTIONS 메서드로 서버에 해당 요청이 허용되는지 사전 확인(Preflight)을 한다.
    - 서버가 Access-Control-Allow-Origin, Access-Control-Allow-Methods 등의 응답 헤더로 허용 여부를 응답해야 실제 요청이 전송된다.
- Ref.
[Beomy](https://beomy.github.io/tech/browser/cors/)
<br><br><br>



## CI/CD
- CI/CD란?
  - CI(지속적 통합)와 CD(지속적 제공/배포)를 합쳐 부르는 말로, 코드 변경 사항을 자주 통합하고 자동화된 과정을 통해 안정적으로 릴리즈까지 이어지도록 하는 개발 문화이자 파이프라인을 뜻한다.
- CI(Continuous Integration, 지속적 통합)
  - 여러 개발자가 작성한 코드 변경 사항을 하루에도 여러 번, 자주 공통 저장소(메인 브랜치)에 병합하고, 그때마다 자동으로 빌드와 테스트를 수행하는 것을 의미한다.
  - 병합 주기가 짧을수록 코드 충돌이나 버그를 조기에(작은 단위로) 발견할 수 있어, 뒤늦게 대규모로 충돌이 발생하는 것을 방지할 수 있다.
  - 일반적인 단계: 코드 커밋/푸시 → 자동 빌드 → 정적 분석(Lint) → 단위/통합 테스트 → 빌드 아티팩트(jar, war, Docker 이미지 등) 생성.
- CD(Continuous Delivery / Continuous Deployment, 지속적 제공/배포)
  - 이름은 같은 CD지만 두 용어는 "사람의 최종 승인이 개입하는지 여부"에서 차이가 있다.
  - Continuous Delivery(지속적 제공): CI를 통과한 빌드 산출물을 언제든지 배포할 수 있는 상태로 만들어두되, 실제 운영 환경으로의 배포는 사람이 수동으로 승인(버튼 클릭 등)해야 진행되는 방식이다.
  - Continuous Deployment(지속적 배포): 사람의 개입 없이, CI를 통과한 모든 변경 사항이 테스트를 거쳐 자동으로 운영 환경까지 배포되는 방식이다. 배포 자동화 수준이 가장 높지만, 그만큼 테스트 신뢰도가 충분히 확보되어야 안전하게 적용할 수 있다.
- CI/CD 파이프라인과 도구
  - 파이프라인(Pipeline)은 코드 커밋부터 운영 배포까지의 일련의 자동화된 단계를 정의한 것이다.
  - 대표적인 도구로는 Jenkins, GitHub Actions, GitLab CI, CircleCI, ArgoCD(GitOps 기반 CD) 등이 있다.
- CI/CD 도입의 이점
  - 코드 통합/테스트/배포가 자동화되어 반복적인 수작업을 줄이고, 사람의 실수로 인한 배포 오류 가능성을 낮출 수 있다.
  - 변경 사항을 자주, 작은 단위로 배포하게 되어 문제가 발생했을 때 원인 파악과 롤백이 더 쉬워진다.
- Ref.
[jung_ho9 개발일지](https://velog.io/@leejungho9/CICD-%EB%9E%80)
<br><br><br>



## 배포 전략
- 인플레이스 배포 (In-place Deployment)
  - 현재 운영 중인 인프라에서 변경 사항이 있는 애플리케이션을 그대로 변경하는 방식.
- 롤링 배포(Rolling Update Deployment)
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/3b325f99-d29a-4452-bb3f-cfe768c6a582)
  - 롤링 배포는 사용 중인 인스턴스 내에서 새 버전을 점진적으로 교체하는 방식.
  - 무중단 배포의 가장 기본적인 방식.
  - 운영 중인 인스턴스를 순차적으로 재배포함으로써 서비스 운영 간 중단 없이 기능을 제공할 수 있다.
  - 배포 중간 단계에서 기존 버전/신규 버전이 함께 운영되어 일부 상황에서는 문제가 발생할 수 있다.
- 블루/그린 배포(Blue/Green Deployment)
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/40b3f8cd-b71d-4aa0-b352-9324bedce135)
  - 블루/그린 배포는 동일한 구성의 새로운 인프라를 활용해 변경 사항이 있는 애플리케이션을 실행하는 방식.
  - 로드밸런서의 트래픽을 그린 인프라로 옮겨 변경사항이 적용된 인프라로 트래픽을 한 번에 이동하는 방식.
  - 두 개의 인프라를 구축하여 사용해야 하기 때문에 서버 비용이 추가적으로 발생할 수 있다.
    - 블루 : 기존에 운영되던 인프라.
    - 그린 : 새로운 변경사항이 적용될 인프라.
- 카나리 배포(Canary Deployment)
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/a8ec55ce-a434-42ef-b61c-c73248a7c42f)
  - 카나리 배포는 단계적으로 전환하는 방식.
  - 카나리 배포의 핵심은 일부분에 새로운 버전을 배포한 후에 특정 사용자들에게만 새로운 버전으로 접근되도록 라우팅하는 것이다.
  - 테스트 후 새로운 버전을 모두 반영한다.
  - 기존 버전/신규 버전이 함께 운영되어 일부 상황에서는 문제가 발생할 수 있다.
- 롤백과 롤포워드
  - 롤백(Rollback)은 직전 버전으로 되돌리는 것이고, 롤포워드(Roll-forward)는 문제를 고친 새 버전을 빠르게 다시 배포하는 것이다. 블루/그린은 트래픽만 되돌리면 되어 롤백이 가장 빠르고, 롤링 배포는 이전 버전으로 다시 순차 교체해야 해서 상대적으로 오래 걸린다.
  - DB 스키마 변경이 함께 나간 경우에는 애플리케이션만 되돌려도 복구되지 않는다. 그래서 이전 버전과 새 버전이 모두 동작할 수 있도록 `컬럼 추가 → 양쪽 호환 코드 배포 → 사용하지 않는 컬럼 제거` 순으로 나누어 적용하는 확장-축소(Expand-Contract) 방식이 안전하다.
- 피처 플래그(Feature Flag)
  - 배포와 기능 공개를 분리하는 기법이다. 새 코드를 플래그로 감싸 꺼진 상태로 배포해두고, 설정 값만 바꿔 기능을 켜거나 끈다.
  - 문제가 생겼을 때 재배포 없이 즉시 되돌릴 수 있고, 특정 사용자 그룹에만 먼저 여는 점진적 공개도 가능하다. 다만 플래그가 쌓이면 코드 분기와 테스트 경우의 수가 늘어나므로, 공개가 끝난 플래그는 제거하는 관리가 필요하다.
- Ref.
[Gelog](https://velog.io/@gehwan96/CICD-%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5-%EC%A0%95%EB%A6%AC),
[뽀뽀이 부부의 IT 이야기](https://jihuni1026.tistory.com/5)
<br><br><br>



## PRG(POST-Redirect-GET) 패턴
- PRG 패턴이란?
  - 웹 디자인 패턴 중 하나로 POST 요청에 대한 응답으로 리다이렉트를 통해 GET 요청을 할 수 있도록 처리하는 패턴이다.
- 상세 순서
  - 클라이언트는 HTTP POST 요청을 한다.
  - 서버는 클라이언트에게 'URL'과 'GET 요청으로 Redirect할 수 있는 응답코드(302)'를 응답한다.
  - Redirection을 통해 서버에게 응답받은 URL로 GET 요청을 한다.
- 적용하지 않았을 시 문제점
  - 데이터를 POST 요청으로 보낸 후 클라이언트가 새로고침을 할 경우, 중복 요청이 발생하여 예기치 않은 문제점이 발생할 수 있다.
- Ref.
[Gofo](https://gofo-coding.tistory.com/entry/PRG-%ED%8C%A8%ED%84%B4-Post-%E2%86%92-Redirect-%E2%86%92-Get)
<br><br><br>



## Maven과 Gradle
- 빌드와 빌드 관리 도구
  - Maven과 Gradle은 모두 빌드 관리 도구이다.
  - 빌드(Build)
    - 빌드는 소스코드 파일을 컴퓨터에서 실행할 수 있는 독립적인 형태로 변환하는 과정과 결과를 말한다.
    - 개발자가 작성한 소스코드(.java), 프로젝트에서 쓰인 각각의 파일 및 자원(.xml, .jpa, .jpg, properties)을 jvm이나 톰캣 같은 WAS가 인식할 수 있도록 패키징하는 과정 및 결과물을 일컫는다.
  - 빌드 관리 도구(Build Tool)
    - 빌드 도구란, 소스코드에서 애플리케이션을 생성하면서 여러 가지 외부 라이브러리를 사용하는데, 빌드 관리 도구를 사용하게 되면 사용자가 이를 관리하지 않아도 된다.
    - 빌드 관리 도구는 다음과 같은 작업을 수행한다.
      1. 종속성 다운로드 - 전처리(Preprocessing)
      2. 소스코드를 바이너리 코드로 컴파일(Compile)
      3. 바이너리 코드를 패키징(Packaging)
      4. 테스트 실행(Testing)
      5. 프로덕션 시스템에 배포(distribution)
    - 빌드 툴로는 Ant, Maven, Gradle 등이 있다.
- Maven
  - Maven은 Java 전용 프로젝트 관리 도구로서 Lifecycle 관리 목적 빌드 도구이며, Apache Ant의 대안으로 만들어졌다.
  - 정해진 Lifecycle에 의하여 작업을 수행하며, 전반적인 프로젝트 관리 기능을 포함하고 있다.
  - Maven은 clean, default(build), site라는 3개의 서로 독립된 Lifecycle을 가지며, 각 Lifecycle은 순차적인 여러 Phase로 구성된다. (하나로 이어지는 단일 체인이 아니다.)
    - clean Lifecycle : 이전 빌드에서 생성된 파일들을 삭제한다. (pre-clean → clean → post-clean)
    - default Lifecycle : 실제 프로젝트를 컴파일, 테스트, 패키징, 배포하는 핵심 Lifecycle이다.
    - site Lifecycle : 프로젝트 문서(사이트)를 생성 및 배포한다. (pre-site → site → post-site → site-deploy)
  - default Lifecycle의 주요 Phase (특정 Phase를 실행하면 그 이전의 모든 Phase가 순차적으로 함께 실행된다.)
    - validate : 프로젝트가 올바른지 확인하고 필요한 모든 정보를 사용할 수 있는지 확인하는 단계
    - compile : 프로젝트 소스코드를 컴파일하는 단계
    - test : 단위 테스트를 수행하는 단계. 테스트 실패 시 빌드 실패로 처리하며, 스킵이 가능하다.
    - package : 실제 컴파일된 소스 코드와 리소스들을 jar, war 등 배포를 위한 패키지로 만든다.
    - verify : 통합 테스트 결과에 대한 검사를 실행하여 품질 기준을 충족하는지 확인한다.
    - install : 만들어진 package를 로컬 저장소(repository)에 설치하여, 다른 로컬 프로젝트에서 라이브러리로 참조할 수 있게 한다.
    - deploy : 만들어진 package를 원격 저장소에 release하는 단계
- Gradle
  - Maven을 대체할 수 있는 프로젝트 구성 관리 및 범용 빌드 툴이며, Ant Builder와 Groovy script를 기반으로 구축되어 기존 Ant의 역할과 배포 스크립트의 기능을 모두 사용 가능하며 스프링부트와 안드로이드에서 사용된다.
  - 증분 빌드와 빌드 캐시를 지원해, 변경된 부분만 다시 빌드하므로 반복 빌드에서 Maven보다 빠른 경우가 많다. (다만 "몇 배 빠르다"는 수치는 프로젝트 구성과 캐시 적용 여부에 크게 좌우되므로 일률적으로 말하기는 어렵다.) Java 외에 C/C++, Python 등 다양한 언어의 빌드도 지원한다.
  - 빌드 스크립트는 Groovy DSL(`build.gradle`)과 Kotlin DSL(`build.gradle.kts`) 중 선택할 수 있으며, Kotlin DSL은 IDE의 자동 완성·타입 체크를 받을 수 있다는 이점이 있다.
- Gradle의 장점
  - 가독성
    - 코딩에 의한 간결한 정의가 가능하므로 가독성이 좋다.
  - 재사용 용이
    - 설정 주입 방식(Configuration Injection)을 사용하므로 재사용에 용이하다.
  - 구조적인 장점
    - Build Script를 Groovy 기반의 DSL(Domain Specific Language)을 사용하여 코드로서 설정 정보를 구성하므로 구조적인 장점이 있다.
  - 편리함
    - Gradle 설치 없이 Gradle wrapper를 이용하여 빌드를 지원한다.
  - 멀티 프로젝트
    - Gradle은 멀티 프로젝트 빌드를 지원하기 위해 설계된 빌드 관리 도구이다.
  - Maven 지원
    - Maven을 완전 지원한다.
  - 빌드와 테스트 실행 속도
    - 빌드와 테스트 실행 결과 Gradle이 더 빠르다.
    - 캐시를 사용하므로 테스트 반복 시 실행 결과 시간의 차이가 더 커진다.
- Ref.
[smlee](https://velog.io/@leesomyoung/Maven%EA%B3%BC-Gradle%EC%9D%98-%EC%B0%A8%EC%9D%B4-%EB%B0%8F-%EB%B9%84%EA%B5%90)
<br><br><br>



## [JPA] 영속성 관리
- 영속성 컨텍스트란?
  - 영속성 컨텍스트는 엔티티를 영구 저장하는 환경이다.
  - 엔티티 매니저를 통해서 영속성 컨텍스트에 접근할 수 있고, 영속성 컨텍스트를 관리할 수 있다.
- 엔티티의 생명주기
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/5ecec14d-0b5e-4fbb-a780-c8581408ff6f)
  - 비영속(new/transient)
    - 영속성 컨텍스트와 전혀 관계가 없는 새로운 상태
  - 영속(managed)
    - 영속성 컨텍스트에 의해 관리되는 상태
  - 준영속(detached)
    - 영속성 컨텍스트에 저장되었다가 분리된 상태
  - 삭제(remove)
    - 삭제된 상태
- 영속성 컨텍스트의 특징
  - 1차 캐시
    - 영속성 컨텍스트에 1차 캐시 존재
    - 캐시는 map 형태로 key-value 저장
  - 동일성 보장
    - 같은 트랜잭션 안에서 같은 객체는 == 비교를 보장한다.
  - 트랜잭션을 지원하는 쓰기 지연
    - 한 트랜잭션 안에서 DB에 보낼 쿼리문을 모았다가 한 번에 보냄으로써 네트워크 부하를 줄일 수 있다.
  - 변경 감지
    - 영속성 컨텍스트에서 보관하는 데이터에 변경이 일어났는지 확인이 가능하다.
    - 만약 변경이 일어났다면 JPA가 UPDATE 쿼리문을 날려주기 때문에 값을 변경 후에 UPDATE 쿼리를 명시적으로 수행하지 않아도 된다.
  - 지연 로딩
    - 연관된 객체를 바로 조회하지 않고, 값이 사용되는 시점에 DB에서 가져온다.
- Ref.
[공부기록](https://velog.io/@suk13574/JPA-%EC%98%81%EC%86%8D%EC%84%B1-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8%EC%9D%98-%EC%A0%84%EB%B0%98%EC%A0%81%EC%9D%B8-%EC%9D%B4%ED%95%B4%EA%B0%9C%EB%85%90-%EC%9E%A5%EC%A0%90-%EB%8F%99%EC%9E%91-%EB%B0%A9)
<br><br><br>



## [JPA] 2차 캐시(Second-Level Cache)
- 1차 캐시와의 차이
  - 1차 캐시(앞서 정리한 `[JPA] 영속성 관리` 참고)는 영속성 컨텍스트, 즉 하나의 트랜잭션(또는 EntityManager) 범위 안에서만 유효한 캐시이다. 트랜잭션이 끝나면 함께 사라지며, 여러 트랜잭션(여러 사용자 요청)끼리는 캐시를 공유하지 않는다.
  - 2차 캐시는 애플리케이션(또는 서버) 전체에서 공유되는 캐시로, 하나의 트랜잭션이 끝나도 유지되며 여러 트랜잭션에 걸쳐 같은 엔티티를 재사용할 수 있다. 1차 캐시에서 찾지 못한 엔티티를 DB에 가기 전에 한 번 더 확인하는, 1차 캐시와 DB 사이의 중간 계층이라고 볼 수 있다.
- 동작 방식
  - 엔티티를 2차 캐시에 보관할 때는 엔티티 객체 자체가 아니라, 그 엔티티를 복사한 값(DTO와 유사한 형태)을 저장한다. 여러 트랜잭션이 같은 엔티티 객체를 동시에 변경하는 위험을 피하기 위해서다.
  - 조회 시 1차 캐시 → 2차 캐시 → DB 순서로 확인하며, 2차 캐시에서 찾으면 그 값을 복사해 현재 영속성 컨텍스트(1차 캐시)에 넣어준 뒤 반환한다.
- 사용 방법과 주의점
  - JPA 표준 어노테이션 `@Cacheable`(또는 하이버네이트의 `@org.hibernate.annotations.Cache`)을 엔티티에 붙이고, Ehcache/Redis 등의 캐시 프로바이더를 연동해 사용한다.
  - 자주 조회되지만 자주 변경되지 않는 데이터(예: 공통 코드, 카테고리 정보)에 적용하기 좋으며, 변경이 잦은 엔티티에 적용하면 캐시 무효화 비용이 커지고 여러 서버(분산 환경)를 쓸 경우 캐시 정합성 관리가 까다로워질 수 있다.
  - 연관관계가 있는 엔티티를 캐싱할 때는 연관된 엔티티/컬렉션까지 캐시 전략을 함께 설정해주지 않으면, 캐시된 엔티티를 통해 연관 엔티티에 접근할 때 매번 추가 쿼리가 나가는 등 의도치 않은 동작이 발생할 수 있다.
<br><br><br>



## [JPA] N+1 문제
- N+1 문제란?
  - 연관관계가 설정된 엔티티를 조회할 때, 최초 1번의 쿼리(조회 대상 엔티티 조회)와는 별개로 연관된 엔티티를 조회하기 위한 쿼리가 N번 추가로 발생하는 문제이다.
  - 예를 들어 팀(Team) 1개에 소속된 회원(Member)이 여러 명인 구조에서 팀 목록을 조회(1번 쿼리)한 후, 각 팀에 속한 회원을 조회하면 팀의 개수(N)만큼 추가 쿼리가 발생한다.
- 발생 원인
  - 즉시 로딩(EAGER) : JPQL은 글로벌 페치 전략을 무시하고 우선 대상 엔티티만 조회하는 쿼리를 실행한 뒤, 즉시 로딩으로 설정된 연관 엔티티를 조회하기 위해 각 엔티티마다 추가 쿼리를 실행한다.
  - 지연 로딩(LAZY) : 조회 시점에는 프록시 객체만 반환되지만, 이후 반복문 등에서 연관 엔티티를 실제로 사용하는 순간마다 추가 쿼리가 발생한다.
  - 즉, 페치 전략과 무관하게 연관 엔티티에 접근하는 시점에 N번의 추가 쿼리가 발생할 수 있다는 것이 핵심이다.
- 해결 방법
  - Fetch Join
    - JPQL에서 `join fetch`를 사용하여 연관된 엔티티를 한 번의 쿼리로 함께 조회한다.
    - 가장 널리 사용되는 방법이지만, 컬렉션을 Fetch Join할 경우 페이징 처리가 불가능하다는 제약이 있다.
  - @EntityGraph
    - 엔티티 조회 시점에 함께 로딩할 연관 엔티티를 지정하여, Fetch Join과 유사하게 한 번의 쿼리로 가져오도록 한다.
  - Batch Size 설정 (hibernate.default_batch_fetch_size)
    - 지연 로딩된 연관 엔티티를 조회할 때, N번의 개별 쿼리 대신 IN 절을 사용하여 지정한 size만큼 묶어서 조회한다.
  - DTO 직접 조회
    - 필요한 컬럼만 JPQL에서 DTO로 바로 조회하여 애초에 N+1이 발생할 여지를 없앤다.
- Ref.
[말 랑](https://ttl-blog.tistory.com/1135),
[하얀종이개발자](https://jh2021.tistory.com/21)
<br><br><br>



## [JPA] 즉시 로딩과 지연 로딩
- 즉시 로딩(Eager Loading)
  - 엔티티를 조회할 때 연관된 엔티티도 함께 조회하는 방식이다. (fetch = FetchType.EAGER)
  - 연관 엔티티를 항상 사용하는 경우 쿼리 횟수를 줄일 수 있지만, 불필요한 연관 엔티티까지 함께 조회되어 성능 저하 및 N+1 문제를 유발할 수 있다.
  - @ManyToOne, @OneToOne의 기본 전략이다.
- 지연 로딩(Lazy Loading)
  - 연관된 엔티티를 실제로 사용하는 시점에 조회하는 방식이다. (fetch = FetchType.LAZY)
  - 조회 시점에는 프록시 객체를 반환하고, 프록시의 메서드를 최초로 호출하는 시점에 초기화(실제 쿼리 실행)가 이루어진다.
  - 불필요한 연관 엔티티 조회를 방지할 수 있지만, 사용 시점마다 추가 쿼리가 발생할 수 있어 N+1 문제의 원인이 되기도 한다.
  - @OneToMany, @ManyToMany의 기본 전략이다.
- 실무에서의 권장 사항
  - 모든 연관관계는 기본적으로 지연 로딩(LAZY)으로 설정하고, 필요한 경우에 한해 Fetch Join, @EntityGraph 등을 이용하여 필요한 시점에 명시적으로 함께 조회하는 것이 권장된다.
  - 즉시 로딩은 예상치 못한 시점에 의도하지 않은 쿼리(N+1 등)를 발생시킬 수 있어 성능 예측이 어렵다.
- LazyInitializationException (지연 로딩의 대표적인 함정)
  - 지연 로딩은 프록시를 반환해두고 실제 사용 시점에 쿼리를 날리는데, 그 시점에 **영속성 컨텍스트(그리고 DB 커넥션)가 이미 닫혀 있으면** 프록시를 초기화할 수 없어 `LazyInitializationException`이 발생한다.
  - 전형적인 발생 지점은 트랜잭션이 끝난 뒤인 컨트롤러·뷰 템플릿에서 연관 엔티티에 접근하거나, 엔티티를 그대로 응답으로 내보내 Jackson이 직렬화하면서 모든 필드를 건드리는 경우다.
  - 해결책은 "필요한 데이터를 트랜잭션 안에서 미리 다 가져오는 것"이다. 서비스 계층에서 Fetch Join이나 `@EntityGraph`로 함께 조회하거나, 트랜잭션 안에서 DTO로 변환해 반환한다. (엔티티를 그대로 컨트롤러 밖으로 내보내지 않는 것이 근본적인 예방책이다.)
  - 프록시가 초기화되었는지는 `Hibernate.isInitialized(entity)`로 확인할 수 있다.
- OSIV(Open Session In View)
  - 스프링 부트는 `spring.jpa.open-in-view` 옵션이 **기본값 true**로, 영속성 컨텍스트를 트랜잭션 종료 시점이 아니라 **HTTP 응답이 끝날 때까지** 열어둔다. 덕분에 컨트롤러나 뷰에서 지연 로딩을 해도 위의 예외가 발생하지 않는다.
  - 문제는 영속성 컨텍스트가 살아 있는 동안 **DB 커넥션도 함께 반환되지 않고 유지**된다는 점이다. 비즈니스 로직이 끝난 뒤 외부 API 호출이나 렌더링이 오래 걸리면, 그 시간만큼 커넥션을 붙잡고 있게 되어 트래픽이 몰릴 때 커넥션 풀이 고갈될 수 있다.
  - 그래서 트래픽이 많은 서비스에서는 OSIV를 끄는(`false`) 선택을 하는데, 이때는 지연 로딩을 트랜잭션 밖에서 쓸 수 없게 되므로 **서비스 계층에서 Fetch Join이나 DTO 변환으로 필요한 데이터를 모두 채워서 반환**하도록 설계해야 한다.
  - 정리하면 OSIV는 "개발 편의성(지연 로딩을 아무 데서나 사용) ↔ 커넥션 점유 시간(확장성)"의 트레이드오프다.
- Ref.
[땡글이](https://velog.io/@ddangle/%EC%A6%89%EC%8B%9C-%EB%A1%9C%EB%94%A9%EA%B3%BC-%EC%A7%80%EC%97%B0-%EB%A1%9C%EB%94%A9-%EB%B9%84%EA%B5%90),
[dev john](https://study-easy-coding.tistory.com/137)
<br><br><br>



## [JPA] equals와 hashCode
- 복합키에서 equals() 및 hashCode()를 구현하는 이유
  - 영속성 컨텍스트는 엔티티의 식별자를 키로 사용해서 엔티티를 관리한다.   
    그리고 식별자를 비교할 때 equals()와 hashCode()를 사용한다.   
    따라서, 식별자 객체의 동등성(equals)이 지켜지지 않으면 예상과 다른 엔티티가 조회되거나 엔티티를 찾을 수 없는 등 영속성 컨텍스트가 엔티티를 관리하는 데 문제가 발생하므로, 복합 키는 equals()와 hashCode()를 필수로 구현해야 한다.
- Ref.
[modiday](https://modimodi.tistory.com/14),
[Medium](https://xeounxzxu.medium.com/jpa-about-equals-and-hashcode-9456224253d5)
<br><br><br>



## [JPA] 낙관적 락(Optimistic Lock)과 비관적 락(Pessimistic Lock)
- 낙관적 락(Optimistic Lock)과 비관적 락(Pessimistic Lock)
  - JPA를 사용하여 데이터베이스와 연결된 애플리케이션을 개발할 때, 동시성 처리와 관련된 이슈가 발생할 수 있다.
  - 이러한 이슈를 해결하기 위한 방법 중 하나는 락(lock)을 사용하는 것이고, 락에는 낙관적 락과 비관적 락이 있다.
- 낙관적 락(Optimistic Lock)
  - 낙관적 락은 충돌이 거의 발생하지 않을 것이라고 가정하고, 충돌이 발생한 경우에 대비하는 방식이다.
  - 낙관적 락은 JPA에서 버전(Version) 속성을 이용하여 구현할 수 있다.
  - 낙관적 락의 특징으로는 충돌 발생 확률이 낮고, 지속적인 락으로 인한 성능 저하를 막을 수 있다.
  - 장단점
    - 장점: 리소스 경쟁이 적고 락으로 인한 성능 저하가 적다.
    - 단점: 충돌 발생 시 처리해야 할 외부 요인이 존재한다.
- 비관적 락(Pessimistic Lock)
  - 비관적 락은 충돌이 발생할 확률이 높다고 가정하여, 실제로 데이터에 액세스하기 전에 먼저 락을 걸어 충돌을 예방하는 방식이다.
  - 비관적 락은 JPA에서 제공하는 LockModeType을 사용하여 구현할 수 있다.
  - 장단점
    - 장점: 충돌 발생을 미연에 방지하고 데이터의 일관성을 유지할 수 있다.
    - 단점: 동시 처리 성능 저하 및 교착상태(Deadlock) 발생 가능성이 있다.
- 낙관적 락은 내부적으로 어떻게 동작하는가?
  - 엔티티에 `@Version` 필드(int, Long, Timestamp 등)를 두면, JPA가 엔티티를 수정할 때마다 이 버전 값을 1씩 증가시킨다.
  - 핵심은 UPDATE 쿼리에 **읽을 당시의 버전을 조건으로 포함**시킨다는 점이다. 즉 `UPDATE item SET stock = ?, version = 2 WHERE id = ? AND version = 1` 형태가 되어, 그 사이에 다른 트랜잭션이 먼저 수정해 버전이 올라갔다면 **변경된 행이 0건**이 된다.
  - JPA는 변경된 행이 0건인 것을 감지해 `OptimisticLockException`(스프링에서는 `ObjectOptimisticLockingFailureException`)을 던진다. 즉 DB 락을 전혀 걸지 않고, "내가 읽은 이후 아무도 바꾸지 않았다"는 조건을 쓰기 시점에 검증하는 방식이다. (DB의 CAS 방식과 같은 원리다.)
  - ``` java
    @Entity
    public class Item {
        @Id @GeneratedValue
        private Long id;
        private int stock;

        @Version              // 이 필드 하나로 낙관적 락이 적용된다
        private Long version;
    }
    ```
- 낙관적 락 충돌 시의 처리 전략
  - 예외가 발생했다는 것은 "다른 사람이 먼저 수정했다"는 뜻이므로, 무조건 실패로 끝내기보다 **최신 데이터를 다시 읽어 재시도**하는 것이 일반적이다. 스프링에서는 `@Retryable`을 쓰거나 직접 재시도 루프를 구현한다.
  - 재시도해도 의미가 없는 경우(예: 사용자가 보고 있던 화면의 데이터가 이미 바뀜)에는 "다른 사용자가 먼저 수정했습니다"라는 안내로 사용자에게 선택을 넘긴다.
  - 주의할 점은 재시도가 트랜잭션 **밖에서** 이루어져야 한다는 것이다. 이미 예외가 발생한 트랜잭션은 롤백 대상이므로, 같은 트랜잭션 안에서 다시 시도하면 정상 동작하지 않는다.
- 주요 LockModeType
  - `OPTIMISTIC` : 읽기 시점에도 버전을 확인해, 읽은 데이터가 트랜잭션 종료 시점까지 바뀌지 않았음을 보장한다(읽기 전용 데이터의 정합성 확보).
  - `OPTIMISTIC_FORCE_INCREMENT` : 엔티티를 직접 수정하지 않아도 버전을 강제로 증가시킨다. 연관 엔티티가 바뀌었을 때 루트 엔티티의 버전도 올려 전체 묶음의 정합성을 맞추는 용도로 쓴다.
  - `PESSIMISTIC_READ` : 공유 락(shared lock). 다른 트랜잭션의 읽기는 허용하되 쓰기는 막는다. (DB 방언에 공유 락 구문이 없으면 Hibernate가 배타 락으로 승격시키는 경우도 있다.)
  - `PESSIMISTIC_WRITE` : 배타 락(exclusive lock). 실제로 `SELECT ... FOR UPDATE` 쿼리가 나가며, 비관적 락이라고 하면 보통 이것을 의미한다.
    - 주의할 점은 **일반 `SELECT`까지 막는 것은 아니라는 것**이다. MVCC를 쓰는 DB(MySQL InnoDB, PostgreSQL 등)에서 락 없는 일반 조회는 스냅샷을 읽으므로 대기 없이 그대로 수행된다. 대기하게 되는 것은 다른 트랜잭션의 **쓰기와, 락을 요구하는 읽기**(`FOR UPDATE`/`FOR SHARE`)다.
  - ``` java
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select i from Item i where i.id = :id")
    Optional<Item> findByIdForUpdate(@Param("id") Long id);
    ```
- 어떤 상황에 무엇을 선택하는가?
  - **충돌 빈도**가 판단 기준이다. 충돌이 드물다면 낙관적 락이 유리하다. 평소에는 락 비용이 전혀 없고, 드물게 발생하는 충돌만 예외로 처리하면 되기 때문이다.
  - 재고 차감, 선착순 쿠폰처럼 **같은 행에 요청이 몰리는 경우**에는 비관적 락이 낫다. 낙관적 락을 쓰면 대부분의 요청이 충돌 → 재시도를 반복하면서 오히려 처리량이 떨어지기 때문이다.
  - 비관적 락 사용 시에는 락을 잡은 채로 트랜잭션이 길어지지 않도록 주의해야 한다. 대기 중인 트랜잭션이 쌓이면 커넥션 풀이 고갈될 수 있고, 여러 행에 서로 다른 순서로 락을 잡으면 데드락이 발생한다. (`jakarta.persistence.lock.timeout` 힌트로 대기 시간을 제한할 수 있다.)
  - 트래픽이 매우 큰 선착순 처리에서는 DB 락 자체를 피하고, Redis의 원자적 연산이나 큐를 이용해 애플리케이션 앞단에서 동시성을 제어하기도 한다.
- Ref.
[우당탕탕](https://mozzi-devlog.tistory.com/37)
<br><br><br>



## CQRS
- CQRS란?
  - Command Query Responsibility Segregation의 약자로 도메인 모델을 다음의 두 가지 모델로 분리하는 패턴이다.
    - 상태를 변경하는 명령(Command)을 위한 모델
    - 상태를 제공하는 조회(Query)를 위한 모델
  - 명령을 처리하는 책임과 조회를 처리하는 책임을 분리하는 것이 CQRS의 핵심이다.
- 장점
  - 도메인 로직에만 집중할 수 있게 된다.
    - Command와 Query를 분리했기 때문에 OCP를 준수하는 도메인 모델을 만들 수 있다.
    - 이를 통해 결국 도메인 로직에 비즈니스 로직을 집중시킬 수 있다.
  - 데이터소스의 독립적인 크기 조정이 가능하다.
    - 시스템에 따라 다르지만, 일반적으로 Read 비중이 Write보다 훨씬 높은 경우가 많다.
    - 그러므로 Write DB가 물리적으로 나뉘어 있다면, 해당 DB 인스턴스는 작게 유지하고 Read DB 인스턴스에 더 높은 투자를 할 수 있다.
  - 단순한 쿼리
    - Query side에서는 Materialized View를 이용할 수 있는데, 이를 통해서 복잡한 조인 쿼리 없이 단순한 쿼리를 이용해서 원하는 정보를 얻어 올 수 있다.
- 단점
  - 복잡성이 올라간다.
    - Command side와 Query side를 명시적으로 분리하기 때문에 복잡성이 올라간다.
  - 즉시적인 일관성이 보장되지 않는다.
    - Command에 따른 데이터의 무결성이 잠시 동안 깨질 수 있다.
    - 이 말은 데이터의 일관성이 항상 보장되지 않을 수 있다는 뜻이다. (하지만 최종적으로는 데이터가 맞춰질 것이니 Eventual Consistency라고 할 수 있다.)
- Ref.
[Wonit](https://wonit.tistory.com/628),
[JaeHoney](https://jaehoney.tistory.com/255)
<br><br><br>



## lombok
- lombok이란?
  - 어노테이션 기반으로 Getter, Setter, 생성자, toString 등 반복적인 보일러플레이트 코드를 컴파일 시점에 자동으로 생성해주는 라이브러리이다.
- @Data, @Setter, @AllArgsConstructor 지양
  - @Data는 @Getter, @Setter, @ToString, @EqualsAndHashCode, @RequiredArgsConstructor를 한 번에 포함하는 어노테이션인데, 이 중 @Setter가 포함되어 있어 객체의 불변성을 해치고 어디서든 상태를 변경할 수 있게 만들어 유지보수를 어렵게 한다.
  - @Setter를 무분별하게 사용하면 의미 있는 메서드 없이 필드 값이 임의로 변경될 수 있어, 객체 지향적인 관점에서 지양하는 것이 좋다.
  - @AllArgsConstructor는 필드가 추가/변경될 때마다 생성자의 파라미터 순서와 의미가 바뀔 수 있어, 어떤 필드에 어떤 값이 채워지는지 코드만으로 파악하기 어렵고 실수를 유발하기 쉽다. 이 대신 @Builder나 목적이 명확한 생성자를 사용하는 것이 권장된다.
- @ToString 순환 참조
  - 양방향 연관관계를 가진 엔티티에 @ToString을 사용하면, 서로의 toString()을 무한히 호출하게 되어 StackOverflowError가 발생할 수 있다.
  - 이를 방지하기 위해서는 연관관계의 주인이 아닌 필드를 @ToString.Exclude로 제외하거나, 연관 엔티티 자체가 아닌 식별자(ID)만 출력하도록 구성해야 한다.
<br><br><br>



## Spring WebFlux
- Spring WebFlux란?
  - Spring 5부터 지원하는 완전 비동기(Async) & Non-Blocking 방식의 리액티브 웹 프레임워크이다.
  - Reactor 라이브러리를 기반으로 하며, Mono(0~1개의 데이터)와 Flux(0~N개의 데이터)라는 리액티브 타입을 이용해 데이터 스트림을 처리한다.
- 기존 Spring MVC와의 차이
  - Spring MVC는 요청마다 스레드를 하나씩 할당하는 Thread-per-Request(동기/블로킹) 모델을 사용하며, Servlet 기반 & Tomcat 등의 WAS 위에서 동작한다.
  - Spring WebFlux는 적은 수의 스레드(이벤트 루프)가 Non-Blocking I/O를 기반으로 다수의 요청을 처리하며, Netty 등의 비동기 서버 위에서 동작한다.
- 특징
  - Non-Blocking 방식이므로 스레드가 I/O 작업을 기다리며 대기(블로킹)하지 않고 다른 요청을 처리할 수 있어, 적은 리소스로도 높은 처리량을 기대할 수 있다.
  - 대량의 동시 커넥션(예: 스트리밍, 실시간 데이터)을 처리하는 환경에 적합하다.
  - 내부적으로 Blocking I/O(예: JDBC)를 사용하면 WebFlux의 이점을 살릴 수 없기 때문에, R2DBC와 같은 Non-Blocking 드라이버와 함께 사용해야 진가를 발휘한다.
  - 명령형(imperative) 코드에 비해 러닝 커브가 높고, 디버깅 및 트러블슈팅이 상대적으로 어렵다는 단점이 있다.
<br><br><br>



## 웹 브라우저에 URL 입력 시 일어나는 일련의 과정
1. 브라우저 주소창에 maps.google.com을 입력한다.
2. 브라우저가 maps.google.com의 IP 주소를 찾기 위해 캐시에서 DNS 기록을 확인한다.
    - DNS 기록을 찾기 위해서, 브라우저는 네 개의 캐시를 확인한다.
      1. DNS 쿼리는 우선 브라우저 캐시를 확인한다. 브라우저는 내가 이전에 방문한 웹 사이트의 DNS 기록을 일정 기간 동안 저장하고 있다.
      2. 브라우저는 OS 캐시를 확인한다. 브라우저 캐시에 원하는 DNS 레코드가 없다면, 브라우저가 내 컴퓨터 OS에 시스템 호출(`getaddrinfo()` 등의 이름 해석 함수)을 통해 DNS 기록을 가져온다.
      3. 브라우저는 라우터 캐시를 확인한다. 만약 컴퓨터에도 원하는 DNS 레코드가 없다면, 브라우저는 라우터에서 DNS 기록을 저장한 캐시를 확인한다.
      4. ISP 캐시를 확인한다. 만약 위 모든 단계에서 DNS 기록을 찾지 못한다면, 브라우저는 ISP에서 DNS 기록을 찾는다. ISP(Internet Service Provider)는 DNS 서버를 가지고 있는데, 해당 서버에서 DNS 기록 캐시를 검색할 수 있다.  
3. 만약 요청한 URL(maps.google.com)이 캐시에 없다면, ISP의 DNS 서버가 DNS 쿼리로 maps.google.com을 호스팅하는 서버의 IP 주소를 찾는다.
4. 브라우저가 해당 서버와 TCP 연결을 시작한다.
    - 브라우저가 올바른 IP 주소를 수신하면 IP 주소와 일치하는 서버와 연결해 정보를 전송한다.
    - 브라우저는 인터넷 프로토콜(IP, Internet Protocol)을 사용하여 이러한 연결을 구축한다.
    - 사용할 수 있는 여러 가지 인터넷 프로토콜이 있지만, 일반적으로 HTTP 요청에서는 TCP(Transmission Control Protocol)라는 전송 제어 프로토콜을 사용한다.
    - TCP 연결은 TCP/IP 3-way handshake라는 연결 과정을 통해 이뤄진다.
      1. 클라이언트는 인터넷을 통해 서버에 SYN 패킷을 보내 새 연결이 가능한지 여부를 묻는다.
      2. 서버에 새 연결을 수락할 수 있는 열린 포트가 있는 경우, SYN/ACK 패킷을 사용하여 SYN 패킷의 ACK(승인)으로 응답한다.
      3. 클라이언트는 서버로부터 SYN/ACK 패킷을 수신하고 ACK 패킷을 전송하여 승인한다.
5. 브라우저가 웹 서버에 HTTP 요청을 보낸다.
6. 서버가 요청을 처리하고 HTTP 응답(response)을 생성해 보낸다.
7. 브라우저가 HTML 콘텐츠를 렌더링해 보여준다. (HTML을 파싱해 DOM을 만들고, CSS를 파싱해 스타일을 계산한 뒤, 레이아웃과 페인팅을 거쳐 화면에 그린다. 이 과정에서 만나는 CSS·JS·이미지 등의 하위 자원은 추가 요청으로 다시 받아온다.)
- Ref.
[khy__.log](https://velog.io/@khy226/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%EC%97%90-url%EC%9D%84-%EC%9E%85%EB%A0%A5%ED%95%98%EB%A9%B4-%EC%96%B4%EB%96%A4%EC%9D%BC%EC%9D%B4-%EB%B2%8C%EC%96%B4%EC%A7%88%EA%B9%8C)
<br><br><br>



## HTTPS 통신
- HTTPS(HyperText Transfer Protocol Secure)란?
  - HTTP에 데이터 암호화를 위한 SSL/TLS 계층이 추가된 프로토콜이다.
  - 클라이언트와 서버 간 주고받는 데이터를 암호화하여 기밀성, 무결성, 인증을 보장한다.
- HTTPS 통신 과정 (TLS Handshake)
  1. 클라이언트가 서버에 접속하며 지원 가능한 암호화 방식(Cipher Suite) 목록과 함께 요청을 보낸다. (Client Hello)
  2. 서버는 사용할 암호화 방식을 선택하고, 자신의 공개키가 담긴 인증서(Certificate)를 클라이언트에게 전달한다. (Server Hello)
  3. 클라이언트는 인증서가 신뢰할 수 있는 CA(공인 인증기관)에 의해 서명되었는지 검증한다.
  4. 클라이언트는 이후 통신에서 사용할 대칭키(세션키)를 생성하고, 서버의 공개키로 암호화하여 전달한다.
  5. 서버는 자신의 개인키로 이를 복호화하여 대칭키를 얻는다.
  6. 이후 클라이언트와 서버는 공유된 대칭키를 이용하여 데이터를 암호화/복호화하며 통신한다.
- 위 4~5단계는 TLS 1.2까지의 RSA 키 전송(Key Transport) 방식이다.
  - 이 방식은 서버의 개인키가 유출되면 과거에 기록해둔 통신까지 모두 복호화될 수 있다는 약점이 있다(순방향 비밀성 부재).
  - 그래서 **TLS 1.3에서는 RSA 키 전송 방식이 제거**되고, 양측이 각자 임시 키를 교환해 같은 세션키를 "계산해내는" (EC)DHE 방식만 사용한다. 매 연결마다 임시 키를 쓰므로 서버 개인키가 유출되어도 과거 세션은 복호화되지 않는다(순방향 비밀성, Forward Secrecy).
  - 또한 TLS 1.3은 핸드셰이크 왕복을 줄여 연결 수립이 1-RTT(재접속 시 0-RTT)로 끝난다.
- 비대칭키(공개키/개인키)와 대칭키를 함께 사용하는 이유
  - 비대칭키 방식은 안전하지만 연산 비용이 커서 매 통신마다 사용하기에는 성능 저하가 크다.
  - 따라서 최초 키 교환(핸드셰이크) 시에만 비대칭키를 이용해 안전하게 대칭키를 주고받고, 이후 실제 데이터 통신은 상대적으로 빠른 대칭키 방식으로 암호화하는 하이브리드 방식을 사용한다.
- Ref.
[Computing](https://computing-jhson.tistory.com/117)
<br><br><br>



## Connection Timeout과 Read Timeout
- Connection Timeout
  - 클라이언트가 서버와 연결(TCP 3-Way Handshake)을 맺는 데 걸리는 최대 대기 시간을 의미한다.
  - 이 시간 내에 연결이 수립되지 않으면(서버가 다운되었거나, 네트워크 경로상의 지연, 방화벽 차단 등) 연결 실패로 간주하고 예외를 발생시킨다.
- Read Timeout
  - 연결이 수립된 이후, 요청을 보내고 서버로부터 응답(데이터)이 도착하기까지 기다리는 최대 시간을 의미한다.
  - 서버가 요청을 받긴 했지만 처리가 오래 걸리거나(DB 조회 지연, 외부 API 호출 지연 등) 응답을 아예 보내지 않는 경우에 이 타임아웃으로 감지한다.
  - ![image](https://github.com/user-attachments/assets/722e9278-ce6d-4de7-993a-766622ec49dc)
- 왜 두 타임아웃을 분리해서 설정하는가?
  - 연결 수립 실패(Connection Timeout)는 보통 서버가 완전히 다운되었거나 네트워크 자체에 문제가 있는 상황이라 비교적 빠르게 실패로 판단해도 되지만, 응답 대기(Read Timeout)는 서버가 정상 동작하며 처리 중인 경우도 있어 요청의 특성(단순 조회 vs 무거운 배치 연산)에 따라 허용 범위가 달라질 수 있다.
  - 둘을 분리하지 않고 하나의 타임아웃으로 묶으면, 연결 자체가 안 되는 상황과 서버가 느리게 응답하는 상황을 구분하지 못해 장애 원인 파악이 어려워진다.
- 적절한 타임아웃 값을 정하는 기준
  - 너무 길게 설정하면 장애(응답 없는 서버)가 발생했을 때 스레드/커넥션이 오래 점유된 채 대기하게 되어, 커넥션 풀이나 스레드 풀이 고갈되고 그 장애가 호출하는 쪽 서비스로까지 전파(Cascading Failure)될 위험이 커진다.
  - 너무 짧게 설정하면 정상적으로 처리 중인(단지 조금 느린) 요청까지 실패로 처리해버려, 불필요한 재시도나 사용자 경험 저하를 유발할 수 있다.
  - 실무에서는 호출 대상 API의 평균/p99 응답 시간을 측정해 그보다 여유 있는 값으로 설정하고, 호출의 중요도나 특성(결제처럼 중요한 호출 vs 단순 조회)에 따라 호출마다 다른 타임아웃을 적용하는 것이 일반적이다.
- 타임아웃과 재시도(Retry)의 관계
  - Read Timeout이 발생했다고 해서 서버가 요청을 처리하지 않았다고 확신할 수는 없다. 응답만 늦게 오거나 유실되었을 뿐, 서버는 이미 요청을 처리(예: 결제 승인)했을 수도 있기 때문이다. 분산 환경에서는 "요청이 전달되지 않은 것"과 "요청은 처리됐지만 응답만 돌아오지 않은 것"을 호출하는 쪽에서 구분할 방법이 없다.
  - 따라서 타임아웃 발생 시 무작정 재시도하면 중복 처리(이중 결제 등)로 이어질 수 있어, 재시도하는 요청은 멱등하게 설계하거나 Idempotency Key를 함께 사용하는 것이 안전하다.
  - 서킷 브레이커 패턴(특정 호출이 반복적으로 실패/타임아웃되면 이후 호출을 차단하는 패턴)과 함께 사용하면, 이미 불안정한 대상에게는 재시도 자체를 일정 시간 차단해 장애 전파를 막을 수 있다.
- Ref.
[Alden's Dev Log](https://alden-kang.tistory.com/20)
<br><br><br>



## 인증(Authentication)과 인가(Authorization)
- 인증(Authentication)
  - 인증은 사용자 또는 디바이스 등의 신원 정보를 확인하는 과정이다.
  - 특정 서비스에 회원 가입을 하고, 로그인하는 과정이 인증에 해당한다.
  - Ex) 어떤 A라는 건물에 출입증이 있어야만 들어갈 수 있는데 신원을 확인하여 출입증을 받는 과정을 뜻한다.
- 인가(Authorization)
  - 인가는 사용자 또는 디바이스 등이 어떤 리소스에 접근할 수 있는지, 어떤 동작을 수행할 수 있는지 등을 검증하는 것이다.
  - Ex) 출입증을 받았더라도 건물 내 모든 장소에 갈 수는 없을 것이다. 특정 장소에 접근할 수 있는 권한이 있는 출입증임을 확인하는 과정을 인가라고 한다.
- Ref.
[JaeHoney](https://ittrue.tistory.com/246),
[Gyunny](https://github.com/wjdrbs96/Today-I-Learn/blob/master/Interview/Network.md#%EC%9D%B8%EC%A6%9Dauthentication)
<br><br><br>



## Spring Security
- Spring Security란?
  - 스프링 기반 애플리케이션의 인증(Authentication)과 인가(Authorization)를 담당하는 보안 프레임워크이다.
  - 서블릿 필터(Servlet Filter) 체인을 기반으로 동작하며, DispatcherServlet에 요청이 도달하기 전(위 Filter vs Interceptor 항목에서 설명한 Filter 계층)에 보안 검증을 수행한다.
- 동작 구조
  - DelegatingFilterProxy
    - 서블릿 컨테이너의 필터 체인과 스프링 컨테이너를 연결해주는 필터로, 실제 보안 처리는 스프링 빈으로 등록된 필터에 위임한다.
  - FilterChainProxy
    - 다수의 보안 필터(SecurityFilterChain)를 순서대로 실행시키는 필터로, DelegatingFilterProxy가 위임하는 대상이다.
  - 주요 보안 필터
    - UsernamePasswordAuthenticationFilter(폼 로그인 인증 처리), BasicAuthenticationFilter(HTTP Basic 인증), ExceptionTranslationFilter(인증/인가 예외 처리) 등 다양한 필터가 순차적으로 요청을 처리한다.
  - SecurityContextHolder
    - 인증에 성공한 사용자 정보(Authentication 객체)를 담고 있는 보관소이다.
    - 기본적으로 ThreadLocal에 저장되기 때문에, 같은 스레드 내 어디서든 `SecurityContextHolder.getContext().getAuthentication()`으로 인증 정보를 조회할 수 있다.
- 주요 구성 요소
  - AuthenticationManager
    - 실제 인증(로그인) 처리를 담당하는 인터페이스로, 내부적으로 여러 AuthenticationProvider에게 인증을 위임한다.
  - UserDetailsService
    - 사용자 정보(아이디, 비밀번호, 권한 등)를 조회해오는 인터페이스로, 개발자가 직접 구현하여 DB 등에서 사용자 정보를 가져오도록 커스터마이징한다.
  - PasswordEncoder
    - 비밀번호를 암호화하고 검증하기 위한 인터페이스이다. (Ex. BCryptPasswordEncoder)
- 폼 로그인 인증 흐름 (요청 하나가 거치는 순서)
  - 1. 로그인 요청이 `UsernamePasswordAuthenticationFilter`에 도달하면, 아이디/비밀번호를 꺼내 아직 인증되지 않은 `Authentication` 객체(`UsernamePasswordAuthenticationToken`)를 만든다.
  - 2. 이 객체를 `AuthenticationManager`에게 넘긴다. 기본 구현체인 `ProviderManager`는 등록된 여러 `AuthenticationProvider` 중 해당 인증 방식을 처리할 수 있는 것을 찾아 위임한다.
  - 3. `AuthenticationProvider`(폼 로그인의 경우 `DaoAuthenticationProvider`)는 `UserDetailsService`로 사용자 정보를 조회하고, `PasswordEncoder.matches()`로 비밀번호를 검증한다.
  - 4. 검증에 성공하면 권한 정보가 채워진 인증된 `Authentication` 객체를 반환하고, 필터가 이를 `SecurityContextHolder`에 저장한다.
  - 5. 이후 같은 사용자의 요청은 저장된 인증 정보를 꺼내 쓰며, 인가 단계에서 권한을 확인해 접근을 허용하거나 거부한다. 거부되면 `ExceptionTranslationFilter`가 401/403 응답이나 로그인 페이지 리다이렉트로 변환한다.
- 설정 방식의 변화 (버전별 주의)
  - Spring Security 5.7부터 `WebSecurityConfigurerAdapter`를 상속해 `configure()`를 오버라이드하는 방식이 deprecated되었고, **Spring Security 6에서 완전히 제거**되었다.
  - 현재는 `SecurityFilterChain`을 빈으로 등록하는 람다 기반 설정을 사용한다. 오래된 예제를 그대로 따라 쓰면 컴파일되지 않으므로 버전 확인이 필요하다.
  - ``` java
    @Configuration
    @EnableWebSecurity
    public class SecurityConfig {

        @Bean
        public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
            http
                .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/login", "/signup").permitAll()
                    .requestMatchers("/admin/**").hasRole("ADMIN")
                    .anyRequest().authenticated()
                )
                .formLogin(form -> form.loginPage("/login"))
                .csrf(csrf -> csrf.disable()); // REST API처럼 세션을 쓰지 않는 경우에만
            return http.build();
        }

        @Bean
        public PasswordEncoder passwordEncoder() {
            return new BCryptPasswordEncoder();
        }
    }
    ```
<br><br><br>



## JWT(JSON Web Token)
- JWT란?
  - 당사자 간에 정보를 JSON 형태로 안전하게 주고받기 위한 토큰 기반의 인증 방식이다.
  - `Header.Payload.Signature` 형태의 문자열로 구성되며, 각 부분은 Base64Url로 인코딩된다.
    - Header : 토큰의 타입(JWT)과 서명에 사용된 알고리즘 정보를 담는다.
    - Payload : 사용자 정보나 토큰의 클레임(claim, 예를 들어 만료 시간)을 담는다.
    - Signature : Header와 Payload를 Secret Key로 서명한 값으로, 토큰이 변조되지 않았음을 검증하는 데 사용된다.
- 세션 기반 인증과의 차이
  - 세션 방식은 서버가 사용자의 로그인 상태(세션 정보)를 메모리나 DB에 직접 저장하는 Stateful 방식이다.
  - JWT 방식은 사용자 정보 자체를 토큰 안에 담아 클라이언트에게 발급하고, 서버는 별도로 상태를 저장하지 않는 Stateless 방식이다.
  - Stateless 특성 덕분에 여러 서버로 트래픽을 분산하는 환경(Scale-out)에서 세션 클러스터링이나 세션 스토리지 없이도 인증 상태를 유지할 수 있다.
- 장점
  - 서버가 상태를 저장하지 않아도 되므로 서버를 수평 확장하기 용이하다.
  - 토큰 자체에 필요한 정보가 담겨 있어, 매번 DB를 조회하지 않고도 사용자 정보를 확인할 수 있다.
- 단점
  - Payload는 암호화가 아닌 인코딩(Base64Url)된 것이라 디코딩하면 내용을 그대로 볼 수 있으므로, 민감한 정보를 담으면 안 된다.
  - 한 번 발급된 토큰은 만료 시간이 되기 전까지 서버에서 강제로 무효화(로그아웃 등)하기 어렵다. (블랙리스트 관리 등의 추가적인 구현이 필요하다.)
  - 토큰 자체의 크기가 세션 ID보다 커서, 매 요청마다 전송되는 데이터량이 늘어난다.
- Access Token과 Refresh Token
  - Access Token : 실제 리소스에 접근할 때 사용하는 토큰으로, 탈취 위험을 줄이기 위해 만료 시간을 짧게 설정한다.
  - Refresh Token : Access Token이 만료되었을 때 재발급을 요청하기 위한 토큰으로, 상대적으로 만료 시간을 길게 설정하고 안전한 저장소에 보관한다.
<br><br><br>



## OAuth2
- OAuth2란?
  - 제3자 애플리케이션(Client)이 사용자(Resource Owner)를 대신하여, 사용자의 비밀번호를 직접 알지 못한 채로 다른 서비스(Resource Server)의 리소스에 접근할 수 있도록 권한을 위임하는 개방형 인가(Authorization) 표준 프로토콜이다.
  - OAuth2는 인증(Authentication)이 아닌 인가(Authorization)를 위한 프로토콜이라는 점에 주의해야 한다. ("A라는 사용자다"를 증명하는 것이 아니라, "이 애플리케이션이 A 사용자의 리소스에 접근해도 된다"를 증명한다.)
- 주요 참여자(Role)
  - Resource Owner : 리소스의 소유자, 즉 사용자.
  - Client : 사용자의 리소스에 접근하려는 제3자 애플리케이션.
  - Authorization Server : 사용자의 동의를 받아 Client에게 Access Token을 발급하는 서버.
  - Resource Server : 실제 사용자의 리소스를 보관하고 있으며, Access Token을 검증하여 리소스를 제공하는 서버.
- Authorization Code Grant 흐름 (가장 널리 사용되는 방식)
  1. Client가 사용자를 Authorization Server의 로그인/동의 화면으로 리다이렉트시킨다.
  2. 사용자가 로그인하고 권한 위임에 동의하면, Authorization Server는 Client에게 Authorization Code를 발급한다.
  3. Client는 전달받은 Authorization Code와 자신의 Client Secret을 이용해 Authorization Server에 Access Token을 요청한다.
  4. Authorization Server는 검증 후 Access Token(및 Refresh Token)을 발급한다.
  5. Client는 발급받은 Access Token을 이용해 Resource Server에 사용자의 리소스를 요청한다.
- OAuth2와 OpenID Connect(OIDC)의 관계
  - OAuth2 자체는 인가만을 위한 프로토콜이기 때문에, 로그인(인증) 용도로 사용하려면 별도의 표준이 필요하다.
  - OpenID Connect(OIDC)는 OAuth2 위에 인증 계층을 추가한 프로토콜로, ID Token(사용자 신원 정보가 담긴 JWT)을 함께 발급하여 "누가 로그인했는지"까지 표준화된 방식으로 확인할 수 있게 해준다.
  - 흔히 사용하는 '구글/카카오 소셜 로그인'은 OAuth2 기반 인가 절차 위에 OIDC를 결합하여 인증까지 처리하는 방식이다.
<br><br><br>



## MSA 환경에서의 분산 트랜잭션 관리
- 배경
  - MSA 환경에서는 서비스(도메인)마다 데이터베이스가 분리되어 있기 때문에, 하나의 비즈니스 트랜잭션이 여러 서비스에 걸쳐 처리되는 경우 단일 DB 트랜잭션(ACID)만으로는 데이터 정합성을 보장할 수 없다.
- 2PC (Two-Phase Commit)
  - 여러 서비스(리소스)에 걸친 트랜잭션을 하나의 코디네이터(Coordinator)가 조율하여 원자적으로 커밋 또는 롤백시키는 방식이다.
    1. Prepare(준비) 단계 : 코디네이터가 모든 참여자에게 커밋 가능 여부를 묻고, 각 참여자는 준비를 마친 후 응답한다.
    2. Commit(커밋) 단계 : 모든 참여자가 준비 완료를 응답하면 코디네이터가 전체 커밋을 지시하고, 하나라도 실패하면 전체 롤백을 지시한다.
  - 강한 일관성을 보장할 수 있지만, 모든 참여자가 응답할 때까지 리소스를 잠근 채 대기해야 하므로 처리량이 낮고, 코디네이터 장애 시 전체 시스템이 블로킹될 수 있어 MSA 환경에서는 잘 사용되지 않는다.
- SAGA 패턴
  - 하나의 큰 트랜잭션을 여러 개의 로컬 트랜잭션으로 나누고, 각 로컬 트랜잭션이 성공할 때마다 다음 로컬 트랜잭션을 순차적으로 실행하는 방식이다.
  - 중간에 실패가 발생하면, 이전에 성공한 로컬 트랜잭션들을 취소하는 보상 트랜잭션(Compensating Transaction)을 실행하여 데이터 정합성을 맞춘다.
  - 구현 방식
    - Choreography(코레오그래피) : 중앙 조정자 없이 각 서비스가 이벤트를 발행/구독하며 자율적으로 다음 단계를 진행하는 방식. 서비스 간 결합도는 낮지만, 전체 흐름 파악이 어렵다.
    - Orchestration(오케스트레이션) : 중앙의 오케스트레이터가 각 서비스의 로컬 트랜잭션 실행 순서를 지시하고 관리하는 방식. 흐름 파악은 쉽지만, 오케스트레이터에 대한 의존도가 높아진다.
  - 2PC와 달리 리소스를 장시간 잠그지 않으므로 처리량이 높지만, 즉시적인 일관성(Strong Consistency)이 아닌 최종적 일관성(Eventual Consistency)만 보장한다.
- Outbox 패턴
  - 로컬 DB 트랜잭션(비즈니스 데이터 변경)과 메시지 발행(이벤트 Publish)을 하나의 원자적 작업으로 묶기 위한 패턴이다.
  - 비즈니스 데이터를 변경하는 트랜잭션 내에서, 발행할 이벤트를 별도의 Outbox 테이블에 함께 저장(같은 로컬 트랜잭션으로 커밋)한다.
  - 이후 별도의 프로세스(예: 폴링, CDC(Change Data Capture))가 Outbox 테이블을 읽어 메시지 브로커로 이벤트를 발행한다.
  - 비즈니스 로직 처리와 이벤트 발행이 하나의 로컬 트랜잭션으로 묶이기 때문에, DB 반영은 성공했는데 이벤트 발행에는 실패하는 등의 데이터 불일치 문제를 방지할 수 있다.
- Ref.
[dev_hwan.log](https://velog.io/@ch200203/MSA-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C%EC%9D%98-%EB%B6%84%EC%82%B0-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B4%80%EB%A6%AC2PC-SAGA-%ED%8C%A8%ED%84%B4),
[RIDI](https://ridicorp.com/story/transactional-outbox-pattern-ridi/)
<br><br><br>



## API Gateway
- API Gateway란?
  - MSA 환경에서 클라이언트의 모든 요청을 가장 먼저 받아, 적절한 내부 서비스로 라우팅해주는 단일 진입점(Single Entry Point)이다.
  - 클라이언트는 내부에 서비스가 몇 개이고 어떻게 나뉘어 있는지 알 필요 없이 API Gateway 하나의 주소만 알면 되므로, 서비스 구조가 바뀌어도 클라이언트에 영향을 주지 않는다.
- API Gateway가 해결하는 문제
  - 라우팅 : 요청 경로(URL)를 분석해 어떤 서비스로 전달할지 결정한다.
  - 횡단 관심사(Cross-Cutting Concern)의 중앙 처리 : 인증/인가, 로깅, 요청 제한(Rate Limiting), 응답 캐싱처럼 거의 모든 서비스에서 공통으로 필요한 기능을 Gateway 한곳에서 처리해, 각 서비스는 비즈니스 로직에만 집중할 수 있게 한다.
  - API 조합(Composition) : 클라이언트의 한 번의 요청에 대해 여러 서비스의 응답을 모아서 하나의 응답으로 합쳐주는 BFF(Backend For Frontend)의 역할을 겸하기도 한다.
- 장단점
  - 장점 : 클라이언트와 내부 서비스 구조 사이의 결합도를 낮추고, 인증/로깅 등 공통 기능을 중복 구현하지 않아도 된다.
  - 단점 : API Gateway 자체가 모든 요청이 거쳐가는 단일 장애점(SPOF)이자 병목 지점이 될 수 있어, Gateway 자체를 이중화하고 수평 확장 가능하게 구성해야 한다.
- 대표적인 구현체
  - Spring Cloud Gateway, Netflix Zuul, Kong, AWS API Gateway 등이 있다.
<br><br><br>



## 스프링과 스프링 부트의 차이
- 스프링 프레임워크(Spring Framework)란?
  - DI(의존성 주입)와 AOP를 핵심으로 하는 자바 엔터프라이즈 애플리케이션 개발 프레임워크이다.
  - 다양한 모듈(Spring MVC, Spring Data, Spring Security 등)을 조합해 애플리케이션을 구성할 수 있지만, 각 모듈의 버전 호환성을 직접 관리하고 XML/자바 설정을 수작업으로 작성해야 하는 번거로움이 있다.
- 스프링 부트(Spring Boot)란?
  - 스프링 기반 애플리케이션을 빠르고 쉽게 설정할 수 있도록 도와주는 도구로, 스프링 프레임워크 위에서 동작한다.
  - 자동 설정(Auto Configuration)을 통해 반복적인 설정 코드를 줄여주고, 내장 WAS(Tomcat 등)를 포함하고 있어 별도의 서버 설치 없이 바로 애플리케이션을 실행할 수 있다.
  - 스타터(Starter) 의존성을 통해 함께 사용되는 라이브러리들의 버전을 한 번에 관리해주어, 버전 호환성 문제를 줄여준다.
- 핵심 차이
  - 스프링은 프레임워크 자체이고, 스프링 부트는 그 프레임워크를 "더 쉽고 빠르게" 사용할 수 있도록 도와주는 도구라는 관계이다.
  - 스프링만 사용할 경우 개발자가 직접 WAS를 설치하고 각종 설정(DispatcherServlet 등록, 의존성 버전 관리 등)을 해야 하지만, 스프링 부트는 이러한 설정 대부분을 관례(Convention over Configuration)에 따라 자동으로 처리해준다.
<br><br><br>



## 스프링 부트의 자동 설정(Auto Configuration)
- 자동 설정이란?
  - 클래스패스에 존재하는 라이브러리와 등록된 빈(Bean)의 상태를 분석하여, 개발자가 별도로 설정하지 않아도 필요한 빈들을 스프링 부트가 자동으로 등록해주는 기능이다.
  - 예를 들어 `spring-boot-starter-web`이 클래스패스에 있으면 내장 톰캣, DispatcherServlet, Jackson 등의 빈을 자동으로 구성해준다.
- 동작 원리
  - `@SpringBootApplication` 안에 포함된 `@EnableAutoConfiguration`이 자동 설정의 시작점이다.
  - 스프링 부트는 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`(Spring Boot 2.7 이전에는 `spring.factories`)에 등록된 수많은 `XxxAutoConfiguration` 클래스들을 후보로 로딩한다.
  - 각 `AutoConfiguration` 클래스는 `@Conditional` 계열 어노테이션(`@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty` 등)을 통해 "특정 클래스가 클래스패스에 있을 때", "해당 타입의 빈이 아직 등록되지 않았을 때" 등의 조건을 만족하는 경우에만 빈을 등록한다.
- 자동 설정 커스터마이징
  - 개발자가 동일한 타입의 빈을 직접 정의하면, `@ConditionalOnMissingBean` 조건에 의해 자동 설정이 양보하고 개발자가 정의한 빈이 우선 사용된다.
  - `application.yml`/`application.properties`의 설정값을 통해 자동 설정의 세부 동작(포트 번호, 커넥션 풀 크기 등)을 조정할 수 있다.
  - 특정 자동 설정을 완전히 비활성화하려면 `@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)`처럼 명시적으로 제외할 수 있다.
- 디버깅 방법
  - 애플리케이션 실행 시 `--debug` 옵션을 주면, 어떤 자동 설정이 적용되었고(Positive matches) 어떤 조건에 의해 제외되었는지(Negative matches) 확인할 수 있는 리포트를 출력해준다.
<br><br><br>



## 컴포넌트 스캔과 @Component, @Bean
- 컴포넌트 스캔(Component Scan)이란?
  - 특정 패키지 이하에서 스프링이 관리할 빈 후보가 되는 클래스를 자동으로 탐색하여 빈으로 등록해주는 기능이다.
  - `@ComponentScan`으로 탐색 범위를 지정하며, `@SpringBootApplication`에는 기본적으로 `@ComponentScan`이 포함되어 있어 메인 클래스가 위치한 패키지와 그 하위 패키지를 스캔 대상으로 삼는다.
- @Component와 그 특수화 어노테이션
  - `@Component`가 붙은 클래스는 컴포넌트 스캔의 대상이 되어 스프링 컨테이너에 빈으로 등록된다.
  - `@Controller`, `@Service`, `@Repository`는 모두 내부적으로 `@Component`를 포함하고 있는 특수화된 어노테이션으로, 각 계층의 역할을 명확히 드러내기 위한 목적도 가진다.
  - 특히 `@Repository`는 예외 변환(Exception Translation) AOP가 함께 적용되어, 각 데이터 접근 기술에서 발생하는 예외를 스프링의 공통 `DataAccessException`으로 변환해준다.
- @Bean이란?
  - 개발자가 직접 제어할 수 없는 외부 라이브러리 클래스처럼 클래스 코드에 `@Component`를 붙일 수 없는 경우, `@Configuration` 클래스 내부의 메서드에 `@Bean`을 붙여 해당 메서드의 반환 객체를 빈으로 등록하는 방식이다.
  - ``` java
    @Configuration
    public class AppConfig {
        @Bean
        public RestTemplate restTemplate() {
            return new RestTemplate();
        }
    }
    ```
- @Component vs @Bean
  - `@Component`는 클래스 레벨에 붙여 컴포넌트 스캔을 통해 자동으로 빈을 등록하는 방식이고, `@Bean`은 메서드 레벨에서 개발자가 수동으로 빈 생성 로직을 제어하는 방식이다.
  - 외부 라이브러리 클래스를 빈으로 등록하거나, 생성 과정에서 추가적인 설정/조건 분기가 필요한 경우에는 `@Bean`을, 개발자가 직접 작성한 클래스를 기본적인 방식으로 등록할 때는 `@Component`를 사용하는 것이 일반적이다.
<br><br><br>



## 빈 생명주기(Bean Lifecycle)와 콜백
- 빈 생명주기란?
  - 스프링 컨테이너가 빈을 생성하고, 의존성을 주입하고, 초기화하며, 사용하다가 소멸시키는 일련의 과정을 의미한다.
- 빈 생명주기 단계
  - 1. 스프링 컨테이너 생성
  - 2. 빈 생성 (생성자 호출)
  - 3. 의존관계 주입 (필드/수정자/생성자 주입)
  - 4. 초기화 콜백 호출
  - 5. 빈 사용
  - 6. 소멸 전 콜백 호출
  - 7. 스프링 컨테이너 종료
  - 생성자 주입은 객체 생성과 동시에 의존관계 주입이 이루어지지만, 수정자/필드 주입은 빈이 먼저 생성된 후 별도의 과정으로 의존관계가 주입된다는 차이가 있다.
- 초기화/소멸 콜백을 등록하는 방법
  - `InitializingBean`, `DisposableBean` 인터페이스 구현 : 스프링 전용 인터페이스에 의존하게 되어 권장되지 않는다.
  - `@Bean(initMethod = "init", destroyMethod = "close")` : 설정 정보에 초기화/소멸 메서드를 직접 지정한다. 외부 라이브러리에도 적용할 수 있다는 장점이 있다.
  - `@PostConstruct`, `@PreDestroy` : 자바 표준 어노테이션으로, 특정 스프링 인터페이스에 의존하지 않으면서도 간편하게 사용할 수 있어 가장 널리 권장되는 방식이다.
- @PostConstruct가 필요한 이유
  - 생성자는 필드 값을 채우기 위한 단계이고, 의존관계 주입(특히 수정자/필드 주입)은 생성자 호출 이후에 이루어지는 경우가 있어, 생성자 시점에는 아직 의존관계 주입이 완료되지 않았을 수 있다.
  - `@PostConstruct`는 의존관계 주입이 모두 완료된 이후에 호출되는 것이 보장되므로, 주입된 빈을 활용한 초기화 로직은 이 콜백에서 수행하는 것이 안전하다.
<br><br><br>



## 전역 예외 처리 (@ControllerAdvice와 @ExceptionHandler)
- 전역 예외 처리가 필요한 이유
  - 각 컨트롤러마다 try-catch로 예외를 처리하면, 동일한 예외 응답 로직이 여러 곳에 중복되어 유지보수가 어려워진다.
  - 예외 처리 로직을 한 곳에 모아 일관된 형식(에러 코드, 메시지 등)의 응답을 반환하도록 관리할 수 있다.
- @ExceptionHandler란?
  - 특정 컨트롤러(또는 전역)에서 발생한 예외를 처리하는 메서드를 지정하는 어노테이션으로, 처리하고자 하는 예외 타입을 지정한다.
  - 하나의 컨트롤러 안에서만 적용하고 싶다면 컨트롤러 내부 메서드에 직접 선언하면 된다.
- @ControllerAdvice / @RestControllerAdvice란?
  - 여러 컨트롤러에 공통으로 적용될 `@ExceptionHandler`, `@InitBinder` 등을 모아놓은 클래스에 붙이는 어노테이션으로, AOP 방식으로 모든(또는 지정한 패키지의) 컨트롤러에 전역으로 적용된다.
  - `@RestControllerAdvice`는 `@ControllerAdvice`에 `@ResponseBody`가 결합된 형태로, 응답을 JSON 등의 형태로 바로 직렬화해서 반환한다.
- 예제코드
  ``` java
  @RestControllerAdvice
  public class GlobalExceptionHandler {

      @ExceptionHandler(IllegalArgumentException.class)
      public ResponseEntity<ErrorResponse> handleIllegalArgument(IllegalArgumentException e) {
          return ResponseEntity.badRequest().body(new ErrorResponse(e.getMessage()));
      }

      @ExceptionHandler(Exception.class)
      public ResponseEntity<ErrorResponse> handleException(Exception e) {
          return ResponseEntity.internalServerError().body(new ErrorResponse("서버 내부 오류"));
      }
  }
  ```
- 예외 처리 우선순위
  - 발생한 예외 타입과 가장 가깝게(구체적으로) 일치하는 `@ExceptionHandler`가 우선적으로 선택된다.
  - 같은 컨트롤러 내부에 선언된 `@ExceptionHandler`가 `@ControllerAdvice`에 선언된 것보다 우선 적용된다.
<br><br><br>



## 요청 값 검증 (Bean Validation, @Valid와 @Validated)
- Bean Validation이란?
  - 객체의 필드에 제약 조건을 어노테이션으로 선언하고, 이를 검증하는 표준 스펙(JSR 380)이다. 스프링 부트에서는 `spring-boot-starter-validation` 의존성을 추가하면 Hibernate Validator 구현체를 사용할 수 있다.
- 주요 검증 어노테이션
  - `@NotNull` : null을 허용하지 않는다.
  - `@NotBlank` : 문자열이 null이 아니고, 공백이 아닌 문자를 최소 1개 포함해야 한다.
  - `@NotEmpty` : null이 아니고 크기가 0보다 커야 한다. (문자열, 컬렉션 등에 사용)
  - `@Size(min, max)` : 문자열/컬렉션의 크기 범위를 제한한다.
  - `@Min`, `@Max` : 숫자의 최소/최댓값을 제한한다.
  - `@Email`, `@Pattern(regexp)` : 이메일 형식, 정규식 패턴을 검증한다.
- @Valid와 @Validated
  - `@Valid`는 자바 표준(JSR 303/380) 어노테이션으로, 컨트롤러의 파라미터에 붙이면 해당 객체에 선언된 제약 조건을 검증한다.
  - `@Validated`는 스프링이 제공하는 어노테이션으로, `@Valid`의 기능에 더해 그룹별 검증(Validation Group)을 지원하고, 클래스 레벨에 붙여 메서드 파라미터 검증(예: `@RequestParam`에 대한 검증)을 활성화하는 데에도 사용된다.
- 예제코드
  ``` java
  public record SignupRequest(
      @NotBlank String name,
      @Email String email,
      @Min(14) int age
  ) {}

  @PostMapping("/signup")
  public ResponseEntity<Void> signup(@Valid @RequestBody SignupRequest request) {
      return ResponseEntity.ok().build();
  }
  ```
- 검증 실패 시 처리
  - 검증에 실패하면 `MethodArgumentNotValidException`이 발생하며, `@ExceptionHandler`를 통해 전역적으로 처리해 일관된 형식의 에러 응답을 반환하는 것이 일반적이다.
  - 파라미터에 `BindingResult`를 함께 선언하면, 예외를 던지는 대신 검증 결과를 직접 받아 세밀하게 처리할 수도 있다.
<br><br><br>



## DTO, VO, Entity의 차이
- DTO(Data Transfer Object)란?
  - 계층 간(주로 클라이언트와 서버 간) 데이터를 전달하기 위한 목적으로 사용되는 객체이다.
  - 비즈니스 로직 없이 단순히 데이터를 담아 전달하는 역할만 수행하며, 요청/응답 형태에 따라 유연하게 필드를 구성한다.
- VO(Value Object)란?
  - 값 자체를 표현하는 객체로, 불변(Immutable)으로 설계하며 값이 같으면 동일한 객체로 취급하도록 `equals()`/`hashCode()`를 재정의하는 것이 일반적이다. (예: 좌표를 표현하는 Point, 금액을 표현하는 Money)
  - DTO가 "데이터 전달"이라는 역할에 초점을 맞춘 개념이라면, VO는 "값 자체의 동등성"에 초점을 맞춘 개념이라는 차이가 있다. (다만 실무에서는 두 용어가 혼용되는 경우도 많다.)
- Entity란?
  - 데이터베이스 테이블과 매핑되는 객체로, 식별자(ID)를 가지며 식별자가 같으면 필드 값이 달라도 같은 객체로 취급한다(동일성 기반).
  - 도메인의 핵심 비즈니스 로직과 상태를 가지는 경우가 많아, JPA의 영속성 컨텍스트에 의해 생명주기가 관리된다.
- 왜 Entity를 DTO로 변환해서 사용하는가?
  - Entity를 API 응답에 그대로 노출하면, 엔티티의 필드가 변경될 때마다 API 스펙이 함께 바뀌어 클라이언트에 영향을 줄 수 있어 변경에 취약하다.
  - 연관관계가 지연 로딩으로 설정된 필드를 그대로 직렬화하면 LazyInitializationException이 발생하거나, 의도치 않은 N+1 쿼리/순환 참조가 발생할 수 있다.
  - DTO를 매개로 사용하면 API에 꼭 필요한 데이터만 선택적으로 노출할 수 있고, 엔티티의 내부 구조 변경이 API 스펙에 직접 영향을 주지 않도록 분리할 수 있다.
<br><br><br>



## 계층형 아키텍처와 헥사고날 아키텍처
- 계층형 아키텍처(Layered Architecture)란?
  - Presentation(Controller) - Business(Service) - Persistence(Repository) - Database 순으로 계층을 나누고, 상위 계층이 바로 아래 계층에만 의존하도록 구성하는 전통적인 아키텍처이다.
  - 구조가 단순하고 익숙해서 많은 스프링 애플리케이션이 이 방식을 따르지만, 비즈니스 로직(Service)이 특정 구현 기술(JPA, 특정 프레임워크 등)에 직접 의존하기 쉬워 기술 교체나 테스트가 어려워질 수 있다는 한계가 있다.
- 헥사고날 아키텍처(Hexagonal Architecture, Ports & Adapters)란?
  - 핵심 비즈니스 로직(도메인)을 중심에 두고, 외부 세계(DB, 웹, 메시지 큐 등)와의 상호작용을 포트(Port, 인터페이스)와 어댑터(Adapter, 구현체)로 분리하는 아키텍처이다.
  - 도메인 계층은 포트(인터페이스)에만 의존하고, 실제 구현 기술(JPA Repository, REST Client 등)은 어댑터로 분리되어 도메인 바깥쪽에 위치한다.
  - 이를 통해 도메인 로직이 특정 프레임워크나 데이터베이스 기술에 종속되지 않고, 어댑터만 교체하면 기술 스택을 자유롭게 변경할 수 있다.
- 계층형 아키텍처와의 차이
  - 계층형 아키텍처는 "위에서 아래로" 흐르는 단방향 의존 구조인 반면, 헥사고날 아키텍처는 모든 외부 의존성(웹, DB 등)이 도메인을 향해 안쪽으로 의존하는 구조(의존성 역전)를 가진다.
  - 도메인 로직을 외부 기술로부터 완전히 격리시키기 때문에, DB나 외부 API 없이도 도메인 로직에 대한 단위 테스트를 작성하기 쉬워진다.
<br><br><br>



## [JPA] 연관관계 매핑과 연관관계의 주인
- 연관관계 매핑의 종류
  - `@ManyToOne` : 다대일 관계로, 외래 키(FK)를 가지는 쪽(일반적으로 N 쪽)에 설정한다. (예: 여러 Member가 하나의 Team에 속함)
  - `@OneToMany` : 일대다 관계로, FK가 없는 쪽(1 쪽)에 설정한다.
  - `@OneToOne` : 일대일 관계이다.
  - `@ManyToMany` : 다대다 관계로, 실무에서는 중간 테이블에 추가 데이터를 담기 어렵다는 한계 때문에 거의 사용하지 않고, 중간 엔티티를 두어 두 개의 `@ManyToOne`으로 풀어서 사용하는 것이 권장된다.
- 연관관계의 주인(Owner)이란?
  - 테이블의 외래 키(FK)는 하나인데, 객체는 양방향 참조가 가능하기 때문에 두 엔티티 중 어느 쪽이 FK를 관리(값 등록/수정)할지 정해야 한다. 이때 FK를 관리하는 쪽을 연관관계의 주인이라고 한다.
  - 연관관계의 주인은 실제로 FK가 존재하는 테이블과 매핑된 엔티티로 정하는 것이 일반적이다. 일반적으로 `@ManyToOne` 쪽(N 쪽)이 주인이 된다.
  - 주인이 아닌 쪽은 `mappedBy` 속성으로 주인 필드의 이름을 지정하며, 조회만 가능하고 값을 등록/수정할 수 없다(읽기 전용).
- 예제코드
  ``` java
  @Entity
  public class Member {
      @ManyToOne
      @JoinColumn(name = "team_id") // 연관관계의 주인 (FK를 가짐)
      private Team team;
  }

  @Entity
  public class Team {
      @OneToMany(mappedBy = "team") // 주인이 아님 (읽기 전용)
      private List<Member> members = new ArrayList<>();
  }
  ```
- 양방향 연관관계 주의사항
  - 양쪽 객체 모두에 값을 설정해주는 연관관계 편의 메서드를 작성해, 객체 그래프의 상태가 항상 일관되게 유지되도록 하는 것이 권장된다. (예: `member.setTeam(team)` 호출 시 `team.getMembers().add(member)`도 함께 수행)
  - 연관관계의 주인에만 값을 설정하면 DB에는 반영되지만, 메모리상의 반대편 객체 그래프에는 반영되지 않아 1차 캐시(영속성 컨텍스트) 내에서 조회 결과가 다르게 보일 수 있다.
<br><br><br>



## [JPA] 기본키 생성 전략 (IDENTITY, SEQUENCE, TABLE)
- @GeneratedValue와 기본키 생성 전략
  - JPA는 `@GeneratedValue(strategy = ...)`를 통해 기본키를 자동으로 생성하는 다양한 전략을 제공한다.
- IDENTITY 전략
  - 기본키 생성을 데이터베이스에 위임하는 방식으로, MySQL의 AUTO_INCREMENT가 대표적이다.
  - 데이터베이스에 INSERT 쿼리를 실행해야만 실제로 생성된 ID 값을 알 수 있기 때문에, JPA의 쓰기 지연(Transactional Write-Behind) 최적화를 포기하고 `em.persist()` 호출 시점에 즉시 INSERT 쿼리가 실행된다.
- SEQUENCE 전략
  - 데이터베이스의 시퀀스 오브젝트를 사용해 기본키를 생성하는 방식으로, Oracle, PostgreSQL 등에서 지원한다.
  - 시퀀스에서 값을 미리 할당받아 엔티티에 세팅할 수 있기 때문에, IDENTITY와 달리 쓰기 지연이 가능하다. `allocationSize`를 설정하면 시퀀스 값을 한 번에 여러 개 할당받아(메모리에 캐싱) DB 접근 횟수를 줄일 수 있다.
- TABLE 전략
  - 키 생성 전용 테이블을 별도로 만들어, 시퀀스처럼 사용하는 방식이다. 모든 데이터베이스에 적용할 수 있다는 장점이 있지만, 값을 조회하는 과정에서 추가적인 테이블 락이 발생할 수 있어 성능상 불리하다.
- 전략 선택 기준
  - 실무에서는 데이터베이스가 시퀀스를 지원한다면 SEQUENCE 전략을, MySQL처럼 시퀀스를 지원하지 않는 경우에는 IDENTITY 전략을 주로 사용한다.
<br><br><br>



## [JPA] 영속성 전이(Cascade)와 고아 객체(orphanRemoval)
- 영속성 전이(Cascade)란?
  - 특정 엔티티의 영속성 상태 변화(영속화, 삭제 등)를 연관된 엔티티에게도 함께 전이시키는 기능이다.
  - 연관관계 매핑과는 별개의 기능으로, 단순히 특정 엔티티를 저장/삭제할 때 연관된 엔티티도 함께 저장/삭제되도록 편의를 제공하는 옵션이다.
- 주요 CascadeType
  - `PERSIST` : 부모 엔티티를 영속화(저장)할 때 자식 엔티티도 함께 영속화한다.
  - `REMOVE` : 부모 엔티티를 삭제할 때 자식 엔티티도 함께 삭제한다.
  - `ALL` : 모든 전이 타입을 적용한다.
- 사용 예시
  - ``` java
    @OneToMany(mappedBy = "parent", cascade = CascadeType.ALL)
    private List<Child> children = new ArrayList<>();
    ```
  - 주로 부모 엔티티가 자식 엔티티의 생명주기를 온전히 소유하고 관리하는, 단일 소유자 관계(예: 게시글-댓글, 주문-주문상품)에서 사용하는 것이 권장된다. 여러 상위 엔티티가 같은 자식 엔티티를 공유하는 경우에는 Cascade를 사용하면 의도치 않게 다른 부모의 자식까지 영향을 받을 수 있어 주의해야 한다.
- 고아 객체(orphanRemoval)란?
  - 부모 엔티티와의 연관관계가 끊어진(컬렉션에서 제거되거나 참조가 null로 변경된) 자식 엔티티를 고아 객체로 간주하여, 자동으로 삭제해주는 옵션이다.
  - `@OneToMany(mappedBy = "parent", orphanRemoval = true)`로 설정하면, `parent.getChildren().remove(child)`처럼 컬렉션에서만 제거해도 DB에서 해당 자식 엔티티가 자동으로 DELETE된다.
  - `CascadeType.ALL`과 `orphanRemoval = true`를 함께 사용하면, 부모 엔티티를 통해서만 자식 엔티티의 생명주기를 완전히 관리하는 것이 가능해진다. (DDD의 Aggregate 개념과 유사)
<br><br><br>



## 커넥션 풀(Connection Pool)과 HikariCP
- 커넥션 풀(Connection Pool)이 필요한 이유
  - 데이터베이스와 커넥션을 맺는 과정은 TCP 연결 수립, 인증 등 비용이 큰 작업이기 때문에, 매 요청마다 새로 커넥션을 생성하고 종료하면 성능 저하가 발생한다.
  - 커넥션 풀은 미리 일정 개수의 커넥션을 생성해두고 재사용함으로써, 커넥션 생성/종료 비용을 줄이고 동시에 사용 가능한 커넥션 수를 제한해 데이터베이스 자원을 보호한다.
- HikariCP란?
  - 스프링 부트 2.0부터 기본으로 채택된 JDBC 커넥션 풀 라이브러리로, 가볍고 빠른 성능으로 널리 사용된다.
  - `application.yml`에서 `spring.datasource.hikari` 하위 설정을 통해 세부 옵션을 조정할 수 있다.
- 주요 설정 옵션
  - `maximum-pool-size` : 풀이 유지할 수 있는 최대 커넥션 수. 너무 크게 설정하면 DB 서버에 부담을 줄 수 있고, 너무 작으면 커넥션을 기다리는 대기 시간이 길어질 수 있어 적절한 값을 찾는 것이 중요하다.
  - `minimum-idle` : 유휴 상태로 유지할 최소 커넥션 수.
  - `connection-timeout` : 커넥션 풀에서 커넥션을 가져오기 위해 대기하는 최대 시간으로, 이 시간을 초과하면 예외가 발생한다.
  - `max-lifetime` : 커넥션의 최대 생존 시간으로, 이 시간이 지나면 커넥션을 폐기하고 새로 생성한다. (DB 서버 측의 커넥션 타임아웃보다 짧게 설정하는 것이 권장된다.)
- 커넥션 풀 크기와 성능
  - 커넥션 풀 크기를 무작정 늘린다고 성능이 비례해서 좋아지지는 않는데, DB 서버의 CPU 코어 수, 디스크 I/O 등 물리적인 처리 능력에 한계가 있어 과도한 커넥션은 오히려 컨텍스트 스위칭 비용을 늘려 성능을 저하시킬 수 있다.
<br><br><br>



## 웹 보안 취약점 (XSS, CSRF, SQL Injection, IDOR)
- XSS(Cross-Site Scripting)란?
  - 공격자가 게시판 등의 입력 필드에 악성 스크립트를 삽입하고, 다른 사용자가 해당 페이지를 조회할 때 그 스크립트가 사용자의 브라우저에서 실행되도록 하는 공격이다.
  - 쿠키 탈취(세션 하이재킹), 사용자 몰래 요청 전송 등의 피해로 이어질 수 있다.
  - 방어 방법 : 사용자 입력을 HTML에 출력할 때 특수문자(`<`, `>`, `&` 등)를 이스케이프 처리하거나, Thymeleaf처럼 기본적으로 출력을 이스케이프해주는 템플릿 엔진을 사용한다. `Content-Security-Policy` 헤더로 스크립트 실행을 제한하는 것도 방어에 도움이 된다.
- CSRF(Cross-Site Request Forgery)란?
  - 사용자가 로그인된 상태(세션/쿠키 보유)를 악용하여, 공격자가 의도한 요청(비밀번호 변경, 송금 등)을 사용자 모르게 다른 사이트에서 보내도록 유도하는 공격이다.
  - 방어 방법 : 서버에서만 알고 있는 CSRF 토큰을 폼에 포함시켜 매 요청마다 함께 전송하고, 서버가 토큰의 유효성을 검증한다. 쿠키의 `SameSite` 속성을 `Strict`/`Lax`로 설정해 다른 사이트에서의 요청에는 쿠키가 자동으로 포함되지 않도록 하는 방법도 널리 쓰인다.
  - Spring Security는 기본적으로 CSRF 방어 기능을 내장하고 있다.
- SQL Injection이란?
  - 사용자 입력값을 SQL 쿼리에 그대로 문자열로 결합(concatenation)하여 실행할 때, 공격자가 입력값에 SQL 구문을 삽입해 의도하지 않은 쿼리를 실행시키는 공격이다. (예: `' OR '1'='1`)
  - 방어 방법 : PreparedStatement(바인드 파라미터)를 사용해 사용자 입력값이 SQL 구문의 일부로 해석되지 않고 순수한 데이터 값으로만 처리되도록 한다. JPA/MyBatis 같은 ORM/SQL 매퍼를 올바르게 사용하면 대부분 자동으로 방어된다.
- Broken Access Control과 IDOR(Insecure Direct Object Reference)란?
  - Broken Access Control(접근 제어 실패)은 로그인(인증)은 되어 있지만, 그 사용자가 실제로 접근 권한이 있는지(인가)를 제대로 검증하지 않아 다른 사용자의 데이터나 관리자 기능에 접근할 수 있게 되는 취약점으로, OWASP Top 10에서 꾸준히 1위로 꼽히는 가장 흔한 취약점이다.
  - IDOR은 Broken Access Control의 대표적인 유형으로, URL이나 파라미터에 포함된 리소스 식별자(DB의 PK 등)를 공격자가 임의로 바꿔서 요청했을 때, 서버가 "그 리소스가 현재 로그인한 사용자의 것이 맞는지" 확인하지 않고 그대로 응답해주는 경우에 발생한다. (예: `GET /orders/1024`에서 `1024`를 다른 사용자의 주문 번호로 바꿔 요청했을 때 타인의 주문 정보가 그대로 조회되는 경우)
  - 방어 방법
    - 리소스를 조회/수정/삭제하는 모든 요청에서, 단순히 "로그인되어 있는가"뿐 아니라 "요청한 리소스가 현재 사용자의 소유(또는 접근 권한 범위)가 맞는가"를 서버 측에서 매번 검증해야 한다. (예: `WHERE id = :orderId AND user_id = :currentUserId`처럼 조회 조건에 소유자 검증을 포함)
    - 추측하기 쉬운 순차 증가 ID 대신 UUID처럼 추측이 어려운 식별자를 사용하는 것은 보조적인 완화책일 뿐, 그 자체로 접근 권한 검증을 대체할 수는 없다.
    - 메서드 단위의 접근 제어가 필요한 경우 Spring Security의 `@PreAuthorize` 등을 활용해, 컨트롤러/서비스 레벨에서 일관되게 권한 검증 로직을 적용하는 것이 누락을 줄이는 데 도움이 된다.
<br><br><br>



## 멱등성(Idempotency)과 API 재시도
- 멱등성(Idempotency)이란?
  - 동일한 요청을 한 번 보내든 여러 번 반복해서 보내든, 서버의 상태(결과)가 동일하게 유지되는 성질을 의미한다.
  - 네트워크 타임아웃, 응답 유실 등으로 클라이언트가 안전하게 요청을 재시도할 수 있는지를 판단하는 중요한 기준이 된다.
- HTTP 메서드별 멱등성
  - GET, PUT, DELETE는 멱등하다. (PUT으로 같은 값을 여러 번 덮어써도 결과는 동일하고, 같은 리소스를 여러 번 DELETE해도 결과적으로 리소스는 없는 상태로 동일하다.)
  - POST는 일반적으로 멱등하지 않다. (같은 결제 요청을 두 번 보내면 결제가 두 번 발생할 수 있다.)
  - PATCH는 수정 내용에 따라 멱등할 수도, 아닐 수도 있다. (예: 특정 필드를 특정 값으로 "설정"하면 멱등하지만, 값을 1만큼 "증가"시키는 연산이면 멱등하지 않다.)
- 멱등하지 않은 API(결제, 주문 생성 등)에 대한 재시도 처리
  - 멱등키(Idempotency Key) 패턴 : 클라이언트가 요청마다 고유한 키를 생성해 헤더 등에 담아 전송하면, 서버는 이미 처리한 키인지 확인하여 중복 처리된 요청이라면 기존 결과를 그대로 반환하고 실제 로직은 한 번만 수행한다.
  - 멱등키와 처리 결과를 DB나 Redis 등에 일정 기간 저장해두고, 동일한 키로 재요청이 오면 저장된 결과를 조회해서 응답한다.
- API 재시도 설계 시 고려사항
  - 무한정 재시도하면 장애 상황에서 서버 부하를 가중시킬 수 있으므로, 재시도 횟수를 제한하고 지수 백오프(Exponential Backoff)를 적용하는 것이 일반적이다.
  - 모든 요청이 동시에 재시도되는 것을 막기 위해 재시도 간격에 무작위성(Jitter)을 추가하기도 한다.
<br><br><br>



## 세션 클러스터링과 Stateless 서버
- 세션(Session) 기반 인증의 한계
  - 서버가 여러 대로 스케일 아웃된 환경에서, 특정 서버의 메모리에 세션을 저장하면 로드밸런서가 요청을 다른 서버로 분산시킬 때 해당 서버에는 세션 정보가 없어 로그인 상태가 유지되지 않는 문제가 발생한다.
- 세션 클러스터링(Sticky Session)
  - 로드밸런서가 동일 클라이언트의 요청을 항상 같은 서버로 라우팅하도록 설정하는 방식이다.
  - 구현이 간단하지만, 특정 서버에 부하가 쏠릴 수 있고, 해당 서버에 장애가 발생하면 그 서버에 연결된 사용자들의 세션이 모두 유실된다는 단점이 있다.
- 세션 저장소 분리 (Redis 등)
  - 각 WAS가 세션을 자신의 메모리가 아닌 Redis 같은 중앙 저장소에 저장하고 공유하는 방식이다.
  - 어떤 서버가 요청을 처리하더라도 동일한 세션 데이터를 조회할 수 있어, 특정 서버 장애와 무관하게 세션이 유지된다는 장점이 있다.
- Stateless(무상태) 서버와 토큰 기반 인증
  - 서버가 클라이언트의 상태(세션)를 전혀 저장하지 않고, 클라이언트가 매 요청마다 필요한 인증 정보(JWT 등의 토큰)를 함께 전송하여 서버는 그 토큰만으로 인증/인가를 처리하는 방식이다.
  - 서버가 상태를 갖지 않으므로 세션 공유/클러스터링을 고민할 필요 없이 수평 확장이 자유로워, MSA나 대규모 트래픽 환경에서 널리 사용된다.
  - 다만 토큰 자체를 중간에 무효화(로그아웃, 강제 만료 등)하기 어렵다는 단점이 있어, 이를 보완하기 위해 Redis에 블랙리스트를 두거나 Refresh Token을 별도로 관리하는 방식을 함께 사용하기도 한다.
<br><br><br>



## 메시지 큐와 Kafka
- 메시지 큐(Message Queue)란?
  - 서비스(또는 서버) 간에 메시지를 비동기로 주고받을 수 있도록 중간에서 메시지를 저장하고 전달해주는 시스템이다.
  - 생산자(Producer)는 메시지를 큐에 넣기만 하고, 소비자(Consumer)는 자신의 처리 속도에 맞춰 큐에서 메시지를 꺼내 처리하기 때문에, 두 시스템이 직접 연결되지 않고 느슨하게 결합(Decoupling)된다.
- 메시지 큐를 사용하는 이유
  - 비동기 처리 : 즉시 응답할 필요가 없는 작업(이메일 발송, 알림 등)을 큐에 적재만 하고 바로 응답을 반환해 응답 속도를 높일 수 있다.
  - 시스템 간 결합도 감소 : 생산자와 소비자가 서로의 존재나 가용 상태를 알 필요 없이 큐를 통해서만 통신한다.
  - 트래픽 버퍼링 : 순간적으로 요청이 몰려도 큐에 쌓아두고 소비자가 처리 가능한 속도로 순차 처리하여, 급격한 부하로부터 시스템을 보호할 수 있다.
- Kafka란?
  - 분산 환경에서 대용량 메시지를 처리하기 위해 설계된 분산 이벤트 스트리밍 플랫폼이다.
  - 메시지는 토픽(Topic)이라는 단위로 분류되어 저장되며, 각 토픽은 병렬 처리를 위해 여러 개의 파티션(Partition)으로 나뉜다.
  - RabbitMQ 같은 전통적인 메시지 큐와 달리, 컨슈머가 메시지를 가져가도 즉시 삭제하지 않고 설정된 보관 기간(retention) 동안 로그 형태로 남아 있어, 여러 컨슈머 그룹이 동일한 메시지를 각자 독립적으로 소비할 수 있다.
- Kafka의 주요 특징
  - 프로듀서는 메시지를 파티션에 추가(append-only)하는 방식으로 기록하며, 순차 디스크 I/O를 활용해 매우 높은 처리량을 제공한다.
  - 같은 파티션 내에서는 메시지의 순서가 보장되지만, 서로 다른 파티션 간에는 순서가 보장되지 않는다.
  - 컨슈머 그룹(Consumer Group) 단위로 파티션을 나누어 소비하기 때문에, 컨슈머 수를 늘려 처리량을 수평적으로 확장할 수 있다.
  - 각 파티션은 여러 브로커에 복제(Replication)되어, 일부 브로커에 장애가 발생해도 가용성을 유지할 수 있다.
<br><br><br>



## 컨슈머 랙(Consumer Lag)과 데드 레터 큐(Dead Letter Queue, DLQ)
- 컨슈머 랙(Consumer Lag)이란?
  - 파티션에 가장 마지막으로 적재된 메시지의 오프셋(Log End Offset)과, 컨슈머가 마지막으로 처리하고 커밋한 오프셋(Committed Offset) 사이의 차이를 의미한다. 즉 "컨슈머가 아직 처리하지 못하고 밀려 있는 메시지의 수"를 나타낸다.
  - 프로듀서가 메시지를 생산하는 속도가 컨슈머가 소비(처리)하는 속도보다 빠를 때 랙이 점점 쌓이며, 랙이 계속 증가한다는 것은 컨슈머가 실시간 처리 속도를 따라가지 못하고 있다는 신호이다.
  - 주요 발생 원인
    - 컨슈머의 처리 로직 자체가 느리거나(DB 쓰기, 외부 API 호출 등), GC(Garbage Collection) Pause로 컨슈머가 일시적으로 멈추는 경우.
    - 컨슈머 그룹에 새 컨슈머가 추가/제거되며 파티션을 재할당하는 리밸런싱(Rebalancing)이 자주 발생해, 그 동안 메시지 소비가 멈추는 경우.
    - 파티션 수보다 컨슈머 수가 적어 일부 컨슈머가 여러 파티션을 혼자 처리해야 하는 경우.
  - 모니터링 및 대응
    - Kafka는 `kafka-consumer-groups.sh` 명령어나 Burrow, Kafka Exporter + Prometheus/Grafana 같은 도구로 컨슈머 랙을 모니터링할 수 있으며, 랙이 임계치를 넘으면 알림을 보내는 방식으로 운영한다.
    - 근본적인 해결 방법은 컨슈머(또는 파티션) 수를 늘려 병렬 처리량을 높이거나, 컨슈머의 처리 로직 자체를 최적화(배치 처리, 비동기화 등)하는 것이다.
- 데드 레터 큐(Dead Letter Queue, DLQ)란?
  - 컨슈머가 특정 메시지를 처리하는 데 반복적으로 실패했을 때, 그 메시지를 무한정 재시도하거나 그냥 버리는 대신 별도로 분리된 토픽(DLQ)에 옮겨 담아두는 패턴이다.
  - 일반적인 처리 흐름 : 메시지 처리 실패 → 정해진 횟수만큼 재시도 → 그래도 계속 실패하면 원본 메시지(+실패 원인, 재시도 횟수 등 메타데이터)를 DLQ 토픽으로 전송 → 해당 메시지는 정상 토픽의 처리 흐름에서는 건너뛰고 다음 메시지를 계속 소비한다.
  - DLQ를 사용하는 이유
    - 하나의 문제 있는 메시지(Poison Message) 때문에 컨슈머가 그 메시지에 멈춰서 뒤에 있는 정상 메시지들까지 처리하지 못하는 상황(Head-of-Line Blocking)을 방지할 수 있다.
    - 실패한 메시지들을 한곳에 모아두어, 이후 원인을 분석하거나 수동으로 재처리(Replay)할 수 있다.
  - Spring Kafka에서는 `DefaultErrorHandler`와 `DeadLetterPublishingRecoverer`를 조합해 재시도 후 실패한 메시지를 자동으로 별도 토픽으로 보내는 기능을 제공한다.
<br><br><br>



## REST, GraphQL, gRPC 비교
- REST
  - 자원(Resource)을 URI로 표현하고, HTTP 메서드(GET, POST, PUT, DELETE 등)를 이용해 자원에 대한 행위를 표현하는 아키텍처 스타일이다.
  - 구현이 간단하고 널리 알려져 있어 생태계(도구, 캐싱, 문서화 등)가 잘 갖춰져 있지만, 클라이언트가 필요한 데이터보다 많이 받거나(Over-fetching) 여러 번 요청해야 필요한 데이터를 모두 모을 수 있는(Under-fetching) 경우가 발생할 수 있다.
- GraphQL
  - 클라이언트가 필요한 데이터의 모양(shape)을 쿼리로 직접 명시해서 요청하면, 서버는 정확히 그 모양에 맞는 데이터만 응답하는 쿼리 언어이자 런타임이다.
  - Over-fetching/Under-fetching 문제를 해결할 수 있고, 여러 자원을 한 번의 요청으로 함께 조회할 수 있다는 장점이 있다.
  - 반면 단일 엔드포인트(보통 `/graphql`)로 모든 요청을 처리하기 때문에 HTTP 캐싱을 그대로 활용하기 어렵고, 복잡한 쿼리를 제한하지 않으면 과도한 리소스를 사용하는 쿼리가 실행될 위험이 있다.
- gRPC
  - 구글이 개발한 RPC(Remote Procedure Call) 프레임워크로, Protocol Buffers(바이너리 직렬화)와 HTTP/2를 기반으로 동작한다.
  - 바이너리 포맷을 사용하고 HTTP/2의 멀티플렉싱을 활용하기 때문에, JSON 기반의 REST보다 전송 효율과 속도가 뛰어나며 양방향 스트리밍 통신도 지원한다.
  - 서비스 간 통신에 사용할 메시지와 메서드를 `.proto` 파일로 명세하고, 이를 바탕으로 여러 언어의 클라이언트/서버 코드를 자동 생성할 수 있어 타입 안정성이 높다.
  - 바이너리 포맷 특성상 사람이 직접 읽기 어렵고, 브라우저에서 기본적으로 호출하기 어려워(gRPC-Web 등 별도 지원 필요) 주로 서버 간(내부 MSA) 통신에 많이 사용된다.
- 선택 기준
  - 외부에 공개하는 범용적인 공개 API에는 REST가, 클라이언트(특히 모바일 등 대역폭이 제한적인 환경)가 다양한 형태의 데이터를 유연하게 조합해서 요청해야 하는 경우에는 GraphQL이, MSA 내부에서 서비스 간 고성능 통신이 필요한 경우에는 gRPC가 적합하다.
<br><br><br>



## 분산 락(Distributed Lock)
- 분산 락이 필요한 이유
  - 서버가 여러 대로 확장된(스케일 아웃) 환경에서는, 자바의 synchronized나 ReentrantLock 같은 로컬 락은 하나의 프로세스(JVM) 내부에서만 유효하기 때문에 다른 서버의 스레드가 동시에 접근하는 것을 막을 수 없다.
  - 여러 서버(프로세스)에 걸쳐 동일한 자원(재고 차감, 선착순 쿠폰 발급 등)에 대한 동시 접근을 제어하려면, 모든 서버가 공통으로 바라볼 수 있는 외부 저장소를 이용한 분산 락이 필요하다.
- Redis를 이용한 분산 락
  - `SETNX`(SET if Not eXists) 명령어를 이용해, 키가 존재하지 않을 때만 값을 설정하는 방식으로 락 획득을 구현할 수 있다. 락을 획득하면 그 이후 요청들은 동일한 키를 설정하지 못해 대기하거나 실패한다.
  - 락을 획득한 서버가 장애로 인해 락을 영영 해제하지 못하는 상황(교착 상태)을 막기 위해, 락 키에 반드시 TTL(만료 시간)을 함께 설정해야 한다.
  - Redisson 같은 라이브러리는 락 획득/해제뿐 아니라, 락을 점유한 클라이언트가 살아 있는 동안 TTL을 자동으로 연장해주는 Watchdog 기능을 제공해 안전하게 분산 락을 다룰 수 있도록 돕는다.
- 분산 락 구현 방식 비교
  - Redis : 인메모리 기반으로 락 획득/해제 속도가 매우 빠르지만, Redis 자체에 장애가 발생하면 락의 안전성이 깨질 수 있다는 단점이 있다. (다수의 Redis 노드를 활용하는 Redlock 알고리즘으로 보완하기도 한다.)
  - DB(MySQL) : `SELECT ... FOR UPDATE` 또는 네임드 락(`GET_LOCK`) 등을 이용할 수 있지만, Redis에 비해 처리 속도가 느리고 DB에 추가적인 부하를 줄 수 있다.
  - ZooKeeper : 분산 코디네이션에 특화된 도구로, 락을 비롯해 리더 선출 등 다양한 분산 조정 기능을 안정적으로 제공하지만 별도의 인프라를 구축/운영해야 하는 부담이 있다.
<br><br><br>
