# Slidev 动画方案验证报告

对 [slides-animation-demo.md](../slides-animation-demo.md) 里三个动画效果逐条做的可行性验证：
先查官方文档与源码，再查 npm 插件，最后在本仓库实跑。

- 验证日期：2026-12-29
- Slidev：`@slidev/cli` 53.5.2（仓库当前版本）
- 浏览器：Chrome 159（macOS）
- 可跑 demo：[animation-lab.md](../animation-lab.md) ｜ 全局样式：[styles/index.css](../styles/index.css)

## 结论速览

| 效果 | 官方支持情况 | 推荐实现 | 依赖 | 实测结论 |
| --- | --- | --- | --- | --- |
| 3D 空间穿越（单次翻页） | 无内置 3D 过渡，但**自定义过渡**是官方能力 | 纯 CSS 自定义过渡 `zoom-through`（穿过字母 g 的圆圈） | 无 | ✅ 生效，冻结在 42% 处的画面即 impress `#/big` 观感 |
| impress 式多机位漫游 | 无官方/社区专用 addon | JS 编排镜头（GSAP 时间线） | `slidev-addon-gsap`（第三方，GPL-3.0） | ✅ 生效，点击切换机位实测 |
| 共享元素 Morph | **原生内置** `transition: view-transition` | 原生 View Transitions API | 无 | ✅ 生效，`startViewTransition` + 命名动画实测 |
| 跨页 Morph（兜底方案） | 无内置，社区插件可用 | `data-morph` 跨页 magic move | `slidev-addon-gsap`（GPL-3.0） | ✅ 生效，Flip 补间 64 帧实测 |
| 滚动 3D 视差 | 官方 addon 提供 Anime.js，但**不含滚动驱动** | `@slidev/addon-anime` + 直接 `import { onScroll } from 'animejs'` | 官方 addon（MIT）+ `animejs` | ✅ 生效，但必须先自建滚动容器 |

一句话结论：**原调研文档的方向基本都对，但有三处事实错误（Anime.js 版本、"官方插件"指代、浏览器兼容版本），另有一个 Slidev 的坑文档没提——动画全局样式必须放在 entry 文件同目录的 `styles/` 下。**

## 验证环境与证据来源

