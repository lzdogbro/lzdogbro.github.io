<script setup>
import { computed } from 'vue'
import { useData, withBase } from 'vitepress'

const { theme, lang } = useData()
const isZh = computed(() => String(lang.value || '').startsWith('zh'))
const nf = computed(() => theme.value.notFound || {})
const code = computed(() => nf.value.code ?? '404')
const title = computed(() => nf.value.title ?? (isZh.value ? '页面不存在' : 'PAGE NOT FOUND'))
const quote = computed(
  () =>
    nf.value.quote ??
    (isZh.value
      ? '你要找的页面可能已经被移动或删除，检查一下地址，或者回首页看看。'
      : "The page you're looking for may have been moved or deleted. Check the address, or head back home.")
)
const linkText = computed(() => nf.value.linkText ?? (isZh.value ? '返回首页' : 'Take me home'))
const links = computed(() =>
  isZh.value
    ? [
        { text: '菠萝编程', href: 'https://buruoketang.cn' },
        { text: '菠萝 OJ', href: 'https://oj.lzdogbro.top' },
        { text: '菠萝打字', href: 'https://type.lzdogbro.top' },
        { text: '菠萝 AI 助教', href: 'https://stuai.lzdogbro.top' },
        { text: '菠萝课堂', href: 'https://lesson.lzdogbro.top' },
      ]
    : [
        { text: 'Pineapple Coding', href: 'https://buruoketang.cn' },
        { text: 'Pineapple OJ', href: 'https://oj.lzdogbro.top' },
        { text: 'Pineapple Typing', href: 'https://type.lzdogbro.top' },
        { text: 'Pineapple AI Assistant', href: 'https://stuai.lzdogbro.top' },
        { text: 'Pineapple Classroom', href: 'https://lesson.lzdogbro.top' },
      ]
)
</script>

<template>
  <div class="NotFound">
    <p class="code">{{ code }}</p>
    <h1 class="title">{{ title }}</h1>
    <div class="divider" />
    <blockquote class="quote">{{ quote }}</blockquote>

    <div class="action">
      <a class="link" :href="withBase('/')" :aria-label="linkText">{{ linkText }}</a>
    </div>

    <div class="suggest">
      <p class="suggest-title">{{ isZh ? '或者去这些地方看看' : 'Or explore these' }}</p>
      <div class="suggest-links">
        <a v-for="l in links" :key="l.href" :href="l.href" target="_blank" rel="noopener noreferrer">
          {{ l.text }}
        </a>
      </div>
    </div>

    <p class="charity">
      <a href="https://www.baobeihuijia.com/" target="_blank" rel="noopener noreferrer">
        {{ isZh ? '📢 宝贝回家寻子网 · 公益寻亲' : '📢 Baobeihuijia — charity search for missing children' }}
      </a>
    </p>
  </div>
</template>

<style scoped>
.NotFound {
  padding: 64px 24px 96px;
  text-align: center;
}

@media (min-width: 768px) {
  .NotFound {
    padding: 96px 32px 168px;
  }
}

.code {
  line-height: 64px;
  font-size: 64px;
  font-weight: 600;
}

.title {
  padding-top: 12px;
  letter-spacing: 2px;
  line-height: 20px;
  font-size: 20px;
  font-weight: 700;
}

.divider {
  margin: 24px auto 18px;
  width: 64px;
  height: 1px;
  background-color: var(--vp-c-divider);
}

.quote {
  margin: 0 auto;
  max-width: 420px;
  font-size: 14px;
  font-weight: 500;
  color: var(--vp-c-text-2);
}

.action {
  padding-top: 20px;
}

.link {
  display: inline-block;
  border: 1px solid var(--vp-c-brand-1);
  border-radius: 16px;
  padding: 3px 16px;
  font-size: 14px;
  font-weight: 500;
  color: var(--vp-c-brand-1);
  transition:
    border-color 0.25s,
    color 0.25s;
}

.link:hover {
  border-color: var(--vp-c-brand-2);
  color: var(--vp-c-brand-2);
}

.suggest {
  margin-top: 40px;
}

.suggest-title {
  margin: 0 0 12px;
  font-size: 13px;
  color: var(--vp-c-text-2);
}

.suggest-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px 12px;
}

.suggest-links a {
  font-size: 14px;
  color: var(--vp-c-brand-1);
  border: 1px solid var(--vp-c-divider);
  border-radius: 14px;
  padding: 4px 12px;
  transition:
    border-color 0.25s,
    color 0.25s;
}

.suggest-links a:hover {
  border-color: var(--vp-c-brand-1);
  color: var(--vp-c-brand-2);
}

.charity {
  margin-top: 36px;
  font-size: 13px;
}

.charity a {
  color: var(--vp-c-text-2);
  transition: color 0.25s;
}

.charity a:hover {
  color: var(--vp-c-brand-1);
}
</style>
