<template>
  <div id="app">
    <!-- 顶部导航栏 -->
    <header class="navbar">
      <div class="navbar-content">
        <a href="#" class="logo" @click.prevent="goHome">MyBlog</a>
        <nav class="nav-links">
          <a href="#" :class="{ active: currentView === 'home' }" @click.prevent="goHome">首页</a>
          <a href="#" :class="{ active: currentView === 'about' }" @click.prevent="currentView = 'about'">关于</a>
        </nav>
      </div>
    </header>

    <!-- 主内容区 -->
    <main class="main-content" :class="{ 'has-toc': currentView === 'article' && tocList.length }">
      <!-- 首页视图 -->
      <div v-if="currentView === 'home'" class="article-list">
        <h1 class="page-title">最新文章</h1>

        <!-- 置顶文章 -->
        <div v-if="topArticle" class="top-article" @click="viewArticle(topArticle.id)">
          <span class="top-badge">置顶</span>
          <div class="article-meta">{{ topArticle.date }} · {{ topArticle.category }} · {{ topArticle.views }} 阅读</div>
          <h2 class="article-title">{{ topArticle.title }}</h2>
          <p class="article-excerpt">{{ topArticle.excerpt }}</p>
        </div>

        <!-- 热门推荐 -->
        <div class="section-header">
          <h2 class="section-title">热门推荐</h2>
        </div>
        <div class="hot-articles">
          <div v-for="article in hotArticles" :key="article.id" class="hot-article-card" @click="viewArticle(article.id)">
            <div class="hot-article-title">{{ article.title }}</div>
            <div class="hot-article-views">{{ article.views }} 阅读</div>
          </div>
        </div>

        <!-- 文章列表（分页） -->
        <div class="section-header">
          <h2 class="section-title">全部文章</h2>
        </div>
        <div class="articles">
          <article v-for="article in paginatedArticles" :key="article.id" class="article-card" @click="viewArticle(article.id)">
            <div class="article-meta">{{ article.date }} · {{ article.category }} · {{ article.views }} 阅读</div>
            <h3 class="article-title">{{ article.title }}</h3>
            <p class="article-excerpt">{{ article.excerpt }}</p>
          </article>
        </div>

        <!-- 分页 -->
        <div v-if="totalPages > 1" class="pagination">
          <button class="page-btn" :disabled="currentPage === 1" @click="currentPage--">上一页</button>
          <span class="page-info">{{ currentPage }} / {{ totalPages }}</span>
          <button class="page-btn" :disabled="currentPage === totalPages" @click="currentPage++">下一页</button>
        </div>
      </div>

      <!-- 文章详情视图 -->
      <div v-else-if="currentView === 'article'" class="article-detail">
        <button class="back-btn" @click="goHome">← 返回</button>
        <article v-if="currentArticle" class="article-container">
          <div class="article-header">
            <div class="article-meta">{{ currentArticle.date }} · {{ currentArticle.category }} · {{ currentArticle.views }} 阅读</div>
            <h1 class="detail-title">{{ currentArticle.title }}</h1>
          </div>
          <div class="article-content" v-html="currentArticle.htmlContent"></div>

          <!-- 上下篇导航 -->
          <div class="article-nav">
            <a v-if="prevArticle" class="nav-link prev" @click="viewArticle(prevArticle.id)">
              <span class="nav-label">← 上一篇</span>
              <span class="nav-title">{{ prevArticle.title }}</span>
            </a>
            <a v-if="nextArticle" class="nav-link next" @click="viewArticle(nextArticle.id)">
              <span class="nav-label">下一篇 →</span>
              <span class="nav-title">{{ nextArticle.title }}</span>
            </a>
          </div>
        </article>

        <!-- 侧边目录 -->
        <aside v-if="tocList.length" class="toc-sidebar">
          <div class="toc-title">目录</div>
          <nav class="toc-nav">
            <a v-for="item in tocList" :key="item.id" :href="'#' + item.id"
               :class="['toc-item', { active: activeToc === item.id }]"
               :style="{ paddingLeft: (item.level - 1) * 12 + 12 + 'px' }"
               @click.prevent="scrollToHeading(item.id)">
              {{ item.text }}
            </a>
          </nav>
        </aside>
      </div>

      <!-- 关于页面 -->
      <div v-else-if="currentView === 'about'" class="about-page">
        <h1 class="page-title">关于</h1>
        <div class="about-content">
          <p>你好！我是一名热爱技术的前端开发者。</p>
          <p>这个博客用于记录学习和技术分享。</p>
        </div>
      </div>
    </main>

    <!-- 底部版权栏 -->
    <footer class="footer">
      <p>© 2026 MyBlog. All rights reserved.</p>
    </footer>
  </div>