| 类型 | 内容 |
| --- | --- |
| 官方文档 | [Animation 指南](https://sli.dev/guide/animations)、[Anime.js Integration](https://sli.dev/features/anime) |
| 本地源码 | `node_modules/@slidev/client/styles/transitions.css`、`internals/SlidesShow.vue`、`internals/SlideWrapper.vue`、`composables/useViewTransition.ts` |
| 插件元数据 | `npm view slidev-addon-gsap`、`node_modules/@slidev/addon-anime/package.json` |
| 实跑 | `pnpm exec slidev animation-lab.md` + Chrome DevTools 读计算样式、`startViewTransition` 调用、滚动帧采样 |
| 构建 | `pnpm build slides-ai-enhanced-dev.md animation-lab.md` 通过（不影响正式分享稿） |

---

## 效果一：impress.js 3D 空间穿越

原文档把两种不同的东西合在一起说，验证时也分开看：

1. **单次翻页的穿越感**：impress.js `#/big` 里那一下——旧页旋转、放大、淡出，镜头从字母 g 的圆圈穿过去，新页从零在中心展开。
2. **impress.js 的多机位漫游**：多个元素散布在三维空间，镜头逐个飞过去（`#/step` 语义）。

### 1.1 单次翻页穿越 —— 原生可做，纯 CSS

- Slidev 没有内置 `zoom-*` 过渡（内置只有 `fade`、`fade-out`、`slide-left/right/up/down`、`view-transition`，见 `transitions.css`）。
- 但**自定义过渡是官方支持的一等能力**：`transition: my-transition` 会直接映射成 Vue `<Transition>` 的类名约定（`my-transition-enter-active` / `-enter-from` / `-leave-active` / `-leave-to`），CSS 想写什么写什么。文档原文见 [Animation → Custom Transitions](https://sli.dev/guide/animations)。
- 最终实现仿的是 impress.js `#/big` 那一步，而不是抽象的"3D 飞行"：
  - 旧页绕**字母 g 的圆圈**放大到 8 倍、同时旋转 18°、淡出 → 观感上是镜头从那个圆圈穿过去；
  - 新页以画面中心为原点从 `scale(0.02)` 展开到 1，并在 280ms 后开始淡入；
  - 淡出用 `ease-in`（先慢后快），保证画面放大到足够大之前还看得见 —— 若和缩放共用同一条缓动，画面会没放大就淡没了，穿越感全无。
- 实现位置：[styles/index.css](../styles/index.css) 的 `.zoom-through-*`，声明只有 `transition: zoom-through`；需要"穿圆圈"的页面再加 `class: zoom-through-g`。
- 实测证据（用 12s 超长时长把过渡冻结在 42% 处采样）：
  - 旧页：`opacity 0.83` + `matrix(2.98, 0.27, -0.27, 2.98)`（缩放 3 倍、已旋转）→ 画面是一整屏放大的 "g" 和它的圆圈；
  - 新页：`opacity 0.48` + `matrix(0.29, -0.05, ...)`（从零长到 0.29）→ 内容在圆圈正中展开。
  - 两者同一帧共存，说明是交叉进行，不是先淡出再淡入。
  - 反向（4 → 3）实测：旧页 `origin 490px 276px` 中心放大飞出，新页 `origin 617.4px 287.04px`（就是 g 的圆圈，63% / 52% of 980×552 画布）从那里长出来 —— 回来时镜头像从圆圈里退出去。

这一节有两个必须记下来的坑，都是实际跑出来才发现的：

1. **`transform-origin` 必须显式覆写，而且选择器要压过 scoped 样式。** `SlideWrapper.vue` 里 `.slidev-page` 是 `transform-origin: top left`，并且带 `data-v` 属性（优先级高于单个 class）。第一版只写了 `.zoom-through-leave-to { transform: scale(8) }`，结果整页以左上角为原点放大，内容被甩到右下角 —— 就是你说的"1A 飞向右下角"。修法：用 `#slideshow .zoom-through-leave-active { transform-origin: ... }`。
2. **frontmatter 的 `class:` 不在 `.slidev-page` 上，而在它的子元素上。** 所以想按页覆写原点，得用 `:has()` 从子元素反选父级：`#slideshow .zoom-through-leave-active:has(> .zoom-through-g)`。

原文档里"用 `perspective` + `translateZ` 模拟空间穿越"的思路也能出效果（第一版就是这么做的，实测 `translateZ` ±570px），但它更像"页面从远处驶来 / 擦身而过"，不像 impress 的"穿过某个圆孔"。真正的"穿过"靠的是**缩放原点放在那个圆孔上**，跟 `translateZ` 关系不大。

### 1.2 impress 式多机位漫游 —— 没有现成 addon，要 JS

- 官方没有 3D 场景 / 摄像机 addon；npm 上没有对应的社区 addon（检索无结果）。
- 实测路线：`slidev-addon-gsap` 的 `useTl()` 做点击驱动的 GSAP 时间线，把 `.lab-camera` 容器当摄像机，每次点击 `to()` 到下一个机位。
- 实测证据：第 1 次点击后 `.lab-camera` 内联样式为
  `transform: translate(-220px, 40px) rotateY(12deg) rotateX(-6deg) scale(1.25, 1.25)`，
  点击总数被插件自动推断为 3（未写 `clicks:`）。
- 踩到的坑：插件 `step()` 的语义是"点击边界"，不是"播放动作"。我在第一个 `step()` 后紧跟第二个 `step()`，第一个 tween 就落到了第 2 次点击的区间里，第 1 次点击什么都不会动，且最后一个 `step()` 缺了会导致最后一段动画永远不播。正确写法见 [animation-lab.md](../animation-lab.md) 第 5 页的 `<script setup>`。
- 结论：这条路能做出 impress 观感，但**成本不在写代码，而在反复调 z 距离、旋转角、缓动**；正式分享稿里用它性价比不高，建议只在专门讲动画的那一期用。

### 1.3 "无限画布自由定位"（原文档补充段）

原文档说"封装一个 3D 画布布局组件，把每页内容定位到三维坐标"。方向没错，但要注意这和 Slidev 的页面模型是冲突的：Slidev 一页 = 一个路由 = 一个固定视口，`.slidev-page` 是 `position: absolute; inset: 0`（见 `SlideWrapper.vue`）。真要做无限画布，得放弃分页，改成"单页 + 场景组件 + 自己管镜头"，也就是**不再是一个 deck，而是一个用 Slidev 承载的全屏 Vue 应用**。成本远高于原文档的"开发量稍大"描述。

---

## 效果二：共享元素 Morph

### 2.1 原生 View Transitions API —— 确认可用，是官方内置

- `transition: view-transition` 是内置过渡名（`transitions.css` 之外，由 `useViewTransition.ts` 单独实现）。
- 原理与源码一致：`useViewTransition.ts` 里判断 `'startViewTransition' in document`，支持就调 `document.startViewTransition()`，并在 `SlidesShow.vue` 把 `TransitionGroup` 换成普通 `div`（避免旧页残留在快照里）；不支持时 console 打 `View transition is not supported in your browser, fallback to normal transition.`
- 命名方式两种：`view-transition-name` CSS / 行内 style，或开 `comark: true` 后用 `{.view-transition-title}` 类写法（文档原文）。
- 实测证据：
  - 导航期间 `document.startViewTransition` 被调用 2 次（连续两页都用该过渡）；
  - `document.getAnimations()` 中存在伪元素含 `lab-hero` 的动画 → 共享元素动画确实建立了；
  - 前后两页各有一个 `view-transition-name: lab-hero` 的元素，且非当前页是 `display: none`（不会触发重名报错）。
- 限制（原文档没写）：
  - 同一快照里 `view-transition-name` 必须唯一，所以一页只能有一个"英雄元素"，多个共享元素得分别命名；
  - overview / 打印这类非播放上下文会被加上 `.disable-view-transition`（即 `view-transition-name: none`，见 `SlideWrapper.vue` 第 48、59-61 行）；`slide` 与 `presenter` 两种上下文不在此列，效果保留；
  - PDF/PPTX 导出是静态快照，动画必然丢失。

### 2.2 GSAP `data-morph` —— 能用，但要接受许可与版本风险

- 插件确实提供跨页 magic move，且**不限定 transition 类型**：`global-bottom.vue` 里用 `router.beforeEach` 快照离场页几何、`router.afterEach` 对进场页做 `Flip.from`。
- 实测证据：第 9 页 → 第 10 页的火箭元素，在 64 帧采样中持续有 transform，进场页从 `translateY(32px)` 收敛到 0、离场页反向位移，即补间真实发生。
- 但插件的实际状况比原文档描述的要脆弱，选型时必须知道：

| 项 | 实测值 |
| --- | --- |
| 版本 / 维护 | 0.0.10，最近发布 2026-11，单作者，周下载约 55，1 个 open issue |
| 许可 | **GPL-3.0-or-later**（不是 MIT） |
| 依赖 | `@slidev/client: ^52.15.0`，装进来后仓库同时存在 `@slidev/client@52.20.1`（插件用）与 53.5.2（本仓库用）两份 |
| 兼容性 | 在 53.5.2 上实测可用（点击时间线与跨页 morph 都跑通），但这份"可用"没有版本承诺背书 |

对你的场景（公司内部技术分享）GPL-3.0 大概率不构成问题（不对外分发衍生作品），但如果是公司仓库，建议让负责合规的人确认一句再长期依赖。

### 2.3 选型建议

- 默认走**原生 `view-transition`**：零依赖、零 JS、效果最"顺"。
- 只有在两种情况下才考虑 GSAP `data-morph`：需要在不支持 View Transitions 的浏览器上降级，或者需要在同一个翻页里同时 morph 多个元素并叠加其他 GSAP 效果。
- 两者不要混用在同一对页面上：一个靠浏览器快照、一个靠 DOM 补间，会互相打架。

---

## 效果三：Anime.js 滚动 3D 视差

这里原文档有三处需要修正，先说事实再给方案。

### 3.1 事实核查

| 原文档说法 | 实际情况 |
| --- | --- |
| "Anime.js 已经有 Slidev 官方适配插件 `@slidev/addon-anime`" | 正确。官方仓库 `slidevjs/slidev` 出品，MIT，版本与 Slidev 同号（53.5.2），是**可选 peer**，需要显式 `pnpm add -D` |
| "用 Anime.js **v5** 自带的 `onScroll`" | 版本错。addon 依赖 `animejs: ^4.5.0`，`onScroll` 是 **v4** 的能力（`animejs/dist/modules/events/scroll.d.ts`） |
| 隐含 "addon 里就能拿到 onScroll" | 不成立。addon 只 re-export 了 `animate、createTimeline、spring、createSpring、stagger、svg、splitText、utils、eases`，**没有 `onScroll`**（`dist/index.d.mts` 第 69 行），必须自己 `import { onScroll } from 'animejs'` |

`animejs` 之所以能直接 import，是因为本仓库 `pnpm-workspace.yaml` 开了 `shamefullyHoist: true`，animejs 被提升到了根 `node_modules`。如果哪天关掉这个开关，需要在 `package.json` 里显式加 `animejs` 依赖。

### 3.2 一个前提：Slidev 没有页面级滚动

Slidev 一页就是一个固定视口，浏览器不会给整份 deck 出滚动条。所以"官网那种滚动视差"在 Slidev 里只有三条路：

1. 页面内自建 `overflow: auto` 容器，滚动只发生在这个容器里（本 demo 采用）；
2. 用点击（`v-click` / 时间线）代替滚动驱动，节奏更可控，但少了"连续"的质感；
3. 放弃分页，做成单页长滚动站点（就不是 Slidev deck 了）。

### 3.3 实测结论

- 容器滚动可用，且**不会误触发翻页**：`.lab-scroll` 的 `scrollHeight` 2294 / `clientHeight` 552，改 `scrollTop` 后路由仍是 `/12`。
- 动画随滚动进度正确联动：滚动 300px 后卡片 opacity 从 `0.59 / 0.14 / 0.05` 变为 `0.99 / 0.58 / 0.13`，形成分层错峰。
- 关键实现细节（原文档没提，但决定效果对不对）：**一张卡必须配一个 `animate()` + 一个 `onScroll({ target: card })`**。如果写成 `animate('.lab-pcard', {...})` 一次性传多个目标，所有卡片共用一个观测器，会整齐划一地一起动，完全没有视差感——这一版我实测过，确实是同步的。
- `@slidev/addon-anime` 真正的价值在入场 / 点击驱动（`v-anime`、`useAnime`、`useAnimeTimeline`），并且导出/打印时会自动跳到末帧；滚动驱动这块它帮不上忙，属于"用它的依赖，不用它的 API"。

---

## 原调研文档的修正清单

| # | 原文 | 修正 |
| --- | --- | --- |
| 1 | "Slidev 原生支持 `transition: view-transition`" | ✅ 正确 |
| 2 | "Chrome/Edge/Safari 18.2+ 均已支持" | 版本过时：Chrome/Edge 111+、Safari 18+、Firefox 144+（2026 年现状）；Safari 的 18.2 是 `types` 选项的版本 |
| 3 | "Anime.js v5 自带 onScroll" | 是 **v4**（`animejs ^4.5.0`） |
| 4 | "第三方插件 `slidev-addon-gsap`" | 正确，且需要补充：GPL-3.0、0.0.10、依赖 `@slidev/client ^52`、单维护者 |
| 5 | "成本：几十行 CSS，半小时内能完成基础可用版" | CSS 确实是几十行，但"能看的 3D 观感"要反复调参数；代码成本低、调参成本不低 |
| 6 | "封装 3D 画布组件…开发量稍大" | 实际是放弃分页模型、改单页应用级别的工作量 |
| 7 | 未提及 | 动画的全局样式必须放在 **entry 文件同目录** 的 `styles/index.css`：Slidev 的 `userRoot = dirname(entry)`（`resolver-6ce696de.mjs:354`），把 deck 放进子目录会导致根目录的 `styles/` 完全不生效——我第一版就踩了这个坑，样式一条都没加载 |

---

## 可跑 demo 说明

文件：[animation-lab.md](../animation-lab.md)（放在仓库根目录，文件名不以 `slides` 开头，因此**不会被 CI 的 `slides*.md` glob 打进部署**）

```bash
pnpm exec slidev animation-lab.md --port 3041
```

| 页 | 看什么 | 对应结论 |
| --- | --- | --- |
| 3 → 4 | 按 → / ←，看镜头是否从字母 g 的圆圈穿过去、新页从零展开 | 1.1 纯 CSS |
| 5 | 连点 3 次，镜头在 3 个机位间飞行 | 1.2 GSAP 时间线 |
| 7 → 8 | 小卡片飞变成大卡片 | 2.1 原生 view-transition |
| 9 → 10 | 小火箭长成大火箭 | 2.2 GSAP data-morph |
| 12 | 在面板里滚动，卡片分层翻起 | 3.3 Anime.js onScroll |

样式集中在 [styles/index.css](../styles/index.css)，分三段：`zoom-through` 过渡、`::view-transition-group(lab-hero)` 时长微调、`lab-*` 场景样式。前两段是"可复用能力"，第三段是"实验台专用"，正式稿用不到。

依赖改动（如需回滚）：

```bash
pnpm remove @slidev/addon-anime slidev-addon-gsap   # 再删 animation-lab.md 里的相关内容
```

## 落地到正式分享稿的建议

1. **最简单的一步**：给翻页加 3D 穿越。只在目标页写 `transition: zoom-through`，样式已在 `styles/index.css`，不动任何 JS。
2. **共享元素**：想强调"这个数字/这张图延续到下一页"时，用原生 `view-transition` + `view-transition-name`；记得一页只命名一个元素。
3. **不要把 GSAP 插件当作默认依赖**：许可与版本都在 0.0.x 阶段，建议只在确实需要"多元素同时 morph"或用点击编排复杂镜头时才引入，并在引入前确认 GPL 合规。
4. **滚动视差不要用在正式分享里**：它把"按 → 翻页"的演示节奏换成了"观众自己滚鼠标"，现场容易失控。真要这种质感，建议改成点击驱动的分层入场（`v-anime` 的 `:click-N`）。

## 风险与未验证项

| 项 | 状态 |
| --- | --- |
| PDF / PPTX 导出 | 未实测。按 Slidev 的打印语义推断：过渡与滚动动画会丢失（静态快照），`v-anime` 会跳到末帧 |
| Safari / Firefox 下的 3D 过渡与 view-transition | 未实测（本机只有 Chrome 159） |
| overview / 打印上下文 | 代码层面确认 view-transition 被禁用（`.disable-view-transition`），未肉眼验证 |
| 低性能设备帧率 | 未实测；`zoom-through` 是 820ms 全屏 3D 变换，老机器可能掉帧，可缩短到 600ms 降风险 |
| `shamefullyHoist: true` 被关闭 | 会导致 `import { onScroll } from 'animejs'` 解析失败，需显式加 `animejs` 依赖 |
| GPL-3.0 合规 | 需要你（或法务）确认后再长期依赖 `slidev-addon-gsap` |
