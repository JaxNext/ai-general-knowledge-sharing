---
# Slidev 动画效果实验田

---
# 3D 空间穿越效果

impress.js 有个展示 demo（https://impress.js.org/#/big）里面有个 3D 空间穿越效果（字母中间飞入）

--- 

impress.js 的核心本质是 **CSS 3D Transform + 平滑过渡**，通过平移、缩放、旋转在三维空间里移动 "摄像机"。这套效果在 Slidev 里有两条成熟实现路径，都不涉及源码修改。

---

### 方案 1：纯 CSS 自定义过渡（最低成本入门）

Slidev 的页面切换底层由 Vue `<Transition>` 驱动，**完全支持自定义过渡类名和任意 CSS 动画**，包括 3D 变换。你只需要自己写 CSS 就能做出缩放俯冲、3D 翻转、空间推进这类 impress 风格的效果。

- 做法：
  1. 在首页 frontmatter 指定自定义过渡名：`transition: zoom-through`
  2. 在全局样式表中写入 3D 过渡规则，通过 `perspective` + `translateZ` + `scale` 模拟空间穿越感
- 效果：下一页从远处 Z 轴放大飞入，同时带轻微旋转，视觉上就是 "穿过字母进入下一页" 的沉浸感
- 成本：几十行 CSS，半小时内能完成基础可用版

---

### 方案 2：GSAP 精细控制（进阶专业效果）

使用第三方插件 `slidev-addon-gsap`，可以在页面切换时用 GSAP 时间线编排多阶段 3D 动画，比如：当前页缩小推远 → 镜头旋转偏移 → 下一页拉近放大，完全复刻 impress 的空间漫游质感。

- 额外能力：精确控制缓动曲线、中间停顿、多元素错峰动画，效果比纯 CSS 更细腻
- 成本：安装插件 + 编写 GSAP 时间线，对前端开发者几乎零学习门槛

---

> 
> 补充：如果你想要完全复刻 impress.js 的 "无限画布自由定位"，也可以自己封装一个 3D 画布布局组件，把每页内容定位到三维坐标中，通过 Slidev 导航事件控制摄像机位置。这种方案开发量稍大，但依然是纯组件级扩展，不需要修改 Slidev 核心源码。

---
# 共享元素过渡（Morph 变形）

https://bento.page/slides/ 这个在线 demo 里，翻页时会有共享元素的 transition 过渡，看着很舒服

---

### 方案 1：浏览器原生 View Transitions API（官方内置）

Slidev 原生支持 `transition: view-transition` 模式，底层直接调用浏览器 View Transitions API，**天然支持跨页面共享元素动画**[Slidev](https://sli.dev/guide/animations?f_link_type=f_linkinlinenote&flow_extra=eyJpbmxpbmVfZGlzcGxheV9wb3NpdGlvbiI6MCwiZG9jX3Bvc2l0aW9uIjowLCJkb2NfaWQiOiI0ZDc0ZWYwODkyMDc1YjQ1LTU0YjczNWU4MmM2N2JiZTgifQ%3D%3D)。

- 做法：
  1. 全局开启：`transition: view-transition`
  2. 给前后两页中对应的元素，设置同一个 `view-transition-name` CSS 属性
  3. 页面切换时，浏览器会自动完成位置、大小、形状的平滑 Morph 过渡
- 优势：零 JS 代码、浏览器原生渲染、性能最优
- 兼容性：Chrome/Edge/Safari 18.2+ 均已支持

---

### 方案 2：GSAP Magic Move（兼容性更强）

使用 `slidev-addon-gsap` 插件，它自带**跨幻灯片 Morph 能力**：

- 做法：给相邻两页的对应元素添加同一个 `data-morph="key"` 属性，切换时元素会自动从上一页的位置平滑飞变到下一页的位置[npm](https://www.npmjs.com/package/slidev-addon-gsap?f_link_type=f_linkinlinenote&flow_extra=eyJpbmxpbmVfZGlzcGxheV9wb3NpdGlvbiI6MCwiZG9jX3Bvc2l0aW9uIjowLCJkb2NfaWQiOiI4M2NjNzczZWFlMTc3NDY3LTRmYzVjOTBlZTlkYTkyNzkifQ%3D%3D)
- 优势：不依赖浏览器 API，兼容性更好；可自定义时长、缓动曲线，还能叠加其他动画效果
- 成本：安装插件 + 给元素加一个属性，几乎零开发量

---

# Anime.js 官网滚动 3D 视差效果

---

Anime.js 已经有 Slidev 官方适配插件 `@slidev/addon-anime`，可以无缝接入，直接在 Markdown 和自定义组件中使用全套 Anime.js 能力[Slidev](https://sli.dev/guide/animations?f_link_type=f_linkinlinenote&flow_extra=eyJpbmxpbmVfZGlzcGxheV9wb3NpdGlvbiI6MCwiZG9jX3Bvc2l0aW9uIjowLCJkb2NfaWQiOiI0ZDc0ZWYwODkyMDc1YjQ1LTU0YjczNWU4MmM2N2JiZTgifQ%3D%3D)。

---

### 实现方式

1. 安装官方插件 `@slidev/addon-anime`，自动注入 Anime.js 引擎和 `v-anime` 指令
2. 实现滚动 3D 视差：
   - 用 Anime.js v5 自带的 `onScroll`（Scroll Observer）监听滚动容器
   - 给元素绑定 3D 变换属性（`rotateX`/`rotateY`、`translateZ`、`scale`），属性值随滚动量动态变化，即可复刻官网那种滚动时元素立体浮动、分层渐入的效果
3. 如果需要长滚动式演示，可以自定义一个滚动布局组件，把内容放在可滚动容器内，再绑定滚动动画即可

---

### 额外能力

官方插件还深度整合了 Slidev 原生能力：

- 支持 `v-anime` 声明式写入场、分步点击动画
- 完整支持文字打散、SVG 路径绘制、形状形变等 Anime.js 全特性
- 和 Slidev 的 `v-click` 分步显示机制完美联动

---