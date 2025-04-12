개요 
오늘날 웹 프레임워크(Spring)의 대중화로 인해, 웹 프로그래머가 직접 서블릿 API를 사용하여 서비스를 구현하는 일은 점점 줄어들고 있다.

 개요 
오늘날 웹 프레임워크(Spring)의 대중화로 인해, 웹 프로그래머가 직접 서블릿 API를 사용하여 서비스를 구현하는 일은 점점 줄어들고 있다.

 

웹 애플리케이션 서버(예: tomcat)는 클라이언트와 서버 간의 소켓 통신에 필요한 TCP/IP 연결관리, HTTP 프로토콜 해석 등 전반적인 과정을 추상화하는 환경을 제공하기 때문에 웹 애플리케이션 프로그래머는 이러한 저수준 작업을 신경 쓰지 않고, 비즈니스 로직 구현에 집중할 수 있다.

 

그러나, 웹 애플리케이션 서버와 프레임워크가 제공하는 추상화된 API만을 사용하면 내부 동작 원리를 깊게 이해하기 어렵다.

 

자바 웹 프로그래밍에서 서블릿은 HTTP 요청에 대한 로직수행의 최초 진입점일 뿐만아니라, 웹 프레임워크를 사용해 구현되는 서비스도 결국 내부적으로 서블릿 컨테이너 위에서 처리된다는 점에서 서블릿과 서블릿 컨테이너에 대한 정확한 이해가 자바 웹 프로그래밍에서 차지하는 중요성은 무엇보다 크다고 생각된다.

 

이에 따라, 서블릿과 서블릿 컨테이너의 동작 과정에 대해 살펴보고자 한다.

 

서블릿과 서블릿 컨테이너
자바 서블릿(Java Servlet)은 자카르타 EE(Jakarta EE, 구 Java EE) 사양의 일부로, 자바를 이용해 HTTP 요청과 응답을 처리하기 위한 서버 측 컴포넌트의 표준 인터페이스(스펙)이다. 흔히 '서블릿'이라고 불리며, 실제 구현은 이 인터페이스를 기반으로 한다.

 

서블릿 컨테이너는 Jakarta Servlet 사양에서 정의한 인터페이스와 생명주기 관리 규칙에 따라 서블릿을 생성하고 관리하며 실행하도록 구현되어야 한다. 따라서 서블릿은 독립적으로 동작하지 않고, 반드시 서블릿 컨테이너의 제어 하에서 실행된다. 가장 대표적인 서블릿 컨테이너는 톰캣이다.(톰캣은 웹서버와 서블릿 컨테이너 역할을 함께 수행한다.)

 

서블릿 컨테이너는 단순히 서블릿을 실행시키는 것에 그치지 않는다. 다음과 같은 핵심 기능을 함께 제공한다.

먼저 서블릿의 생성부터 소멸까지의 생명주기를 관리하며, 클라이언트의 HTTP 요청을 수신하고 응답을 반환하는 역할도 수행한다. 또한, 서버 소켓을 열고 I/O 스트림을 통해 클라이언트와 통신하며, 여러 요청을 동시에 처리하기 위해 스레드 풀 기반의 병렬 처리도 제공한다.

 

서블릿 생명주기 관리: 생성 → 초기화(init) → 요청 처리(service) → 소멸(destroy)
요청/응답 처리: HTTP 요청을 수신하고 적절한 서블릿에 전달
소켓 및 I/O 스트림 관리: 클라이언트와의 통신을 위한 소켓 연결 및 스트림 처리
멀티스레드 처리: 다수의 클라이언트 요청을 동시에 처리하기 위해 스레드 풀 기반의 병렬 처리
 

서블릿 컨테이너의 HTTP 요청 흐름
위에 작성한 서블릿 컨테이너의 역할을 기반으로 HTTP 요청처리흐름을 정리해보면 다음과 같다.

 

클라이언트로부터 서블릿 컨테이너가 요청을 받으면 소켓 통신을 통해 HTTP 메시지를 받는다. 그 후 스레드 풀에 스레드 하나가 작업을 할당 받아 HTTP 메시지를 파싱하여 HttpServletRequest객체를 생성하고, HttpServletResponse도 같이 생성한다.  

 

그리고 HttpServletRequest에 담긴 URL주소를 보고 web.xml또는 @WebServlet 어노테이션에 매핑되는 서블릿을 찾는다.

