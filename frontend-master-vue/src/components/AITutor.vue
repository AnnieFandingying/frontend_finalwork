<template>
  <div class="h-full bg-white rounded-2xl shadow-lg overflow-hidden flex flex-col">
    <!-- 头部区域 -->
    <div class="bg-gradient-to-r from-primary to-orange-400 text-white p-6 relative overflow-hidden">
      <div class="absolute inset-0 bg-black/10"></div>
      <div class="absolute top-0 right-0 w-32 h-32 bg-white/10 rounded-full transform translate-x-16 -translate-y-16"></div>
      <div class="absolute bottom-0 left-0 w-24 h-24 bg-white/5 rounded-full transform -translate-x-12 translate-y-12"></div>
      
      <div class="relative z-10">
        <div class="flex items-center gap-4 mb-4">
          <div class="w-16 h-16 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center">
            <Bot :size="32" class="text-white" />
          </div>
          <div>
            <h1 class="text-2xl font-bold">AI 学习导师</h1>
            <p class="text-white/80">你的专属前端学习伙伴</p>
          </div>
        </div>
        
        <!-- 导师状态 -->
        <div class="flex items-center gap-4">
          <div class="flex items-center gap-2">
            <div class="w-2 h-2 bg-green-400 rounded-full animate-pulse"></div>
            <span class="text-sm">在线</span>
          </div>
          <div class="text-sm">
            已帮助 <span class="font-bold">1,234+</span> 位学习者
          </div>
        </div>
      </div>
    </div>

    <!-- 主要内容区域 -->
    <div class="flex-1 p-6 overflow-hidden min-h-0">
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 h-full min-h-0">
        
        <!-- 导师侧栏 -->
        <div class="space-y-4">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-8 h-8 bg-blue-100 rounded-lg flex items-center justify-center">
              <Lightbulb :size="16" class="text-blue-600" />
            </div>
            <h3 class="font-bold text-gray-800">AI 导师助手</h3>
          </div>

          <div class="space-y-3">
            <div
              v-for="tip in mentorTips"
              :key="tip.title"
              class="p-4 border border-gray-100 rounded-xl bg-white shadow-sm"
            >
              <div class="flex items-start gap-3">
                <div class="w-10 h-10 bg-primary/10 rounded-full flex items-center justify-center">
                  <component :is="tip.icon" :size="18" class="text-primary" />
                </div>
                <div>
                  <p class="font-semibold text-gray-800">{{ tip.title }}</p>
                  <p class="text-sm text-gray-600 mt-1">{{ tip.description }}</p>
                </div>
              </div>
            </div>
          </div>

          <div class="p-5 border border-primary/20 rounded-xl bg-white shadow-sm">
            <h4 class="font-semibold text-gray-800 mb-3">热门提问</h4>
            <div class="space-y-2">
              <button
                v-for="question in hotQuestions"
                :key="question"
                @click="sendMessage(question)"
                class="w-full text-left px-3 py-2 rounded-lg border border-gray-100 hover:border-primary/30 hover:bg-primary/5 transition-colors text-sm text-gray-700"
              >
                {{ question }}
              </button>
            </div>
          </div>

          <div class="p-5 border border-primary/20 rounded-xl bg-white shadow-sm">
            <h4 class="font-semibold text-gray-800 mb-2">学习资源推荐</h4>
            <p class="text-sm text-gray-600 mb-4">
              想要系统掌握前端基础？访问我们精选的学习网站，获取最新的教程与练习素材。
            </p>
            <button
              @click="openResource(recommendedResource.url)"
              class="w-full inline-flex items-center justify-center gap-2 px-4 py-2 bg-primary text-white rounded-lg hover:bg-primary/90 transition-colors"
            >
              访问 {{ recommendedResource.title }}
            </button>
          </div>
        </div>

        <!-- 对话区域 -->
        <div class="lg:col-span-2 flex flex-col bg-gray-50 rounded-xl min-h-0">
          <!-- 对话头部 -->
          <div class="p-4 border-b border-gray-200 bg-white rounded-t-xl">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 bg-gradient-to-r from-primary to-orange-400 rounded-full flex items-center justify-center">
                <Bot :size="20" class="text-white" />
              </div>
              <div>
                <h4 class="font-semibold text-gray-800">AI 导师</h4>
                <p class="text-sm text-gray-500">随时为你答疑解惑</p>
              </div>
              <div class="ml-auto flex gap-2">
                <button 
                  @click="clearChat"
                  class="p-2 text-gray-400 hover:text-gray-600 transition-colors"
                  title="清空对话"
                >
                  <RotateCcw :size="16" />
                </button>
                <button 
                  @click="exportChat"
                  class="p-2 text-gray-400 hover:text-gray-600 transition-colors"
                  title="导出对话"
                >
                  <Download :size="16" />
                </button>
              </div>
            </div>
          </div>

          <!-- 消息列表 -->
          <div
            ref="chatContainer"
            class="flex-1 p-4 overflow-y-auto space-y-4 min-h-0"
            @scroll="handleScroll"
          >
            <!-- 欢迎消息 -->
            <div v-if="messages.length === 0" class="text-center py-8">
              <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4">
                <Sparkles :size="24" class="text-primary" />
              </div>
              <h3 class="font-semibold text-gray-800 mb-2">开始你的学习之旅</h3>
              <p class="text-gray-600 text-sm mb-4">我是你的AI学习导师，可以帮你：</p>
              <div class="grid grid-cols-2 gap-2 max-w-md mx-auto">
                <button 
                  v-for="suggestion in quickSuggestions" 
                  :key="suggestion"
                  @click="sendMessage(suggestion)"
                  class="p-2 bg-white border border-gray-200 rounded-lg text-sm hover:border-primary/30 hover:bg-primary/5 transition-all"
                >
                  {{ suggestion }}
                </button>
              </div>
            </div>

            <!-- 消息气泡 -->
            <div 
              v-for="message in messages" 
              :key="message.id"
              :class="[
                'flex',
                message.role === 'user' ? 'justify-end' : 'justify-start'
              ]"
            >
              <div 
                :class="[
                  'max-w-[80%] rounded-2xl p-4 shadow-sm space-y-3',
                  message.role === 'user' 
                    ? 'bg-primary text-white rounded-br-md' 
                    : 'bg-white border border-gray-100 rounded-bl-md'
                ]"
              >
                <div
                  class="text-sm leading-relaxed markdown-content"
                  v-html="formatMessageContent(message)"
                ></div>
                <span class="text-xs opacity-70 block">
                  {{ formatTime(message.timestamp) }}
                </span>
              </div>
            </div>

            <!-- 正在输入指示器 -->
            <div v-if="isTyping" class="flex justify-start">
              <div class="bg-white border border-gray-100 rounded-2xl rounded-bl-md p-4 shadow-sm">
                <div class="flex space-x-1">
                  <div class="w-2 h-2 bg-gray-400 rounded-full animate-bounce"></div>
                  <div class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 0.1s"></div>
                  <div class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 0.2s"></div>
                </div>
              </div>
            </div>
          </div>

          <button
            v-if="showScrollToBottom"
            @click="scrollToBottom(true)"
            class="self-end mb-3 mr-6 px-3 py-2 bg-primary text-white rounded-full shadow transition hover:bg-primary/90"
          >
            <span class="flex items-center gap-2 text-sm">
              <ArrowDown :size="16" />
              查看最新
            </span>
          </button>

          <!-- 输入区域 -->
          <div class="p-4 bg-white border-t border-gray-200 rounded-b-xl">
            <div class="flex gap-3">
              <div class="flex-1 relative">
                <input
                  v-model="currentMessage"
                  @keypress.enter="sendCurrentMessage"
                  placeholder="询问任何前端学习问题..."
                  class="w-full px-4 py-3 border border-gray-200 rounded-xl focus:ring-2 focus:ring-primary/20 focus:border-primary outline-none transition-all"
                  :disabled="isTyping"
                />
                <button
                  v-if="currentMessage.trim()"
                  @click="sendCurrentMessage"
                  :disabled="isTyping"
                  class="absolute right-2 top-1/2 transform -translate-y-1/2 p-2 text-primary hover:bg-primary/10 rounded-lg transition-colors disabled:opacity-50"
                >
                  <Send :size="16" />
                </button>
              </div>
            </div>
            <div class="flex items-center justify-between mt-2 text-xs text-gray-500">
              <span>按 Enter 发送消息</span>
              <div class="flex items-center gap-4">
                <span>已对话 {{ messages.length }} 轮</span>
                <div class="flex items-center gap-1">
                  <div class="w-2 h-2 bg-green-400 rounded-full"></div>
                  <span>AI 就绪</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, nextTick, onMounted, onBeforeUnmount, watch } from 'vue';
