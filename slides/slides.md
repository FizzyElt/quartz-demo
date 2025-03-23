---
# You can also start simply with 'default'
theme: default
# some information about your slides (markdown enabled)
title: Welcome to Slidev
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply unocss classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
---

# quartz 簡介

https://quartz.jzhao.xyz/

快速的將一份基於 markdown 寫成的文件集生成可發佈的部落格網站

---
layout: iframe-right
url: https://quartz.jzhao.xyz/
transition: fade-out
---

# quartz 功能

- 基於你的 md 文件生成靜態頁面
- 漂亮的畫面
- 關鍵字搜尋功能
- 標籤關聯
- 文件導覽
- SEO 相關資訊產生
- 只要有檔案，剩下的幾乎不需要動腦(除非你有客製需求)

---
transition: fade-out
---
# 自建的痛點是什麼？

假如你想從零開始弄一個基於 md 文件的部落格網站你得至少煩惱 markdown 的種種問題

- markdown 怎麼轉換成 html
- code block 是怎麼上色的
- code block mermaid 怎麼呈現
- 有數學式怎麼轉換

當然這只是最核心的需求，自建還要考慮更多

---
layout: two-cols
transition: fade-out
---
# 現成的框架及痛點

- [Hugo](https://gohugo.io/)
  - 需花時間成本了解架構
  - 挑主題很累，有選擇障礙
- [Hexo](https://hexo.io/)
  - 需花時間成本了解架構
  - 挑主題很累，有選擇障礙

::right::

- [Next.js](https://nextjs.org/)
  - 只是把問題全搬到 React 來解決而已
  - 部落格常見的功能得自己搞
  - 網站架構得自己設計
- [Astro](https://astro.build/)
  - markdown 處理已經搞定，額外功能得自己加
  - 部落格常見的功能得自己搞
  - 網站架構得自己設計

---
layout: center
transition: fade-out
---
# quartz 的優勢

- 解決 markdown 種種問題
- 一定程度的客製化
- 有不滿意的功能可以自己改寫原始碼

---
layout: iframe-right
url: http://localhost:8080/
transition: fade-out
---

<<< ../quartz.config.ts {monaco-write} {height: '450px'}


