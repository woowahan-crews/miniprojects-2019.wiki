# WebSocket
WebSocket 프로토콜은 HTTP 프로토콜과 달리 서버와 클라이언트간 양방향 통신을 지원한다. 서버에 상태 변화가 이루어졌을 때 이를 클라이언트에게 알려야하는 웹 서비스에 사용하기 좋다. 대표적으로 실시간 웹 채팅, 게임, 메시지 알림 등이 있다.

# 특징
- TCP 커넥션을 유지한다.
- 클라이언트가 서버에게 요청하듯이 서버가 클라이언트에게 요청할 수 있다.

# 원리
WebSocket 프로토콜의 HandShaking 과정은 HTTP 프로토콜위에서 작동한다. HandShaking이 성공하면 HTTP 프로토콜을 WebSocket 프로토콜로 바꾸고 이후론 WebSocket 프로토콜을 이용해 데이터를 주고받는다. 위에서 언급한대로, 서버와 클라이언트가 각각 독립적으로 상대방에게 메시지를 보낼 수 있다. (HTTP 프로토콜은 항상 클라이언트가 서버에게 먼저 요청하지만, WebSocket 프로토콜은 반대로 서버가 클라이언트에게 요청할 수도 있는 것이다.)

Transport-Layer 프로토콜은 HTTP와 마찬가지로 TCP/IP를 사용한다.

# STOMP
STOMP는 TCP나 WebSocket 처럼 양방향 통신 프로토콜 위에서 사용될 수 있는 메시징 프로토콜이다.

[스프링 WebSocket reference](https://docs.spring.io/spring-framework/docs/5.0.0.BUILD-SNAPSHOT/spring-framework-reference/html/websocket.html#websocket-stomp-overview)