import { Bot, Sparkles, Send, RotateCcw, Download, ArrowDown, Lightbulb, MessageSquare, Target } from 'lucide-vue-next';
import { initializeChat, sendMessageStream } from '../services/geminiService';

interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
}

// 响应式数据
const messages = ref<Message[]>([]);
const currentMessage = ref('');
const isTyping = ref(false);
const chatContainer = ref<HTMLDivElement | null>(null);
const shouldAutoScroll = ref(true);
const showScrollToBottom = ref(false);
let previousBodyOverflow = '';

// 导师侧栏数据
const mentorTips = [
  {
    title: '明确学习目标',
    description: '告诉导师你正在攻克的知识点或项目情境，回答会更聚焦。',
    icon: Lightbulb
  },
  {
    title: '善用上下文',
    description: '引用过往对话或贴上代码片段，让 AI 更好理解你的问题。',
    icon: MessageSquare
  },
  {
    title: '拆解复杂任务',
    description: '把难题拆成几个小问题，逐步向导师提问，效率更高。',
    icon: Target
  }
];

const hotQuestions = [
  '如何规划三周内掌握 Vue3 的学习路径？',
  '请帮我讲讲 Flex 布局和 Grid 的核心区别。',
  '给我一个适合初学者的前端项目练手方案。',
  '遇到组件通信问题时该如何定位？'
];

