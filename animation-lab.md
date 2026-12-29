---
theme: seriph
title: Slidev 动画方案验证台
info: 验证 3D 摄像机穿越、共享元素 Morph、Anime.js 滚动视差三个效果
transition: fade
addons:
  - gsap
morph:
  duration: 0.45
---

# 动画方案验证台

三个目标效果的**可跑**验证 · 不是正式分享稿

<div class="mt-8 text-sm opacity-60">
Slidev 53.5.2 · 本文件路径 <code>demos/animations.md</code>
</div>

<!--
实验室 deck，只用来验证动画效果，不会出现在正式分享的目录里。
启动方式：pnpm dev demos/animations.md
-->

---
layout: section
---

# 效果 1 · 3D 空间穿越

impress.js 风格：镜头在三维空间里飞行，页面像实体一样迎面掠过

<!--
目标：复刻 impress.js 的“摄像机在空间里移动”观感。
分两条路验证：纯 CSS 自定义过渡、GSAP 编排。
-->

---
layout: none
transition: zoom-through
class: zoom-through-g
---

<div class="absolute inset-0 grid place-items-center bg-white text-black">
  <div class="font-black leading-[0.78] tracking-tighter whitespace-nowrap" style="font-size: 26vw">big</div>
</div>

<div class="absolute bottom-6 left-8 text-xs text-black/40">
1A · 纯 CSS，按 → 让镜头穿过 g 的圆圈
</div>

<!--
复刻 impress.js #/big：旧页绕字母 g 的圆圈放大、旋转、淡出，
镜头从这个圆圈"穿过去"，下一页从零在中心展开。
实现只有一段 CSS（styles/index.css 里的 .zoom-through-*）+ frontmatter，没有 JS、没有插件。
-->

---
layout: none
transition: zoom-through
---

<div class="absolute inset-0 grid place-items-center bg-white text-black">
  <div class="text-center">
    <div class="font-black tracking-tighter" style="font-size: 13vw">slidev</div>
    <div class="mt-6 text-sm text-black/40">1B · 从零（scale 0）在中心展开</div>
  </div>
</div>

<div class="absolute bottom-6 left-8 text-xs text-black/40">
按 ← 反向再走一遍，检查反向是否也顺
</div>

<!--
反向时用的是目标页（1A）的 transition，所以两页都写了 zoom-through。
反向时 1B 以画面中心为原点放大飞出，1A 从零展开。
-->

---
layout: full
---

<script setup lang="ts">
import { useTl } from 'slidev-addon-gsap'
import { onMounted } from 'vue'

const tl = useTl()

onMounted(() => {
  tl.step() // 机位 0：初始视角
    .to('.lab-camera', {
      x: -220,
      y: 40,
      rotateY: 12,
      rotateX: -6,
      scale: 1.25,
      duration: 1.1,
      ease: 'power3.inOut',
    }) // 第 1 次点击：镜头右移、俯身
    .step()
    .to('.lab-camera', {
      x: 120,
      y: -90,
      rotateY: -10,
      rotateX: 9,
      scale: 1.15,
      duration: 1.1,
      ease: 'power3.inOut',
    }) // 第 2 次点击：镜头拉到上方
    .step()
    .to('.lab-camera', {
      x: 0,
      y: 0,
      rotateY: 0,
      rotateX: 0,
      scale: 1,
      duration: 1.1,
      ease: 'power3.inOut',
    }) // 第 3 次点击：回到起点
    .step()
})
</script>

<div class="lab-stage">
  <div class="lab-camera">
    <div class="lab-stop lab-stop-1">
      <div class="text-xs uppercase tracking-widest opacity-50">Stop 1</div>
      <div class="mt-1 text-2xl font-bold">起点</div>
      <div class="mt-2 text-sm opacity-70">translateZ(-380px) · rotateY(14deg)</div>
    </div>
    <div class="lab-stop lab-stop-2">
      <div class="text-xs uppercase tracking-widest opacity-50">Stop 2</div>
      <div class="mt-1 text-2xl font-bold">右侧机位</div>
      <div class="mt-2 text-sm opacity-70">translateZ(60px) · rotateY(-18deg)</div>
    </div>
    <div class="lab-stop lab-stop-3">
      <div class="text-xs uppercase tracking-widest opacity-50">Stop 3</div>
      <div class="mt-1 text-2xl font-bold">上方机位</div>
      <div class="mt-2 text-sm opacity-70">translateZ(320px) · rotateX(6deg)</div>
    </div>
  </div>
