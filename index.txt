<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AI 설명문 작성 멘토</title>
  <style>
    body {
      font-family: 'Malgun Gothic', sans-serif;
      background-color: #f0f4f8;
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .chat-container {
      width: 100%;
      max-width: 500px;
      height: 90vh;
      background-color: #ffffff;
      border-radius: 15px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }
    .chat-header {
      background-color: #4a90e2;
      color: white;
      padding: 15px;
      text-align: center;
      font-size: 1.2rem;
      font-weight: bold;
    }
    .chat-messages {
      flex: 1;
      padding: 15px;
      overflow-y: auto;
      background-color: #f7f9fc;
    }
    .message {
      margin-bottom: 15px;
      max-width: 80%;
      padding: 10px 14px;
      border-radius: 12px;
      font-size: 0.95rem;
      line-height: 1.5;
      word-break: break-word;
    }
    .message.user {
      background-color: #4a90e2;
      color: white;
      margin-left: auto;
      border-bottom-right-radius: 2px;
    }
    .message.model {
      background-color: #e1e7f0;
      color: #333;
      margin-right: auto;
      border-bottom-left-radius: 2px;
    }
    .chat-input-area {
      display: flex;
      padding: 10px;
      background-color: white;
      border-top: 1px solid #ddd;
    }
    .chat-input {
      flex: 1;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 20px;
      outline: none;
      font-size: 0.95rem;
    }
    .chat-submit {
      background-color: #4a90e2;
      color: white;
      border: none;
      padding: 0 15px;
      margin-left: 8px;
      border-radius: 20px;
      cursor: pointer;
      font-weight: bold;
    }
    .chat-submit:disabled {
      background-color: #ccc;
    }
    .loading {
      text-align: left;
      color: #888;
      font-style: italic;
      margin-bottom: 15px;
    }
  </style>
</head>
<body>

<div class="chat-container">
  <div class="chat-header">📝 AI 설명문 글쓰기 멘토</div>
  <div class="chat-messages" id="chatMessages"></div>
  <div class="chat-input-area">
    <input type="text" id="chatInput" class="chat-input" placeholder="메시지를 입력하세요..." onkeypress="handleKeyPress(event)">
    <button id="chatSubmit" class="chat-submit" onclick="sendMessage()">전송</button>
  </div>
</div>

<script>
  let chatHistory = [];

  window.onload = function() {
    appendLoading();
    google.script.run
      .withSuccessHandler(function(response) {
        removeLoading();
        appendMessage('model', response);
        chatHistory.push({ role: 'model', text: response });
      })
      .withFailureHandler(function(err) {
        removeLoading();
        appendMessage('model', "안녕! 대화를 시작하려는데 연결이 잠깐 안 됐어. 새로고침을 해볼래?");
      })
      .getGeminiResponse([{ role: 'user', text: '안녕! 첫 인사를 건네줘.' }]);
  };

  function handleKeyPress(e) {
    if (e.key === 'Enter') {
      sendMessage();
    }
  }

  function sendMessage() {
    const inputEl = document.getElementById('chatInput');
    const submitBtn = document.getElementById('chatSubmit');
    const text = inputEl.value.trim();
    
    if (!text) return;

    appendMessage('user', text);
    chatHistory.push({ role: 'user', text: text });
    inputEl.value = '';
    
    inputEl.disabled = true;
    submitBtn.disabled = true;
    appendLoading();

    google.script.run
      .withSuccessHandler(function(response) {
        removeLoading();
        appendMessage('model', response);
        chatHistory.push({ role: 'model', text: response });
        
        inputEl.disabled = false;
        submitBtn.disabled = false;
        inputEl.focus();
      })
      .withFailureHandler(function(err) {
        removeLoading();
        appendMessage('model', "앗, 미안해! 대답하는 중에 오류가 났어. 다시 한번 말해줄래?");
        inputEl.disabled = false;
        submitBtn.disabled = false;
      })
      .getGeminiResponse(chatHistory);
  }

  function appendMessage(role, text) {
    const chatMessages = document.getElementById('chatMessages');
    const msgDiv = document.createElement('div');
    msgDiv.classList.add('message', role);
    msgDiv.innerHTML = text.replace(/\n/g, '<br>');
    chatMessages.appendChild(msgDiv);
    chatMessages.scrollTop = chatMessages.scrollHeight;
  }

  function appendLoading() {
    const chatMessages = document.getElementById('chatMessages');
    const loadingDiv = document.createElement('div');
    loadingDiv.id = 'loadingStatus';
    loadingDiv.classList.add('loading');
    loadingDiv.innerText = "AI 멘토가 생각하고 있어요...💭";
    chatMessages.appendChild(loadingDiv);
    chatMessages.scrollTop = chatMessages.scrollHeight;
  }

  function removeLoading() {
    const loadingDiv = document.getElementById('loadingStatus');
    if (loadingDiv) {
      loadingDiv.remove();
    }
  }
</script>

</body>
</html>