이때 서블릿 컨테이너가 찾은 서블릿의 service()메소드에게 HttpServletRequest객체 HttpServletResponse객체를 넘겨준다. service()메소드는 HTTP 메소드(GET, POST)에 따른 메소드 doGet()또는 doPost()로 분기 되도록 처리된다.


서블릿 컨테이너 요청 흐름
 

 

서블릿 생명 주기(life-cycle)
서블릿 컨테이너는 서블릿의 생명주기를 관리한다고 하였다. 서블릿은 단지 자바 클래스로 스스로 생명주기를 관리할 수 없다. 그저 라이프 사이클 메소드를 정의할 뿐이다. 따라서 생명주기 메소드를 호출할 서블릿 컨테이너(Tomcat, Jetty)가 필요하다.

 Serlvet인터페이스를 살펴보면, init(), service(), detory() 메소드가 존재한다. 이 메소드들의 서블릿의 라이프 사이클 메소드라고 하며, 서블릿 컨테이너는 라이프 사이클 메소드를 호출하여 서블릿 생명주기를 관리한다.

public interface Servlet {
    public void init(ServletConfig config) throws ServletException;
    
    public void service(ServletRequest req, ServletResponse res)
	throws ServletException, IOException;
	
    public void destroy();
}
 

서블릿 컨테이너는 web.xml설정 파일 또는 @WebServlet 어노테이션을 파싱하여,  서블릿과 URL 간의 매핑 정보를 로드하고 등록한다. load-on-startup 설정 값에 따라 아래와 같이 동작한다. 참고로 load-on-startup 설정 값이 없다면 디폴트로 지연로딩이다.

0 또는 양의 정수일 경우: 웹 애플리케이션 시작 시 서블릿 클래스가 로드되고 인스턴스가 생성되며, init() 메소드가 호출된다. (Eager Loading)
미설정 또는 음수일 경우: 해당 서블릿에 대한 첫 요청 시 클래스가 로드되고 인스턴스가 생성되며, init() 메소드가 호출된다. (Lazy Loading)

서블릿 라이프 사이클(출처 : https://www.oreilly.com/library/view/head-first-servlets/9780596516680/ch04s02.html)
 

초기화가 완료된 서블릿은 클라이언트 요청을 처리한 준비가 완료된 상태이며, 요청이 들어오면 service()메소드가 호출되어 요청의 HTTP 메소드(GET, POST 등)에 따라 doGet(), doPost() 메소드로 분기된다. 서블릿 컨테이너가 종료되면 destory() 메소드를 호출한다.

서블릿은 디자인 패턴의 싱글톤 패턴으로 작성된 것은 아니지만, 서블릿 컨테이너의 인스턴스를 하나만 생성하여 등록하는 방식으로 인해 싱글톤처럼 동작한다. 즉, 하나의 서블릿을 여러 스레드(여러 요청)가 공유한다는 뜻이다. 따라서 서블릿 내부에 static변수, 인스턴스 변수를 사용한다면 동시성 문제가 발생할 수 있어 주의해야한다.

[인스턴스 변수(필드)사용하는 경우]
public class MyServlet extends HttpServlet {
    private Connection connection; // 공유 자원

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse res) {
        // 여러 스레드가 동시에 이 필드에 접근 → 동시성 문제 발생 가능
        connection = getNewConnection(); 
        ...
    }
}
[지역변수를 사용하는 경우]
@Override
protected void doPost(HttpServletRequest req, HttpServletResponse res) {
    Connection connection = getNewConnection(); // 스레드마다 별도
    ...
}
 

 

서블릿 사용법
1. 서블릿 클래스는 HttpServlet을 상속 받고 public 클래스로 선언해야한다. 
2. 사용자 요청을 처리하기 위해 doGet()메서드나 doPost()메서드를 오버라이딩하여 구현해야한다.
3. doGet(), doPost()는 ServletException과 IOException예외를 던지도록 해야한다.
4. doGet(), doPost()메서드를 호출할때는 매개변수로 HttpServletReqeust, HttpServletResponse를 사용한다.

 

public class MySerlvet extends HttpServlet {  
  
    @Override  
    public void doGet(HttpRequest request, HttpResponse response) throws ServletException, IOException {  

		// 서비스 로직 작성
    }  
}
 

 