</div>

<!--
这条路径验证的是“impress.js 的 steps”观感：三个卡片悬在三维空间不同深度，
每次点击镜头飞到下一个机位。用的是第三方插件 slidev-addon-gsap 的 useTl，
点击次数由 step() 自动推断，不需要写 clicks:。
注意：插件把 @slidev/client@52 作为依赖，和仓库的 53.5.2 并存，需重点验证是否真的能用。
-->

---
layout: section
---

# 效果 2 · 共享元素 Morph

两个页面里同一个元素，翻页时位置/尺寸/形状连续变化

<!--
对应 bento.page/slides 的翻页观感。
两条路：浏览器原生 View Transitions API（Slidev 内置）、GSAP data-morph（插件）。
-->

---
transition: view-transition
---

# 2A · 原生 View Transition

<div class="mt-10 flex">
  <div
    style="view-transition-name: lab-hero"
    class="px-8 py-6 rounded-2xl bg-teal-500/20 border border-teal-400/40 text-2xl font-bold"
  >
    🚀 共享元素
  </div>
</div>

<div class="mt-12 opacity-60">
翻页 → 这个块会平滑飞变到下一页的位置和尺寸，零 JS
</div>

<!--
零 JS、零插件：transition: view-transition + 一个 view-transition-name。
注意名字在整份文档里同一时刻只能出现一次，所以只给这一个元素命名。
-->

---
transition: view-transition
---

# 2B · 落点页

<div class="mt-6 grid grid-cols-2 gap-8 items-center">
  <div class="opacity-70 leading-relaxed">
    上一页那个小卡片，应该刚好飞到右边这个大卡片的位置，
    尺寸、圆角、位置一起连续变化 —— 这就是共享元素过渡。
  </div>
  <div
    style="view-transition-name: lab-hero"
    class="px-10 py-16 rounded-[32px] bg-teal-500/25 border border-teal-300/50 text-4xl font-black text-center"
  >
    🚀 共享元素
  </div>
</div>

<!--
如果看到“闪现”而不是“飞行”，说明浏览器不支持 View Transitions API，
Slidev 会在控制台打印 fallback 警告。
-->

---
transition: fade
morph:
  duration: 0.5
---

# 2C · 插件版 Morph（GSAP）

<div class="mt-16 flex justify-center">
  <div data-morph="rocket" class="w-24 h-24 grid place-items-center text-4xl rounded-xl bg-amber-500/20 border border-amber-400/40">
    🚀
  </div>
</div>

<div class="mt-10 text-center opacity-60">翻页 → 这个小火箭会长成下一页的大火箭</div>

<!--
第三个方案：slidev-addon-gsap 的跨页 magic move。
只要相邻两页的同名元素都写 data-morph="rocket"，翻页时自动补间，任意 transition 都生效。
morph: 配置写在页序较小的那一页上。
-->

---
transition: fade
---

# 2D · 落点页

<div class="mt-8 flex justify-center">
  <div data-morph="rocket" class="w-64 h-64 grid place-items-center text-8xl rounded-[40px] bg-amber-500/25 border border-amber-300/50">
    🚀
  </div>
</div>

---
layout: section
---

# 效果 3 · 滚动 3D 视差

Anime.js 官网那种“滚动时元素分层浮起”的效果

<!--
先说明一个前提：Slidev 的一页就是一个固定视口，没有页面级滚动条。
所以“滚动视差”只能在页面内部放一个可滚动容器，或者改用点击/鼠标驱动。
这一页验证的是“容器内滚动 + Anime.js onScroll”这条路。
-->