// 快速建议
const quickSuggestions = ref([
  '我想学习 Vue.js',
  '如何提高 JavaScript 技能',
  '前端项目实战建议',
  '职业发展规划'
]);

const recommendedResource = {
  title: 'MDN Web Docs',
  url: 'https://developer.mozilla.org/zh-CN/docs/Web'
};

const systemInstruction = [
  '你是一位前端基础知识导师，请围绕 HTML、CSS、JavaScript 等核心概念提供循序渐进的指导。必须按照以下格式返回内容：',
  '主题：<一句话概括主题>',
  '',
  '知识点概述：<2-3 句话解释核心知识点，使用完整句子，不使用任何列表符号或特殊标记，不要使用 Markdown 标题>',
  '',
  '分步指导：<2-3 句话描述学习步骤，用自然语言，在句子之间加入换行，不使用项目符号、数字编号或 #、-、* 等符号>',
  '',
  '代码示例：<如需展示代码，请紧跟一段使用三反引号包裹的代码块，并写明语言；若无代码，请直接写“暂无示例”>',
  '',
  '延伸建议：<给出后续学习建议，使用自然语言，避免任何列表符号或 Markdown 标题符号>',
  '',
  '不要输出其他多余符号或 Markdown 控制字符，除非用于包裹代码。全部回答使用中文，并保持语气友好专业。'
].join('\n');