</template>

<script>
/**
 * App 根组件 - 博客主页面
 *
 * @component App
 */
import { ref, computed, watch, nextTick, onMounted, onUnmounted } from 'vue'
import hljs from 'highlight.js'

// 模拟文章数据
const articlesData = [
  {
    id: 1,
    title: 'Vue3 Composition API 入门指南',
    date: '2026-04-20',
    category: '前端',
    views: 1520,
    isTop: true,
    excerpt: 'Vue3 引入了 Composition API，这是一个全新的逻辑复用方式，让代码组织更加清晰。',
    content: 'Vue3 引入了 Composition API，这是一个全新的逻辑复用方式。通过 setup 函数，我们可以更好地组织代码逻辑。',
    htmlContent: `
      <p>Vue3 引入了 Composition API，这是一个全新的逻辑复用方式。通过 <code>setup</code> 函数，我们可以更好地组织代码逻辑。本文将介绍如何使用 <code>ref</code>、<code>reactive</code>、<code>computed</code> 等响应式 API，帮助你快速上手 Vue3。</p>

      <h2 id="h-ref">响应式 ref</h2>
      <p><code>ref</code> 用于包装基本类型数据：</p>
      <pre><code class="language-javascript">import { ref } from 'vue'

const count = ref(0)
console.log(count.value) // 0

count.value++
console.log(count.value) // 1</code></pre>

      <h2 id="h-reactive">reactive</h2>
      <p><code>reactive</code> 用于创建响应式对象：</p>
      <pre><code class="language-javascript">import { reactive } from 'vue'

const state = reactive({
  count: 0,
  name: 'Vue3'
})</code></pre>

      <h2 id="h-computed">computed 计算属性</h2>
      <p>使用 <code>computed</code> 创建计算属性：</p>
      <pre><code class="language-javascript">import { ref, computed } from 'vue'

const firstName = ref('John')
const lastName = ref('Doe')

const fullName = computed(() => {
  return firstName.value + ' ' + lastName.value
})</code></pre>

      <h2 id="h-watch">watch 监听器</h2>
      <p>监听响应式数据的变化：</p>
      <pre><code class="language-javascript">import { ref, watch } from 'vue'

const count = ref(0)

watch(count, (newValue, oldValue) => {
  console.log(\`count changed from \${oldValue} to \${newValue}\`)
})</code></pre>

      <p>通过本文的介绍，你应该对 Vue3 Composition API 有了初步了解。多多练习，就能熟练运用了。</p>
    `
  },
  {
    id: 2,
    title: 'Vite 构建工具使用教程',
    date: '2026-04-18',
    category: '工具',
    views: 890,
    isTop: false,
    excerpt: 'Vite 是一个基于浏览器原生 ES Module 的前端构建工具，冷启动速度极快。',
    content: 'Vite 是一个基于浏览器原生 ES Module 的前端构建工具。',
    htmlContent: `
      <p>Vite 是一个基于浏览器原生 ES Module 的前端构建工具。它利用浏览器对 ES Module 的原生支持，实现了极快的冷启动和热更新。本文介绍如何创建 Vite 项目并使用其核心功能。</p>

      <h2 id="h-create">创建项目</h2>
      <p>使用 npm 创建 Vite 项目：</p>
      <pre><code class="language-bash">npm create vite@latest my-app -- --template vue

cd my-app
npm install
npm run dev</code></pre>

      <h2 id="h-config">配置文件</h2>
      <p>Vite 配置文件 <code>vite.config.js</code>：</p>
      <pre><code class="language-javascript">import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  server: {
    port: 3000,
    open: true
  }
})</code></pre>

      <h2 id="h-build">构建生产版本</h2>
      <pre><code class="language-bash">npm run build</code></pre>

      <p>Vite 会生成优化后的生产构建文件，位于 <code>dist</code> 目录。</p>
    `
  },
  {
    id: 3,
    title: '现代 CSS 布局技巧',
    date: '2026-04-15',
    category: '前端',
    views: 720,
    isTop: false,
    excerpt: 'Flexbox 和 Grid 是现代 CSS 布局的两大法宝，让页面布局变得简单高效。',
    content: 'Flexbox 和 Grid 是现代 CSS 布局的两大法宝。',
    htmlContent: `
      <p>Flexbox 和 Grid 是现代 CSS 布局的两大法宝。Flexbox 适合一维布局，可以轻松实现水平垂直居中。Grid 适合二维布局，可以创建复杂的网格系统。</p>

      <h2 id="h-flexbox">Flexbox 布局</h2>
      <p>使用 Flexbox 实现居中：</p>
      <pre><code class="language-css">.container {
  display: flex;
  justify-content: center;
  align-items: center;
}</code></pre>

      <h2 id="h-grid">Grid 布局</h2>
      <p>使用 Grid 创建网格系统：</p>
      <pre><code class="language-css">.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}</code></pre>

      <p>掌握这两个工具，可以让页面布局变得简单高效。</p>
    `
  },
  {
    id: 4,
    title: 'TypeScript 入门教程',
    date: '2026-04-12',
    category: '前端',
    views: 650,
    isTop: false,
    excerpt: 'TypeScript 是 JavaScript 的超集，提供了类型系统，让代码更健壮。',
    content: 'TypeScript 是 JavaScript 的超集，提供了类型系统。',
    htmlContent: `
      <p>TypeScript 是 JavaScript 的超集，提供了类型系统，让代码更健壮。本文介绍 TypeScript 的基础用法。</p>

      <h2 id="h-types">类型注解</h2>
      <pre><code class="language-typescript">function greet(name: string): string {
  return \`Hello, \${name}\`
}

const count: number = 10
const message: string = 'Hi'</code></pre>

      <h2 id="h-interface">接口</h2>
      <pre><code class="language-typescript">interface User {
  name: string
  age: number
}

const user: User = {
  name: 'Alice',
  age: 25
}</code></pre>

      <h2 id="h-generic">泛型</h2>
      <pre><code class="language-typescript">function identity<T>(arg: T): T {
  return arg
}</code></pre>
    `
  },
  {
    id: 5,
    title: 'Node.js API 设计规范',
    date: '2026-04-10',
    category: '后端',
    views: 480,
    isTop: false,
    excerpt: 'RESTful API 是现代 Web 服务的主流架构风格，本文介绍其设计规范。',
    content: 'RESTful API 是现代 Web 服务的主流架构风格。',
    htmlContent: `
      <p>RESTful API 是现代 Web 服务的主流架构风格。本文介绍 Node.js 中如何设计规范的 API。</p>

      <h2 id="h-rest">RESTful 规范</h2>
      <pre><code class="language-javascript">// GET /users - 获取用户列表
// GET /users/:id - 获取单个用户
// POST /users - 创建用户
// PUT /users/:id - 更新用户
// DELETE /users/:id - 删除用户</code></pre>

      <h2 id="h-error">错误处理</h2>
      <pre><code class="language-javascript">app.use((err, req, res, next) => {
  console.error(err.stack)
  res.status(500).json({
    error: 'Something went wrong!'
  })
})</code></pre>
    `
  },
  {
    id: 6,
    title: 'Git 常用命令速查表',
    date: '2026-04-08',
    category: '工具',
    views: 1100,
    isTop: false,
    excerpt: 'Git 是最流行的版本控制系统，掌握常用命令能大幅提升开发效率。',
    content: 'Git 是最流行的版本控制系统。',
    htmlContent: `
      <p>Git 是最流行的版本控制系统，掌握常用命令能大幅提升开发效率。</p>

      <h2 id="h-basic">基础命令</h2>
      <pre><code class="language-bash">git init          # 初始化仓库
git clone [url]   # 克隆仓库
git add .         # 添加到暂存区
git commit -m ""  # 提交</code></pre>

      <h2 id="h-branch">分支操作</h2>
      <pre><code class="language-bash">git branch        # 查看分支
git branch [name] # 创建分支
git checkout [name] # 切换分支
git merge [name]  # 合并分支</code></pre>

      <h2 id="h-remote">远程操作</h2>
      <pre><code class="language-bash">git remote -v              # 查看远程仓库
git push origin main       # 推送到远程
git pull origin main       # 拉取远程</code></pre>
    `
  }
]

