> 

## 순수 웹소켓 실습

<details>
<summary>자동 스크롤 구현 정리</summary>

###  자동 스크롤

#### 00. 스크롤 대상 DOM 을 ref 로 잡기

```
<div class="chat-box" ref="chatBoxRef">…</div>
```
01. 메시지 렌더링 후 스크롤 이동
- 새 메시지 추가 후 DOM이 다시 그려지면 => 높이가 늘어남
- 따라서 바로 스크롤을 내리면, 아직 DOM이 업데이트 되기 전이라 실패할 수 있다.
- 그래서 **nextTick() 를 사용해 DOM 업데이트가 끝난 후에 스크롤 값을 세팅해야 한다.**

```
import { nextTick } from 'vue'

const scrollToBottom = async () => {
  await nextTick()                    // DOM 업데이트(렌더) 완료 대기
  const el = chatBoxRef.value
  if (el) el.scrollTop = el.scrollHeight
}
```

#### 02. 스크롤 호출 타이밍
- 메시지를 받을 때 : onmessage에서 messages.value.push(data)한 직후 scrollBottom() 을 호출
- 메시지를 보낼 때: 서버가 에코해주지 않으면, 보낸 즉시 message.value.push(msg) 하고, scrollToBottom() 호출
```
ws.value.onmessage = (event) => {
  messages.value.push(String(event.data))
  scrollToBottom()
}

const sendMessage = () => {
  const msg = newMessage.value.trim()
  if (!msg) return
  if (ws.value && ws.value.readyState === WebSocket.OPEN) {
    ws.value.send(msg)
    messages.value.push(msg)          // 내가 보낸 것도 리스트에 즉시 반영
    newMessage.value = ''
    scrollToBottom()
  }
}
```

#### 03. css
- 컨테이너가 실제로 스크롤이 생기도록 고정 높이와 오버플로우가 있어야 한다.
```
.chat-box {
  height: 300px;
  overflow-y: auto;
  border: 1px solid #DDD;
  margin-bottom: 10px;
  /* 선택: 스크롤 계산 안정화 */
  padding: 8px;
  box-sizing: border-box;
}
```

#### 04. watch
- watch 로 메시지 배열이 변할 때마다 자동 스크롤 
```
watch(messages, () => {
  scrollToBottom()
})
```
</details>