// 方法
const sendMessage = async (rawContent: string) => {
  const content = rawContent.trim();
  if (!content || isTyping.value) return;

  shouldAutoScroll.value = true;

  const userMessage: Message = {
    id: Date.now().toString(),
    role: 'user',
    content,
    timestamp: new Date()
  };

  messages.value.push(userMessage);
  currentMessage.value = '';

  await nextTick();
  scrollToBottom();

  isTyping.value = true;

  const history = messages.value.slice(-6).map(message => ({
    role: message.role === 'user' ? 'user' : 'assistant',
    content: message.content
  }));

  const assistantMessage: Message = {
    id: (Date.now() + 1).toString(),
    role: 'assistant',
    content: 'AI 正在思考...请稍候',
    timestamp: new Date()
  };

  messages.value.push(assistantMessage);

  await nextTick();
  scrollToBottom(true);

  try {
    let hasChunk = false;

    const stream = sendMessageStream(content, history);

    for await (const chunk of stream) {
      if (!chunk || !chunk.trim()) {
        continue;
      }

      if (!hasChunk) {
        hasChunk = true;
        isTyping.value = false;
        assistantMessage.content = '';
      }

      assistantMessage.content += chunk;
      assistantMessage.timestamp = new Date();
      messages.value = [...messages.value];

      await nextTick();
      scrollToBottom();
    }

    if (!hasChunk) {
      assistantMessage.content = assistantMessage.content || 'AI 暂时没有回复，请稍后再试。';
    }
  } catch (error) {
    console.error('Gemini chat error:', error);
    assistantMessage.content = '抱歉，调用 AI 服务失败，请稍后再试。';
  } finally {
    isTyping.value = false;
    nextTick(() => scrollToBottom());
  }
};

const sendCurrentMessage = async () => {
  await sendMessage(currentMessage.value);
};

const openResource = (url: string) => {
  if (!url) return;
  window.open(url, '_blank', 'noopener');
};

const clearChat = async () => {
  messages.value = [];
  currentMessage.value = '';
  isTyping.value = false;
  shouldAutoScroll.value = true;
  await initializeChat(systemInstruction);
};