const PAGE_SIZE = 4

export default {
  name: 'App',
  setup() {
    const currentView = ref('home')
    const currentArticleId = ref(null)
    const currentPage = ref(1)
    const tocList = ref([])
    const activeToc = ref('')

    let copyFeedbackTimeout = null

    // 获取置顶文章
    const topArticle = computed(() => articlesData.find(a => a.isTop))

    // 获取热门推荐（排除置顶，取前3）
    const hotArticles = computed(() => {
      return [...articlesData]
        .filter(a => !a.isTop)
        .sort((a, b) => b.views - a.views)
        .slice(0, 3)
    })

    // 获取分页后的文章（排除置顶）
    const paginatedArticles = computed(() => {
      const nonTop = articlesData.filter(a => !a.isTop)
      const start = (currentPage.value - 1) * PAGE_SIZE
      return nonTop.slice(start, start + PAGE_SIZE)
    })

    // 总页数
    const totalPages = computed(() => {
      const nonTop = articlesData.filter(a => !a.isTop)
      return Math.ceil(nonTop.length / PAGE_SIZE)
    })

    // 当前文章
    const currentArticle = computed(() => {
      return articlesData.find(a => a.id === currentArticleId.value)
    })

    // 上一篇
    const prevArticle = computed(() => {
      if (!currentArticle.value) return null
      const idx = articlesData.findIndex(a => a.id === currentArticleId.value)
      return idx > 0 ? articlesData[idx - 1] : null
    })

    // 下一篇
    const nextArticle = computed(() => {
      if (!currentArticle.value) return null
      const idx = articlesData.findIndex(a => a.id === currentArticleId.value)
      return idx < articlesData.length - 1 ? articlesData[idx + 1] : null
    })

    // 查看文章
    const viewArticle = (id) => {
      currentArticleId.value = id
      currentView.value = 'article'
      currentPage.value = 1
      nextTick(() => {
        highlightCode()
        generateToc()
      })
    }

    // 返回首页
    const goHome = () => {
      currentView.value = 'home'
      currentPage.value = 1
    }

    // 代码高亮
    const highlightCode = () => {
      document.querySelectorAll('.article-content pre code').forEach(block => {
        hljs.highlightElement(block)
        addCopyButton(block.parentElement)
      })
    }

    // 添加复制按钮
    const addCopyButton = (preEl) => {
      if (preEl.querySelector('.copy-btn')) return

      const btn = document.createElement('button')
      btn.className = 'copy-btn'
      btn.textContent = '复制'
      btn.addEventListener('click', () => {
        const code = preEl.querySelector('code').textContent
        navigator.clipboard.writeText(code).then(() => {
          btn.textContent = '已复制'
          btn.classList.add('copied')
          if (copyFeedbackTimeout) clearTimeout(copyFeedbackTimeout)
          copyFeedbackTimeout = setTimeout(() => {
            btn.textContent = '复制'
            btn.classList.remove('copied')
          }, 2000)
        })
      })
      preEl.appendChild(btn)
    }

    // 生成目录
    const generateToc = () => {
      if (!currentArticle.value) return
      const content = document.querySelector('.article-content')
      if (!content) return

      const headings = content.querySelectorAll('h2, h3')
      tocList.value = Array.from(headings).map((h, i) => ({
        id: h.id || `heading-${i}`,
        text: h.textContent,
        level: parseInt(h.tagName.replace('H', ''))
      }))

      headings.forEach((h, i) => {
        if (!h.id) h.id = `heading-${i}`
      })
    }

    // 滚动到标题
    const scrollToHeading = (id) => {
      const el = document.getElementById(id)
      if (el) {
        const offset = 80
        const top = el.getBoundingClientRect().top + window.scrollY - offset
        window.scrollTo({ top, behavior: 'smooth' })
        activeToc.value = id
      }
    }

    // 监听滚动更新目录高亮
    const handleScroll = () => {
      if (tocList.value.length === 0) return
      const headings = tocList.value.map(item => document.getElementById(item.id)).filter(Boolean)
      const scrollY = window.scrollY

      for (let i = headings.length - 1; i >= 0; i--) {
        if (headings[i].getBoundingClientRect().top + scrollY - 100 <= scrollY) {
          activeToc.value = tocList.value[i].id
          return
        }
      }
    }

    onMounted(() => {
      window.addEventListener('scroll', handleScroll)
    })

    onUnmounted(() => {
      window.removeEventListener('scroll', handleScroll)
      if (copyFeedbackTimeout) clearTimeout(copyFeedbackTimeout)
    })

    return {
      currentView,
      currentArticleId,
      currentPage,
      tocList,
      activeToc,
      topArticle,
      hotArticles,
      paginatedArticles,
      totalPages,
      currentArticle,
      prevArticle,
      nextArticle,
      viewArticle,
      goHome,
      scrollToHeading
    }
  }
}
</script>