---
layout: full
---

<script setup lang="ts">
import { animate, onScroll } from 'animejs'
import { onMounted, useTemplateRef } from 'vue'

const viewport = useTemplateRef<HTMLDivElement>('viewport')

onMounted(() => {
  const container = viewport.value!
  // 一张卡片一个动画 + 一个观测器：只有这样每张卡才会按自己的滚动位置算进度
  container.querySelectorAll<HTMLElement>('.lab-pcard').forEach((card, i) => {
    animate(card, {
      opacity: [0.05, 1],
      rotateX: [38, 0],
      z: [-360 + i * 30, 0],
      scale: [0.88, 1],
      ease: 'linear',
      autoplay: onScroll({
        container,
        target: card,
        enter: 'bottom top',
        leave: 'top bottom',
        sync: 0.7,
      }),
    })
  })
})
</script>

<div ref="viewport" class="lab-scroll">
  <div class="text-white/60 text-sm mb-10">
    ↓ 在这个面板里滚动鼠标 / 触控板，卡片会随滚动进度从远处翻起
  </div>
  <div class="lab-pcard">
    <div class="text-xs uppercase tracking-widest opacity-50">01</div>
    <div class="mt-1 text-2xl font-bold">滚动进度驱动属性</div>
    <div class="mt-2 text-sm opacity-70">rotateX 35°→0，translateZ -280→0，同步 60%</div>
  </div>
  <div class="lab-pcard">
    <div class="text-xs uppercase tracking-widest opacity-50">02</div>
    <div class="mt-1 text-2xl font-bold">Anime.js v4 的 onScroll</div>
    <div class="mt-2 text-sm opacity-70">ScrollObserver 直接绑定到 animate 的 autoplay</div>
  </div>
  <div class="lab-pcard">
    <div class="text-xs uppercase tracking-widest opacity-50">03</div>
    <div class="mt-1 text-2xl font-bold">容器必须是真滚动容器</div>
    <div class="mt-2 text-sm opacity-70">Slidev 本身不滚动，所以要自己给一个 overflow:auto 的父级</div>
  </div>
  <div class="lab-pcard">
    <div class="text-xs uppercase tracking-widest opacity-50">04</div>
    <div class="mt-1 text-2xl font-bold">局限</div>
    <div class="mt-2 text-sm opacity-70">一旦滚动，这一次“点击/翻页”的演示节奏就变成了手动滚动</div>
  </div>
  <div class="lab-pcard">
    <div class="text-xs uppercase tracking-widest opacity-50">05</div>
    <div class="mt-1 text-2xl font-bold">滚到底了</div>
    <div class="mt-2 text-sm opacity-70">再滚也不会翻页，翻页仍靠 → 键或点击</div>
  </div>
</div>

<!--
验证点：
1. animejs 的 onScroll 能不能直接 import（addon 没 re-export 它，但依赖被 hoist 到根 node_modules）；
2. 在内嵌滚动容器里滚动时，会不会误触发 Slidev 的翻页；
3. 打印/导出时是否正常（sync 动画在导出里可能停在第一帧）。
-->

---
layout: center
---

# 验证结论

<div class="mt-6 text-left text-sm leading-8">

| 效果 | 结论 | 依赖 |
| --- | --- | --- |
| 3D 摄像机穿越 | 原生可做（自定义 CSS 过渡） | 无 |
| impress 式多机位 | 需要 JS 编排 | `slidev-addon-gsap` |
| 共享元素 Morph | **原生支持** `view-transition` | 无 |
| 跨页 Morph（兼容性更好） | 插件 | `slidev-addon-gsap` |
| 滚动 3D 视差 | 官方 addon + 容器滚动 | `@slidev/addon-anime` + `animejs` |

</div>

<div class="mt-8 text-xs opacity-50">
详细证据、取舍与落地建议见 <code>notes/slidev-animation-validation.md</code>
</div>

<!--
这张表是验证后填的结论，逐条证据记录在 notes/slidev-animation-validation.md。
-->