서블릿 등록과 매핑
서블릿은 클라이언트 요청 URI와 서블릿을 연결해주는 작업이 필요하다. 이 방법에는 두가지 방식이 있다.

 web.xml에 기술하는 방법
@WebServlet annotation을 사용하여 코드에 명시하는 방법
 

web.xml에서 매핑
load-on-startup은 서블릿 객체 생성 시점을 결정한다. load-on-startup이 0또는 양수일 경우 웹 애플리케이션 시작 시 서블릿 클래스가 로드되고 인스턴스가 생성되며, init() 메서드가 호출된다. 미설정 또는 음수일 경우에는 해당 서블릿에 대한 첫 요청 시 클래스가 로드되고 인스턴스가 생성되며, init() 메서드가 호출된다.

<servlet> <!-- 서블릿 등록 -->
	<servlet-name>서블릿명</serlvet-name>
	<servlet-class>패키지를 포함한 서블릿 클래스 명</servleet-class>
	<load-on-startup>1</load-on-startup> <!-- 서블릿 인스턴스 생성 시점 결정 -->
</serlvet>
<servlet-mapping> <!-- 서블릿과 요청명(요청 UR) 매핑-->
	<servlet-name>서블릿명</servlet-name>
	<url-pattern>클라이언트 요청 URL</url-pattern>
</serlvet-mapping>
 

 Annotation 매핑
여러 서블릿을 web.xml에 설정할 경우 복잡해진다는 단점이 있다. 따라서 톰캣 7버전부터는 각 서블릿에 Annotation으로 매핑하는 기능이 추가되었다.

@WebServlet("/12Servlet/AnnoMapping.do")
public class AnnoMapping extends HttpServlet {
	@Override
	protected void doGet(HttpRequest request, HttpResponse response) throws ServletException, IOException {  
	req.setAttribute("message", "@WebServlet으로 매핑");
	req.getRequestDispatcher("/12Servlet/AnnoMapping.jsp").forward(request, response);
	}
}
 

 
 
 

 
참고 자료
- 이병승, 자바 웹을 다루는 기술, 2019.01.10 길벗 140-173p

- 성낙현, Must Have 성낙현의 JSP 자바 웹 프로그래밍, 2021.11.15 골든래빗 446-476p