<style scoped>
/* 整体布局 */
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* 导航栏 */
.navbar {
  background: #FFFFFF;
  border-bottom: 1px solid #E8EAED;
  padding: 0 24px;
  position: sticky;
  top: 0;
  z-index: 100;
}

.navbar-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px;
}

.logo {
  font-size: 20px;
  font-weight: 600;
  color: #2a2a2a;
  text-decoration: none;
}

.nav-links a {
  margin-left: 24px;
  color: #71757a;
  text-decoration: none;
  font-size: 15px;
  transition: color 0.2s;
}

.nav-links a:hover,
.nav-links a.active {
  color: #2a2a2a;
}

/* 主内容区 */
.main-content {
  flex: 1;
  max-width: 800px;
  margin: 0 auto;
  padding: 48px 24px;
  width: 100%;
  box-sizing: border-box;
}

.main-content.has-toc {
  max-width: 1100px;
  position: relative;
}

.page-title {
  font-size: 28px;
  font-weight: 600;
  color: #2a2a2a;
  margin-bottom: 32px;
}

.section-header {
  margin: 32px 0 16px;
}

.section-title {
  font-size: 18px;
  font-weight: 600;
  color: #2a2a2a;
}

/* 置顶文章 */
.top-article {
  position: relative;
  padding: 28px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 12px;
  cursor: pointer;
  transition: transform 0.3s, box-shadow 0.3s;
}