const exportChat = () => {
  const chatData = {
    timestamp: new Date().toISOString(),
    messages: messages.value
  };
  
  const blob = new Blob([JSON.stringify(chatData, null, 2)], { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'ai-tutor-chat.json';
  a.click();
  URL.revokeObjectURL(url);
};

const formatTime = (date: Date): string => {
  return date.toLocaleTimeString('zh-CN', { 
    hour: '2-digit', 
    minute: '2-digit' 
  });
};

const escapeHtml = (text: string): string =>
  text
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');

const normalizeFences = (input: string): string =>
  input.replace(/```([A-Za-z0-9+#.-]*)/g, '\n```$1\n');

const formatInlineMarkdown = (text: string): string => {
  const escaped = escapeHtml(text);
  return escaped
    .replace(/(^|\s)#{1,6}(?=\s)/g, '$1')
    .replace(/\*\*([^*]+)\*\*/g, '<strong>$1</strong>')
    .replace(/\*([^*]+)\*/g, '<em>$1</em>')
    .replace(/`([^`]+)`/g, '<code>$1</code>');
};

const renderMarkdown = (text: string): string => {
  const lines = normalizeFences(text).split(/\r?\n/);
  const htmlParts: string[] = [];
  let inTable = false;
  const tableRows: string[][] = [];
  let inCodeBlock = false;
  let codeLanguage = '';
  const codeLines: string[] = [];

  const flushTable = () => {
    if (!inTable || !tableRows.length) {
      tableRows.length = 0;
      inTable = false;
      return;
    }

    const [header, ...body] = tableRows;
    const tableHtml: string[] = ['<div class="markdown-table-wrapper"><table class="markdown-table">'];
    tableHtml.push('<thead><tr>');
    header.forEach(cell => {
      tableHtml.push(`<th>${formatInlineMarkdown(cell)}</th>`);
    });
    tableHtml.push('</tr></thead>');

    if (body.length) {
      tableHtml.push('<tbody>');
      body.forEach(row => {
        tableHtml.push('<tr>');
        row.forEach(cell => {
          tableHtml.push(`<td>${formatInlineMarkdown(cell)}</td>`);
        });
        tableHtml.push('</tr>');
      });
      tableHtml.push('</tbody>');
    }

    tableHtml.push('</table></div>');
    htmlParts.push(tableHtml.join(''));
    tableRows.length = 0;
    inTable = false;
  };

  const flushCodeBlock = () => {
    if (!inCodeBlock) return;
    const codeContent = codeLines.join('\n');
    const escaped = escapeHtml(codeContent);
    const safeLanguage = codeLanguage.replace(/[^a-zA-Z0-9+#.-]/g, '').toLowerCase();
    const languageClass = safeLanguage ? ` class="language-${safeLanguage}"` : '';
    htmlParts.push(`<pre><code${languageClass}>${escaped}</code></pre>`);
    codeLines.length = 0;
    codeLanguage = '';
    inCodeBlock = false;
  };

  for (const rawLine of lines) {
    const fenceMatch = rawLine.match(/^```\s*(.*)$/);
    if (fenceMatch) {
      if (inCodeBlock) {
        flushCodeBlock();
      } else {
        flushTable();
        inCodeBlock = true;
        codeLanguage = fenceMatch[1].trim();
      }
      continue;
    }

    if (inCodeBlock) {
      codeLines.push(rawLine);
      continue;
    }

    const line = rawLine.trim();

    if (!line) {
      flushTable();
      htmlParts.push('<br />');
      continue;
    }

    if (/^\|.+\|$/.test(line)) {
      if (!inTable) {
        flushTable();
        inTable = true;
      }

      const cells = line
        .split('|')
        .slice(1, -1)
        .map(cell => cell.trim())
        .filter(cell => cell.length > 0);

      if (cells.length) {
        tableRows.push(cells);
      }
      continue;
    }

    if (inTable && /^\|?\s*[-:]+\s*(\|\s*[-:]+\s*)+\|?$/.test(line)) {
      continue;
    }

    if (inTable) {
      flushTable();
    }

    const headingMatch = line.match(/^#{1,6}\s*(.*)$/);
    if (headingMatch) {
      const headingText = headingMatch[1].trim();
      if (headingText) {
        htmlParts.push(`<p>${formatInlineMarkdown(headingText)}</p>`);
      }
      continue;
    }

    const bulletMatch = line.match(/^[-•]\s+(.*)$/);
    if (bulletMatch) {
      htmlParts.push(`<p>${formatInlineMarkdown(bulletMatch[1])}</p>`);
      continue;
    }

    const orderedMatch = line.match(/^\d+\.\s+(.*)$/);
    if (orderedMatch) {
      htmlParts.push(`<p>${formatInlineMarkdown(orderedMatch[1])}</p>`);
      continue;
    }

    htmlParts.push(`<p>${formatInlineMarkdown(line)}</p>`);
  }

  flushCodeBlock();
  flushTable();
  return htmlParts.join('');
};

const renderPlainText = (text: string): string => {
  const lines = normalizeFences(text).split(/\r?\n/);
  const htmlParts: string[] = [];
  let inCodeBlock = false;
  let codeLanguage = '';
  const codeLines: string[] = [];

  const flushCodeBlock = () => {
    if (!inCodeBlock) return;
    const codeContent = codeLines.join('\n');
    const escaped = escapeHtml(codeContent);
    const safeLanguage = codeLanguage.replace(/[^a-zA-Z0-9+#.-]/g, '').toLowerCase();
    const languageClass = safeLanguage ? ` class="language-${safeLanguage}"` : '';
    htmlParts.push(`<pre><code${languageClass}>${escaped}</code></pre>`);
    codeLines.length = 0;
    codeLanguage = '';
    inCodeBlock = false;
  };

  for (const rawLine of lines) {
    const fenceMatch = rawLine.match(/^```\s*(.*)$/);
    if (fenceMatch) {
      if (inCodeBlock) {
        flushCodeBlock();
      } else {
        inCodeBlock = true;
        codeLanguage = fenceMatch[1].trim();
      }
      continue;
    }

    if (inCodeBlock) {
      codeLines.push(rawLine);
      continue;
    }

    const trimmed = rawLine.trim();
    if (!trimmed) {
      htmlParts.push('<br />');
      continue;
    }

    const inlineProcessed = escapeHtml(trimmed).replace(/`([^`]+)`/g, (_match, code) => `<code>${escapeHtml(code)}</code>`);
    htmlParts.push(`<p>${inlineProcessed}</p>`);
  }

  flushCodeBlock();
  return htmlParts.join('');
};

const formatMessageContent = (message: Message): string =>
  message.role === 'assistant'
    ? renderMarkdown(message.content)
    : renderPlainText(message.content);

const scrollToBottom = (force = false) => {
  if (!chatContainer.value) return;

  if (force || shouldAutoScroll.value) {
    chatContainer.value.scrollTo({
      top: chatContainer.value.scrollHeight,
      behavior: 'smooth'
    });
    shouldAutoScroll.value = true;
    showScrollToBottom.value = false;
  }
};

const handleScroll = () => {
  if (!chatContainer.value) return;

  const el = chatContainer.value;
  const distanceFromBottom = el.scrollHeight - el.scrollTop - el.clientHeight;
  // Allow small threshold so slight offset doesn't disable自动滚动
  shouldAutoScroll.value = distanceFromBottom < 200;
  showScrollToBottom.value = !shouldAutoScroll.value;
};

onMounted(async () => {
  if (typeof document !== 'undefined') {
    previousBodyOverflow = document.body.style.overflow;
    document.body.style.overflow = 'hidden';
  }

  try {
    await initializeChat(systemInstruction);
  } catch (error) {
    console.error('初始化 AI 聊天失败:', error);
  }
});

onBeforeUnmount(() => {
  if (typeof document !== 'undefined') {
    document.body.style.overflow = previousBodyOverflow;
  }
});

watch(
  () => messages.value.length,
  () => {
    nextTick(() => scrollToBottom(true));
  }
);

watch(isTyping, (typing: boolean) => {
  if (!typing) {
    nextTick(() => scrollToBottom(true));
  }
});
</script>

<style scoped>
.markdown-heading {
  font-weight: 600;
  margin: 0.25rem 0;
  color: #111827;
}

.markdown-heading.level-1 {
  font-size: 1rem;
}

.markdown-heading.level-2 {
  font-size: 0.95rem;
}

.markdown-heading.level-3,
.markdown-heading.level-4,
.markdown-heading.level-5,
.markdown-heading.level-6 {
  font-size: 0.9rem;
}

.markdown-content :deep(hr) {
  border: none;
  border-top: 1px solid #e5e7eb;
  margin: 0.5rem 0;
}

.markdown-table-wrapper {
  overflow-x: auto;
}

.markdown-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
  color: #374151;
}

.markdown-table th,
.markdown-table td {
  border: 1px solid #e5e7eb;
  padding: 0.5rem 0.75rem;
  text-align: left;
}

.markdown-table thead {
  background-color: #f9fafb;
  font-weight: 600;
}

.markdown-content :deep(p) {
  margin: 0.25rem 0;
}

.markdown-content :deep(pre) {
  background: #111827;
  color: #f9fafb;
  padding: 0.75rem;
  border-radius: 0.75rem;
  overflow-x: auto;
  font-size: 0.85rem;
  line-height: 1.5;
}

.markdown-content :deep(code) {
  font-family: 'Fira Code', 'JetBrains Mono', Consolas, 'Courier New', monospace;
  background: rgba(59, 130, 246, 0.1);
  color: #1f2937;
  padding: 0.1rem 0.3rem;
  border-radius: 0.35rem;
}

.markdown-content :deep(pre code) {
  background: none;
  padding: 0;
  color: inherit;
}
</style>