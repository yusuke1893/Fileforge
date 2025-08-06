<script>
  import { onMount } from 'svelte';

  let messages = [
    { id: 1, type: 'ai', content: 'こんにちは！ファイル管理のお手伝いをします。何かお困りのことはありますか？' }
  ];
  let inputMessage = '';

  function sendMessage() {
    if (!inputMessage.trim()) return;
    
    messages = [...messages, { 
      id: Date.now(), 
      type: 'user', 
      content: inputMessage 
    }];
    
    // AIの返答をシミュレート
    setTimeout(() => {
      messages = [...messages, { 
        id: Date.now() + 1, 
        type: 'ai', 
        content: 'ファイル操作機能は現在開発中です。もう少しお待ちください！' 
      }];
    }, 1000);
    
    inputMessage = '';
  }

  function handleKeyPress(event) {
    if (event.key === 'Enter') {
      sendMessage();
    }
  }
</script>

<main class="h-screen bg-gray-50 flex flex-col">
  <!-- ヘッダー -->
  <header class="bg-white shadow-sm border-b px-6 py-4">
    <h1 class="text-xl font-semibold text-gray-800">File Manager AI</h1>
  </header>

  <!-- チャットエリア -->
  <div class="flex-1 overflow-y-auto p-6 space-y-4">
    {#each messages as message}
      <div class="flex {message.type === 'user' ? 'justify-end' : 'justify-start'}">
        <div class="max-w-xs lg:max-w-md px-4 py-2 rounded-lg {
          message.type === 'user' 
            ? 'bg-blue-500 text-white' 
            : 'bg-white text-gray-800 shadow-sm border'
        }">
          {message.content}
        </div>
      </div>
    {/each}
  </div>

  <!-- 入力エリア -->
  <div class="bg-white border-t px-6 py-4">
    <div class="flex space-x-4">
      <input
        bind:value={inputMessage}
        on:keypress={handleKeyPress}
        placeholder="ファイル操作について聞いてください..."
        class="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
      />
      <button
        on:click={sendMessage}
        class="px-6 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500"
      >
        送信
      </button>
    </div>
  </div>
</main>