- 서블릿과 서블릿 컨테이너, [https://hudi.blog/servlet-and-servlet-container](https://hudi.blog/servlet-and-servlet-container/))

- stackoverflow, https://stackoverflow.com/questions/809775/what-does-the-servlet-load-on-startup-value-signify

웹 애플리케이션 서버(예: tomcat)는 클라이언트와 서버 간의 소켓 통신에 필요한 TCP/IP 연결관리, HTTP 프로토콜 해석 등 전반적인 과정을 추상화하는 환경을 제공하기 때문에 웹 애플리케이션 프로그래머는 이러한 저수준 작업을 신경 쓰지 않고, 비즈니스 로직 구현에 집중할 수 있다.

 

그러나, 웹 애플리케이션 서버와 프레임워크가 제공하는 추상화된 API만을 사용하면 내부 동작 원리를 깊게 이해하기 어렵다.

 

자바 웹 프로그래밍에서 서블릿은 HTTP 요청에 대한 로직수행의 최초 진입점일 뿐만아니라, 웹 프레임워크를 사용해 구현되는 서비스도 결국 내부적으로 서블릿 컨테이너 위에서 처리된다는 점에서 서블릿과 서블릿 컨테이너에 대한 정확한 이해가 자바 웹 프로그래밍에서 차지하는 중요성은 무엇보다 크다고 생각된다.

 

이에 따라, 서블릿과 서블릿 컨테이너의 동작 과정에 대해 살펴보고자 한다.

 

서블릿과 서블릿 컨테이너
자바 서블릿(Java Servlet)은 자카르타 EE(Jakarta EE, 구 Java EE) 사양의 일부로, 자바를 이용해 HTTP 요청과 응답을 처리하기 위한 서버 측 컴포넌트의 표준 인터페이스(스펙)이다. 흔히 '서블릿'이라고 불리며, 실제 구현은 이 인터페이스를 기반으로 한다.

 

서블릿 컨테이너는 Jakarta Servlet 사양에서 정의한 인터페이스와 생명주기 관리 규칙에 따라 서블릿을 생성하고 관리하며 실행하도록 구현되어야 한다. 따라서 서블릿은 독립적으로 동작하지 않고, 반드시 서블릿 컨테이너의 제어 하에서 실행된다. 가장 대표적인 서블릿 컨테이너는 톰캣이다.(톰캣은 웹서버와 서블릿 컨테이너 역할을 함께 수행한다.)

 

서블릿 컨테이너는 단순히 서블릿을 실행시키는 것에 그치지 않는다. 다음과 같은 핵심 기능을 함께 제공한다.

먼저 서블릿의 생성부터 소멸까지의 생명주기를 관리하며, 클라이언트의 HTTP 요청을 수신하고 응답을 반환하는 역할도 수행한다. 또한, 서버 소켓을 열고 I/O 스트림을 통해 클라이언트와 통신하며, 여러 요청을 동시에 처리하기 위해 스레드 풀 기반의 병렬 처리도 제공한다.

 

서블릿 생명주기 관리: 생성 → 초기화(init) → 요청 처리(service) → 소멸(destroy)
요청/응답 처리: HTTP 요청을 수신하고 적절한 서블릿에 전달
소켓 및 I/O 스트림 관리: 클라이언트와의 통신을 위한 소켓 연결 및 스트림 처리
멀티스레드 처리: 다수의 클라이언트 요청을 동시에 처리하기 위해 스레드 풀 기반의 병렬 처리
 

서블릿 컨테이너의 HTTP 요청 흐름
위에 작성한 서블릿 컨테이너의 역할을 기반으로 HTTP 요청처리흐름을 정리해보면 다음과 같다.

 

클라이언트로부터 서블릿 컨테이너가 요청을 받으면 소켓 통신을 통해 HTTP 메시지를 받는다. 그 후 스레드 풀에 스레드 하나가 작업을 할당 받아 HTTP 메시지를 파싱하여 HttpServletRequest객체를 생성하고, HttpServletResponse도 같이 생성한다.  

 

그리고 HttpServletRequest에 담긴 URL주소를 보고 web.xml또는 @WebServlet 어노테이션에 매핑되는 서블릿을 찾는다.

이때 서블릿 컨테이너가 찾은 서블릿의 service()메소드에게 HttpServletRequest객체 HttpServletResponse객체를 넘겨준다. service()메소드는 HTTP 메소드(GET, POST)에 따른 메소드 doGet()또는 doPost()로 분기 되도록 처리된다.


서블릿 컨테이너 요청 흐름
 

 

서블릿 생명 주기(life-cycle)
서블릿 컨테이너는 서블릿의 생명주기를 관리한다고 하였다. 서블릿은 단지 자바 클래스로 스스로 생명주기를 관리할 수 없다. 그저 라이프 사이클 메소드를 정의할 뿐이다. 따라서 생명주기 메소드를 호출할 서블릿 컨테이너(Tomcat, Jetty)가 필요하다.

 Serlvet인터페이스를 살펴보면, init(), service(), detory() 메소드가 존재한다. 이 메소드들의 서블릿의 라이프 사이클 메소드라고 하며, 서블릿 컨테이너는 라이프 사이클 메소드를 호출하여 서블릿 생명주기를 관리한다.

public interface Servlet {
    public void init(ServletConfig config) throws ServletException;
    
    public void service(ServletRequest req, ServletResponse res)
	throws ServletException, IOException;
	
    public void destroy();
}
 

서블릿 컨테이너는 web.xml설정 파일 또는 @WebServlet 어노테이션을 파싱하여,  서블릿과 URL 간의 매핑 정보를 로드하고 등록한다. load-on-startup 설정 값에 따라 아래와 같이 동작한다. 참고로 load-on-startup 설정 값이 없다면 디폴트로 지연로딩이다.

0 또는 양의 정수일 경우: 웹 애플리케이션 시작 시 서블릿 클래스가 로드되고 인스턴스가 생성되며, init() 메소드가 호출된다. (Eager Loading)
미설정 또는 음수일 경우: 해당 서블릿에 대한 첫 요청 시 클래스가 로드되고 인스턴스가 생성되며, init() 메소드가 호출된다. (Lazy Loading)

서블릿 라이프 사이클(출처 : https://www.oreilly.com/library/view/head-first-servlets/9780596516680/ch04s02.html)
 

초기화가 완료된 서블릿은 클라이언트 요청을 처리한 준비가 완료된 상태이며, 요청이 들어오면 service()메소드가 호출되어 요청의 HTTP 메소드(GET, POST 등)에 따라 doGet(), doPost() 메소드로 분기된다. 서블릿 컨테이너가 종료되면 destory() 메소드를 호출한다.

서블릿은 디자인 패턴의 싱글톤 패턴으로 작성된 것은 아니지만, 서블릿 컨테이너의 인스턴스를 하나만 생성하여 등록하는 방식으로 인해 싱글톤처럼 동작한다. 즉, 하나의 서블릿을 여러 스레드(여러 요청)가 공유한다는 뜻이다. 따라서 서블릿 내부에 static변수, 인스턴스 변수를 사용한다면 동시성 문제가 발생할 수 있어 주의해야한다.

[인스턴스 변수(필드)사용하는 경우]
public class MyServlet extends HttpServlet {
    private Connection connection; // 공유 자원

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse res) {
        // 여러 스레드가 동시에 이 필드에 접근 → 동시성 문제 발생 가능
        connection = getNewConnection(); 
        ...
    }
}
[지역변수를 사용하는 경우]
@Override
protected void doPost(HttpServletRequest req, HttpServletResponse res) {
    Connection connection = getNewConnection(); // 스레드마다 별도
    ...
}
 

 

서블릿 사용법
1. 서블릿 클래스는 HttpServlet을 상속 받고 public 클래스로 선언해야한다. 
2. 사용자 요청을 처리하기 위해 doGet()메서드나 doPost()메서드를 오버라이딩하여 구현해야한다.
3. doGet(), doPost()는 ServletException과 IOException예외를 던지도록 해야한다.
4. doGet(), doPost()메서드를 호출할때는 매개변수로 HttpServletReqeust, HttpServletResponse를 사용한다.

 

public class MySerlvet extends HttpServlet {  
  
    @Override  
    public void doGet(HttpRequest request, HttpResponse response) throws ServletException, IOException {  

		// 서비스 로직 작성
    }  
}
 

 

서블릿 등록과 매핑
서블릿은 클라이언트 요청 URI와 서블릿을 연결해주는 작업이 필요하다. 이 방법에는 두가지 방식이 있다.

 web.xml에 기술하는 방법
@WebServlet annotation을 사용하여 코드에 명시하는 방법
 

web.xml에서 매핑
load-on-startup은 서블릿 객체 생성 시점을 결정한다. load-on-startup이 0또는 양수일 경우 웹 애플리케이션 시작 시 서블릿 클래스가 로드되고 인스턴스가 생성되며, init() 메서드가 호출된다. 미설정 또는 음수일 경우에는 해당 서블릿에 대한 첫 요청 시 클래스가 로드되고 인스턴스가 생성되며, init() 메서드가 호출된다.

<servlet> <!-- 서블릿 등록 -->
	<servlet-name>서블릿명</serlvet-name>
	<servlet-class>패키지를 포함한 서블릿 클래스 명</servleet-class>
	<load-on-startup>1</load-on-startup> <!-- 서블릿 인스턴스 생성 시점 결정 -->
</serlvet>
<servlet-mapping> <!-- 서블릿과 요청명(요청 UR) 매핑-->
	<servlet-name>서블릿명</servlet-name>
	<url-pattern>클라이언트 요청 URL</url-pattern>
</serlvet-mapping>
 

 Annotation 매핑
여러 서블릿을 web.xml에 설정할 경우 복잡해진다는 단점이 있다. 따라서 톰캣 7버전부터는 각 서블릿에 Annotation으로 매핑하는 기능이 추가되었다.

@WebServlet("/12Servlet/AnnoMapping.do")
public class AnnoMapping extends HttpServlet {
	@Override
	protected void doGet(HttpRequest request, HttpResponse response) throws ServletException, IOException {  
	req.setAttribute("message", "@WebServlet으로 매핑");
	req.getRequestDispatcher("/12Servlet/AnnoMapping.jsp").forward(request, response);
	}
}
 

 
 
 

 
참고 자료
- 이병승, 자바 웹을 다루는 기술, 2019.01.10 길벗 140-173p

- 성낙현, Must Have 성낙현의 JSP 자바 웹 프로그래밍, 2021.11.15 골든래빗 446-476p

- 서블릿과 서블릿 컨테이너, [https://hudi.blog/servlet-and-servlet-container](https://hudi.blog/servlet-and-servlet-container/))

- stackoverflow, https://stackoverflow.com/questions/809775/what-does-the-servlet-load-on-startup-value-signify