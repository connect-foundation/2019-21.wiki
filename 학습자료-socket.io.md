### socket.io 학습자료

- [socket.io 설명 및 예제코드](https://poiemaweb.com/nodejs-socketio)
- [socket.io란?](https://nesoy.github.io/articles/2017-04/Socket.io)

##### react 에서 사용해보기 ( simple Broad Cast 구현)

- client 와 server 에 socket.io 설치

```
yarn add socket.io
```

- server 의 app.js 에 upgrade 코드 추가
```
import io from "socket.io";
const socketServer = io(httpServer);
```

- socket.Io 를 listen 하는 서버 생성

```javascript
<app.js>
  
const httpServer = http.createServer(app).listen(3000, () => {
  console.log(`start server at 3000 with ${process.env.NODE_ENV} mode`);
});
const socketServer = io(httpServer);
socketServer.on("connection", socket => {
  console.log("소켓 IO 연결"); 
});

```

- client 에는 socket 연결을 하는 코드 작성

```javascript
import io from "socket.io-client";
const socketClient = io("http://127.0.0.1:3000");
socketClient.on("connect", () => { console.log("connection server"); });
```

- `terminal`에 `소켓IO 연결` 이 출력되면 연결 성공

  

#### borad cast 연습 시나리오

- `3` 개의 클라이언트(브라우저) 가 동시에 한 서버에 접속했을 때,  한 클라이언트에서 `emit`  버튼을 
  클릭하면 나머지 `2` 개의 브라우저의 `console` 에 메세지가 출력되도록 하는 예제를 작성.

  

- client 에서 `emit` 을 사용하여 서버에 요청하는 버튼을 만든다

```jsx
<button onClick={()=>socketClient.emit("EMIT",{ data: "EMIT from client" })}>
  emit
</button>
```



- server 는 한 클라이언트가 `EMIT` 이라는 이벤트를 쏘면 나머지 두 클라이언트에게 `EMIT RES` 라는 응답 이벤트를 보낸다. 

```javascript
const socketServer = io(httpServer);
socketServer.on("connection", socket => {
  console.log("소켓 IO 연결"); 
  socket.on("EMIT", req =>{
    // 여기서 socket.broadcast.emit 은 emit 버튼을 누른 클라이언트를 제외한 다른 모든 클라이언트에게
    // 응답을 보내는 역할을 한다
    socket.broadcast.emit("EMIT RES", {data:"Emit res from server"});
    //만일 버튼을 누른 클라이언트에게도 응답을 보내고 싶다면 socketServer 객체를 사용하면 된다. 
    // socketServer.emit("EMIT RES", {data:"Emit res from server"});
  });
});
```

- client 는 `EMIT RES` 라는 이벤트를 모르기때문에 해당 이벤트가 왔을때 처리하는 코드를 작성해준다.

```javascript
socketClient.on("EMIT RES", req => { console.log(req); });
```

해당 연습 시나리오의 결과로, `emit` 버튼을 누르지 않은 다른 두 클라이언트의 콘솔에 `Emit res from server`가 출력되게 된다.



#### name space 연습 시나리오

- socket.io 는 서로 다른 path 에 따라 새로운 socket을 지정해 줄 수 있다. `localhost/nameSpace` 라는 경로로 listen 하는 소켓을 만들고 `client`로 접속해본다.



- server 는 기존에  만들었던 socket 객체를 확장하여 새로운 경로에 대한 socket 을 만들 수 있다 

```javascript
const nameSpaceServer = socketServer.of("/nameSpace");
nameSpaceServer.on('connect', function(socket) {
console.log('네임스페이스 접속');
});
```

- client 는 기존과 같은 방법으로 새로운 path 에 접속할 수 있다.

```javascript
const socketClientCustom = io("http://127.0.0.1:3000/nameSpace");
socketClientCustom.on("connect", () => { 
  console.log("namespace server"); 
});
```



#### Room 연습 시나리오

- 모든 nameSpace 는 그 안에서 임의의 채널인 Room 을 지정할 수 있다. 이를 통해 서로 다른 `3`  개의 브라우저가 같은 Room 에 접속해 같은 데이터를 전달받는 예제를 작성해 본다.

- server 는 nameSpace 에서 room 을 하나 만든다.

```javascript
const nameSpaceServer = socketServer.of("/nameSpace");
nameSpaceServer.on('connect', function(socket) {
  console.log('네임스페이스 접속');
  socket.on("ROOM", req =>{
    // client 에서 받은 data에 있는 room id를 받아옴
    const room = socket.room = req.data;
    // 해당 id Room 에 들어감
    socket.join(room);
    // room 에 있는 모든 client 에게 메세지 전송
    nameSpaceServer.to(room).emit('room_msg',"this is room msg");
    //이제 최초 room 버튼을 눌러 room 에 입장한 이후에는 다른 client가 room 버튼을
    //누를때 마다 그 방에 있는 모든 client의 콘솔이 출력된다.
  });
});
```



- client 는 해당 room 에 접속하여, 다른 client 가 버튼을 누를때마다 broadcast 받을 수 있다.

```jsx
const socketClientCustom = io("http://127.0.0.1:3000/nameSpace");
socketClientCustom.on("connect", () => { console.log("namespace server"); });
socketClientCustom.on("room_msg", req => { console.log(req); });

//... 리액트 컴포넌트
<button onClick={()=>socketClientCustom.emit("ROOM",{ data: 1 })}>
  room
</button>
//... 리액트 컴포넌트 
```