.top-article:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(102, 126, 234, 0.3);
}

.top-badge {
  display: inline-block;
  padding: 4px 12px;
  background: rgba(255, 255, 255, 0.2);
  color: #fff;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 500;
  margin-bottom: 12px;
}

.top-article .article-meta {
  color: rgba(255, 255, 255, 0.8);
}

.top-article .article-title {
  color: #fff;
  font-size: 22px;
}

.top-article .article-excerpt {
  color: rgba(255, 255, 255, 0.9);
}

/* 热门推荐 */
.hot-articles {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

.hot-article-card {
  background: #fff;
  border: 1px solid #E8EAED;
  border-radius: 8px;
  padding: 16px;
  cursor: pointer;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.hot-article-card:hover {
  border-color: #667eea;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.hot-article-title {
  font-size: 14px;
  font-weight: 500;
  color: #2a2a2a;
  margin-bottom: 8px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.hot-article-views {
  font-size: 12px;
  color: #8c9299;
}

/* 文章列表 */
.article-card {
  padding: 24px;
  background: #FFFFFF;
  border: 1px solid #E8EAED;
  border-radius: 12px;
  margin-bottom: 16px;
  cursor: pointer;
  transition: transform 0.3s cubic-bezier(0.2, 0.8, 0.2, 1),
              box-shadow 0.3s cubic-bezier(0.2, 0.8, 0.2, 1),
              border-color 0.3s ease;
}

.article-card:hover {
  transform: scale(1.02) translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
  border-color: #D0D5DD;
}

.article-meta {
  font-size: 13px;
  color: #8c9299;
  margin-bottom: 10px;
}

.article-title {
  font-size: 17px;
  font-weight: 600;
  color: #2a2a2a;
  margin: 0 0 8px;
}

.article-excerpt {
  font-size: 14px;
  color: #5c6370;
  line-height: 1.7;
  margin: 0;
}

/* 分页 */
.pagination {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin-top: 32px;
}

.page-btn {
  padding: 8px 16px;
  background: #fff;
  border: 1px solid #E8EAED;
  border-radius: 6px;
  color: #2a2a2a;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
}

.page-btn:hover:not(:disabled) {
  border-color: #667eea;
  color: #667eea;
}

.page-btn:disabled {
  color: #ccc;
  cursor: not-allowed;
}

.page-info {
  font-size: 14px;
  color: #71757a;
}

/* 文章详情 */
.article-detail {
  position: relative;
}

.article-container {
  background: #fff;
  border-radius: 12px;
  padding: 40px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.06);
}

.back-btn {
  background: none;
  border: none;
  color: #71757a;
  font-size: 14px;
  cursor: pointer;
  padding: 8px 0;
  margin-bottom: 24px;
  transition: color 0.2s;
}

.back-btn:hover {
  color: #2a2a2a;
}

.article-header {
  margin-bottom: 32px;
  padding-bottom: 24px;
  border-bottom: 1px solid #E8EAED;
}

.detail-title {
  font-size: 28px;
  font-weight: 600;
  color: #2a2a2a;
  margin: 0;
  line-height: 1.4;
}

/* 文章内容 */
.article-content {
  font-size: 15px;
  color: #3a3a3a;
  line-height: 1.9;
}

.article-content :deep(p) {
  margin: 0 0 20px;
}

.article-content :deep(h2),
.article-content :deep(h3) {
  font-weight: 600;
  color: #2a2a2a;
  margin: 32px 0 16px;
}

.article-content :deep(h2) {
  font-size: 20px;
}

.article-content :deep(h3) {
  font-size: 17px;
}

.article-content :deep(pre) {
  position: relative;
  background: #f6f8fa;
  border-radius: 8px;
  padding: 20px;
  overflow-x: auto;
  margin: 0 0 20px;
}

.article-content :deep(code) {
  font-family: 'SF Mono', Consolas, 'Liberation Mono', Menlo, monospace;
  font-size: 13px;
  line-height: 1.6;
}

.article-content :deep(p code) {
  background: #f0f2f5;
  padding: 2px 6px;
  border-radius: 4px;
  color: #e83e8c;
}

/* 代码复制按钮 */
.article-content :deep(.copy-btn) {
  position: absolute;
  top: 8px;
  right: 8px;
  padding: 6px 12px;
  background: #fff;
  border: 1px solid #E8EAED;
  border-radius: 4px;
  font-size: 12px;
  color: #71757a;
  cursor: pointer;
  transition: all 0.2s;
}

.article-content :deep(.copy-btn:hover) {
  border-color: #667eea;
  color: #667eea;
}

.article-content :deep(.copy-btn.copied) {
  border-color: #52c41a;
  color: #52c41a;
}

/* 上下篇导航 */
.article-nav {
  display: flex;
  justify-content: space-between;
  margin-top: 40px;
  padding-top: 24px;
  border-top: 1px solid #E8EAED;
  gap: 16px;
}

.nav-link {
  flex: 1;
  padding: 16px 20px;
  background: #f8f9fa;
  border-radius: 8px;
  text-decoration: none;
  cursor: pointer;
  transition: background 0.2s;
}

.nav-link:hover {
  background: #f0f2f5;
}

.nav-link.next {
  text-align: right;
}

.nav-label {
  display: block;
  font-size: 12px;
  color: #8c9299;
  margin-bottom: 4px;
}

.nav-title {
  font-size: 14px;
  font-weight: 500;
  color: #2a2a2a;
}

/* 侧边目录 */
.toc-sidebar {
  position: fixed;
  top: 88px;
  right: 24px;
  width: 220px;
  background: #fff;
  border: 1px solid #E8EAED;
  border-radius: 8px;
  padding: 20px;
  max-height: calc(100vh - 120px);
  overflow-y: auto;
}

.toc-title {
  font-size: 14px;
  font-weight: 600;
  color: #2a2a2a;
  margin-bottom: 12px;
}

.toc-nav {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.toc-item {
  font-size: 13px;
  color: #71757a;
  text-decoration: none;
  padding: 6px 12px;
  border-radius: 4px;
  transition: all 0.2s;
  display: block;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.toc-item:hover {
  background: #f5f7fa;
  color: #2a2a2a;
}

.toc-item.active {
  background: #667eea;
  color: #fff;
}

/* 关于页面 */
.about-content p {
  color: #5c6370;
  line-height: 1.8;
  margin: 0 0 16px;
}

/* 底部 */
.footer {
  background: #FFFFFF;
  border-top: 1px solid #E8EAED;
  text-align: center;
  padding: 28px;
  color: #8c9299;
  font-size: 13px;
}

/* 移动端适配 */
@media (max-width: 1200px) {
  .toc-sidebar {
    display: none;
  }
}

@media (max-width: 768px) {
  .hot-articles {
    grid-template-columns: 1fr;
  }

  .article-container {
    padding: 24px;
  }

  .article-nav {
    flex-direction: column;
  }

  .nav-link.next {
    text-align: left;
  }
}

@media (max-width: 640px) {
  .navbar-content {
    padding: 0 16px;
  }

  .main-content {
    padding: 32px 16px;
  }

  .page-title {
    font-size: 24px;
    margin-bottom: 24px;
  }

  .article-card {
    padding: 20px;
  }

  .detail-title {
    font-size: 22px;
  }

  .top-article {
    padding: 20px;
  }

  .top-article .article-title {
    font-size: 18px;
  }
}
</style>
