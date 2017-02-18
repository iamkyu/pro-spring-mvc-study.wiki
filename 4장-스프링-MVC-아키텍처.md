# 4장. 스프링 MVC 아키텍처

3장 웹 애플리케이션 아키텍처 - 4장 스프링 MVC 아키텍처



## MVC 패턴

- Model / View / Controller 관심사의 분리
- 설계패턴 => 객체 설계 패턴(디자인패턴) No => 아키텍쳐 설계 패턴
  - MVC프레임워크라고 하는데 그렇다면 프레임워크를 하나의 아키텍쳐라고 할 수 있을까?

|           | Architecture Pattern   | Design Pattern            |
| --------- | ---------------------- | ------------------------- |
| Ownership | Architect              | Modeler, Developer        |
| Domain    | System, Subsystem      | Component                 |
| Phase     | Inception, Elaboration | Elaboration, Construction |



### 참고

- 지디넷 - [질서 있는 아키텍처 패턴이야기-1](http://www.zdnet.co.kr/news/news_view.asp?artice_id=20090609004219&type=det&re=	)
- 지디넷 - [질서 있는 아키텍처 패턴이야기-2](http://www.zdnet.co.kr/news/news_view.asp?artice_id=20090621222625&type=det&re=)
- 지디넷 - [질서 있는 아키텍처 패턴이야기-3](http://www.zdnet.co.kr/news/news_view.asp?artice_id=20090623150606&type=det&re=)





## DispatcherServlet

- `org.springframework.web.servlet.DispatcherServlet` Class

웹 UI 컨트롤러나 HTTP 기반의 원격 서비스 등의  HTTP 요청에 대한 핸들러/컨트롤을 위한 중앙 디스패처. 요청을 처리하기 위해 등록 된 핸들러로 요청을 보내고 편리한 맵핑과 예외 처리 기능을 제공.

이 서블릿은 매우 유연하다. 적절한 어댑터 클래스만 구현 된다면 어떠한 작업흐름(workflow) 에도 사용할 수 있다. DispatcherServlet은 다른 request-driven web MVC 프레임워크와 구별 되는 다음과 같은 기능들을 제공한다.

- 자바빈즈 설정 매커니즘을 기반으로 한다.
- 전처리기나 애플리케이션의 일부로써 요청(request)을 핸들러객체로 라우팅 하기 위해 어떠한 `HandlerMapping` 구현체라도 사용할 수 있다. 기본 값은 `BeanNameUrlHandlerMapping` 과 `DefaultAnnotationHandlerMapping` 이다. 핸들러맵핑 객체는 서블릿의 애플리케이션컨텍스트에서 빈으로 정의될 수 있으며 `HandlerMapping` 인터페이스를 구현하여 재정의할 수 도 있다. 또한 어떠한 빈 이름도 가질 수 있다 (이는 타입으로 테스트 된다).
- 어떠한 HandlerAdapter 와도 사용할 수 있다. 이는 어떠한 handler 인터페이스와도 사용할 수 있음을 의미한다. 기본적으로 제공되는 어댑터는 스프링의 `HtppRequestHandler` 및 `Controller` 인터페이스에 대한 `HttpRequestHandlerAdapter`,  `SimpleControllerHandleAdapter` 이다. `AnnotationMethodHandlerAdapter` 도 기본적으로 등록된다. `HandlerAdapter` 객체는 애플리케이션컨텍스트에 빈으로 저장되며 재정의할 수도 있으며,  HandlerMapping 들과 마찬가지로 HandlerAdapter 들도 어떠한 빈 이름도 가질 수 있다 (이는 타입으로 테스트 된다).
- 디스패처의 예외 처리 전략은 `HandlerExceptionResolver`로 지정할 수 있다. 예를 들어 특정 예외를 에러페이지에 맵핑할 수 있다. `AnnotationMethodHandlerExceptionResolver`,  `ResponseStatusExceptionResolver`, `DefaultHandlerExceptionResolver` 는 기본 예외처리전략이다. 이 리졸버들은 애플리케이션 컨텍스트를 통해 재정될 수 있으며 어떠한 빈 이름도 가질 수 있다 (이는 타입으로 테스트 된다).
- 뷰를 결정하는 전략은 `ViewResolver` 구현을 통해 지정될 수 있으며, 뷰 이름으로 뷰 객체를 찾을 수 있다. 기본은 `InternalResourceViewResolver` 이고, 뷰리졸버 객체를 애플리케이션 컨텍스트에 추가하거나 재정의할 수 있다. 마찬가지로 어떠한 빈 이름도 가질 수 있다 (이는 타입으로 테스트 된다).
- 만약 뷰 또는 뷰이름을 사용자가 별도로 지정하지 않으면 `RequestToViewNameTranslator` 가 요청(Request)을 참조해서 뷰이름을 결정한다. 정확한 빈이름은 `viewNameTranslaotr` 이다. 기본 설정은 `DefaultRequestToViewNameTranslaotr` 이다.
- 파일 요청(multipart)을 처리하기 위한 디스패처의 전략은 `MultipartResolver` 구현에 따라 결정된다. 아파치 Commons FileUpload와 Servlet 3 버전을 위한 구현은 포함되어 있다. 일반적인 선택은 `CommonsMultipartResolver` 이며, 멀티파트리졸버 빈의 이름은 `multipartResolver`이다. 기본값은 `none`이다.
- 로케일 처리 전략은 `LocaleResolver` 에 의해 결정 된다. `Out-of-the-box` 구현은 HTTP accept 헤더, 쿠키 또는 세션 처럼 작동한다. `LocaleResolver` 빈 이름은 `localeResolver` 이고 기본값은 `AcceptHeaderLocaleResolver` 이다.
- 테마 처리 전략은 `ThemeResolver` 에 의해 결정 된다 (내용이 더 있으나 생략).

`@RequestMapping` 애노테이션은 부합되는 `HandlerMapping` 또는 `HandlerAdapter` 가 디스패처에 구현된 경우에만 처리 된다. 기본 설정은 이를 처리할 수 있도록 되어 있다. 만약, `HandlerMapping` 또는 `HandlerAdapter` 를 재정의 하는경우에는 `DefaultAnnotationHandlerMapping` 또는 `AnnotationMethodHandlerAdapter` 가 `@RequestMapping` 애노테이션을 처리하도록 해야 한다.

하나의 웹애플리케이션에서 여러개의 디스패쳐서블릿을 정의할 수 있다. 각 서블릿은 자체 네임스페이스에서 작동하며 맵핑, 핸들러 등을 로드한다. 오직 `ContextLoaderListener` 에 의해 로드 된 루트 애플리케이션 컨텍스트만 모든 디스패쳐서블릿이 공유하게 된다.

스프링 3.1부터는 디스패처서블릿이 직접 웹 애플리케이션 컨텍스트를 생성하는 것이 아니라 주입 받을 수 있다.



## HandlerMapping

- `org.springframework.web.servlet.HandlerMapping` Interface

요청(request)과 핸들러 객체 사이의 맵핑을 위해 구현되는 인터페이스.

 핸들러맵핑은 개발자에 의해 구현될 수 있지만 `BeanNameurlHandlerMapping` 과 `DefaultAnnotationHandlerMapping` 이 프레임워크에 포함되어 있기 때문에 필수는 아니다. 만약 핸들러맵핑 빈이 애플리케이션컨텍스트에 등록되어 있지 않음면 former(?) 이 기본값이다.

핸들러맵핑 구현은 맵핑 된 인터셉터들을 지원할 수 있지만 반드시 해야 하는 건 아니다. 핸들러는 항상 `HandlerExcutionChain` 인스턴스에 감싸지며 선택적으로 `HandlerInterception` 의 인스턴스가 일부 제공된다. 디스패처서블렛은 먼저 각 핸들러인터셉터의 프리핸들(preHandle) 메소드를 지정 된 순서대로 호출하고 모든 프리핸들 메소드가 정상적으로 실행되면 (returned true) 호출 된 핸들러를 실행한다.

핸들러맵핑을 파라미터화하는 기능은 스프링MVC 프레임워크의 강력한 기능이다. 예를 들어, 세션상태나 쿠키 상태 등의 다른 상태를 기반으로 임의의 맵핑을 정의할 수 있다.

주: `Ordered` 인터페이스를 구현하여 디스패처서블릿에서 적용하기 위한 우선 순위를 지정할 수 있다. 순서가 지정되지 않은 인스턴스는 가장 낮은 우선 순위로 처리 된다.



## HandlerAdapter

- `org.springframework.web.servlet.HandlerAdapter` Interface

MVC 프레임워크의 SPI, 코어 MVC 워크플로어를 매개변수화 가능하게 한다.

요청(request)을 처리하기 위해 각 핸들러 유형에 대해 구현되어야 할 인터페이스이다. 이 인터페이스는 `DispatcherServlet` 을 무한대로 확장할 수 있게 한다. 디스패처서블릿은 핸들러어댑터 인터페이스를 통해 포함 된 모든 핸들러에 접근할 수 있다. 즉, 특정 핸들러 타입으로 제한하는 코드를 직접적으로 포함하지 않는다.

핸들러는 오브젝트 타입이 될 수 있다. 이것은 코드의 변경 없이 다른 프레임워크의 핸들러를 스프링프레임워크에 통합할 수 있게 하고 특정 자바 인터페이스에 종속되지 않는 애노테이션 기반 핸들러 객체를 허용하기 위함이다.

핸들러인터페이스는 애플리케이션 개발자를 위한 것이 아니다. 자신의 Web workflow 를 개발하려는 핸들러에서 사용할 수 있다.







## MVC

### Request(action) based MVC

- http://stackoverflow.com/questions/4801891/difference-between-request-mvc-and-component-mvc

요청기반 MVC에서는 단일 프론트 컨트롤러 서블릿이 요청 받은 URL과 파라미터를 기반으로 액션 모델로 위임한다. 액션모델에서는 원시 HttpServletRequest와 HttpServletResponse 객체를 직접 처리 한다. 요청 파라미터를 수집하고 변환하고 유효성을 검사하는 코드를 직접 작성해야 하며, 필요할 경우 비즈니스 로직이 호출되기 전에 모델의 값들을 갱신하는 코드를 작성해야 한다.

- http://www.inovum-solutions.com/wp/uncategorized/682/

푸시 기반 MVC라고도 알려진 액션 기반 프레임워크는 가장 일반적으로 사용된다(예: 스트럿츠). 기본 아이디어는 요청(request)이 웹브라우저에서 웹서버로 갈때 컨트롤러로 작동하는 핸들러가 있다는 것이다. 핸들러는 요청 데이터를 취하여 어떤 유형의 모델에 넣은 다음 해당 모델을 뷰(일반적으로 JSP)에 푸시한다. 그런 다음 뷰가 모델 데이터를 렌더링한다. 이해하기 쉽고 매우 간단한 프로세서이다.



### Component based MVC

- http://stackoverflow.com/questions/4801891/difference-between-request-mvc-and-component-mvc

컴포넌트 기반  MVC에서는 단일 프론트 컨트롤러가 요청 파라미터를 수집, 변환 및 유효성을 검사하고 모델 값들을 갱신하므로 개발자는 오직 비즈니스 로직에만 집중하면 된다. 컨트롤러가 값을 수집/변환/유효성검사/갱신 하는 방법 모두 뷰에서 확인할 수 있다. 순수 HTML 으로는 이것이 불가능하므로 특정한 마크업 언어를 필요로 한다. JSF 2.0의 경우 XML (XHTML) 기반이다. XML을 사용하여 UI 컴포넌트를 정의해야 한다. 여기에는 컨트롤러가 모델 값을 수집/변환/유효성검사/갱신 하는 방법과 필요한 HTML을 랜더링 하는 방법을 포함한다.

- http://www.inovum-solutions.com/wp/uncategorized/682/

풀(Pull) 기반 MVC 라고도 알려진 컴포넌트 기반 MVC 프레임워크는 풍부한 UI 개발에 중점을 둔다. 이 프레임워크는 요청-처리 컨셉과는 조금 다른 뷰 생성 또는 뷰 랜더링 컨셉을 가진다. 애플리케이션 내에는 재사용 가능한 멋진 UI 컴포넌트 세트가 포함되어 있다. 일반적으로 JSF, Wicket, Tapestry가 있다. 컴포넌트 기반의 MVC 프레임워크를 사용하면 여러 컨트롤러에서 데이터를 가져와 렌더링하는 것은 뷰의 책임이다. 컨틀롤러가 적당한 데이터를 뷰에 전달하는 것이 아니라 뷰가 직접 적절한 컨트롤러에서 데이터를 가져온다. 여전히 모델(model)은 존재하며 일반적으로 자바 객체로 나타난다. 요청기반MVC 프레임워크와의 차이점은 뷰가 데이터에 접근하는 방법이다.



### Versus

두 MVC의 장단점은 명확하다. 요청 기반 MVC 프레임워크에서는 더 많은(보일러플레이트) 코드를 작성해야 한다. 하지만 뷰(HTML/CSS/JS) 에 대해 훨씬 세밀하게 제어할 수 있다. 반면 컴포넌트 기반 MVC 프레임워크에서는 직접 많은 코드를 작성할 필요가 없다. 그러나 뷰(HTML/CSS/JS)에 대한 세분화 된 제어가 어렵다. 표준으로 제공되는 구현과 조금 다르게 구현하려는 경우 요청 기반 MVC 프레임워크에 비해서 더 많은 시간을 낭비하게 된다.

- http://stackoverflow.com/questions/4801891/difference-between-request-mvc-and-component-mvc