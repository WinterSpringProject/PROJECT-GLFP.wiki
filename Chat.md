## WebSocket + STOMP 

WebSocket은 하나의 URL을 통해 Connection이 맺어지고, 후에는 해당하는 Connection으로만 통신한다. 
-> 그러기 위해 HTTP 기반 Handshaking을 진행한다. 

기존 HTTP 통신은 요청-응답이 완료되면, Connection close를 해버리지만, Websocket은 Connection을 유지하고 있기 때문에 가용 Port 수만큼의 Client와 통신 가능하다.

자주 + 많은 양의 + 지연이 짧아야 하는 통신
—> Websokcet이 적합(채팅, 게임 등)

WebSocket handler 
-> 특정 endpoint(“/ws/chat”)로 handshake 완료 후 맺어진 connection을 관리한다.

### 채팅방의 구성
1. Id (UUID)
2. Name (제목)
3. sessions => Set<WebSocketSessions>
여기서 session이란, WebSocket connection이 맺어진 세션을 의미.(이 세션을 통해서 메시지를 보낼 수 있다.)

ChatRoomController 
-> /chat/rooms -> 채팅방의 목록을 확인
-> /chat/rooms/{id} -> 특정 id의 채팅방에 입장(glfp는 이걸 채택)

### ChatMessage의 구성
1. chatRoomId 
2. Writer
3. Message
4. Type

handleMessage(WebsocketSession, WebsocketMessage<?>)
==> session에서 메시지를 받았을 때 호출되는 함수

AfterConnectionEstablished(WebSocketSession) : connection이 맺어진 후 실행된다. (Greeting message 때 사용)

afterConnectionClosed(WebSocketSession, closeStatus)
==> connection이 Close된 이후에 실행된다.

채팅 text message 객체 내에 chatRoomid가 함께 들어가있기 때문에, 메시지에서 Roomid를 얻어 채팅방의 정보를 얻어온다.


STOMP를 사용하게 되면, Application에서 직접 세션을 처리하는 것이 아닌, 일종의 Proxy역할을 하게 된다.
=>규격을 갖춘 메시지를 보낼 수 있게 된다.

COMMAND (send or subscribe)
Header1 : value 1
Header2 : value2
Destination header를 사용하면 메시지를 보내거나 구독할 수 있기 때문에 PUB-SUB을 쉽게 구현할 수 있다.

Ex) - Client A
SUBSCRIBE
Destination: /subscribe/chat/room/5

Ex) - Client B
SEND
Content-type: application/json
Destination: /publish/chat

{“chatRoomId”: 5, “type” : “message”, “write”: “ClientB”}

서버에서는 Client B의 메시지를 Broker에게 전달한다.
Ex) - Server
MESSAGE
Destination: /subscribe/chat/room/5

{“chatRoomId”: 5, “type” : “message”, “write”: “ClientB”}

==> 이 과정을 통해 Client A가 Client B의 메시지를 받을 수 있게 된다.

연결지향, 양방향 통신
네트워크 비용을 감소시켜준다.

Socks -> websocket과 같이 동작하기 위한 cross-browser
(websokcet을 지원하지 않는 브라우저를 돕기 위한 라이브러리)

Security 
에러처리
아키텍처 / 스케일아웃 
라우팅 문제 
—> STOMP가 다 해결해준다.

Simple Text Oriented Message Protocol
-> 메세지큐의 동작을 프로토콜로 정의

## 메세지큐(브로커)의 개념

### 브로커를 이용해서 meessage queue에 보낼 때
1. direct로 보낼 것인지(Binding key)
2. Topic으로 보낼 것인지(Routing pattern)
3. Fanout으로 보낼 것인지(broadcasting)

### 1 : N으로 보낼 땐
@SendTo(“/topic/…”)

### 1 : 1로 보낼 땐
@SendToUser(“/queue/message”)
여기서 에러처리도 가능함.

### annotation으로 처리하기 싫을 경우?
template.convertAndSend 사용 (topic)
Template.convertAndSendToUser 사용 (queue)

## Reference
- https://rmcodestar.github.io/websocket/2019/02/11/spring-websocket/
- https://supawer0728.github.io/2018/03/30/spring-websocket/
- https://blog.naver.com/PostView.nhn?blogId=scw0531&logNo=221097188275&proxyReferer=http:%2F%2F221.163.210.133%2F (STOMP 관련 포스팅)
- https://www.youtube.com/watch?v=Ax0fDdlBev8 (spring web-socket 활용방법 소개 영상)
- https://daddyprogrammer.org/post/4691/spring-websocket-chatting-server-stomp-server/
- https://hwiveloper.dev/2019/01/10/spring-boot-stomp-websocket/

