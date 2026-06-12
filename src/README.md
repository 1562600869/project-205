# `.nav-collapse` 响应式导航按钮 · CSS 使用文档

`.nav-collapse` 是响应式导航栏在**移动端**显示的折叠（汉堡）按钮。点击它即可展开/收起菜单列表，并附带平滑的**展开动画**与**图标变换动画**。整套交互使用纯 CSS（checkbox hack）实现，无需 JavaScript。

---

## 1. 快速开始

文件清单：

| 文件 | 说明 |
| --- | --- |
| `index.html` | 可直接运行的演示页面 |
| `style.css` | 导航栏与 `.nav-collapse` 按钮的全部样式 |
| `README.md` | 本文档 |

运行方式：用浏览器直接打开 `index.html` 即可。将窗口宽度调整到 **768px 以下**（或使用开发者工具的设备模拟）以查看移动端按钮与展开动画。

---

## 2. HTML 结构

`.nav-collapse` 依赖一个隐藏的复选框 `.nav-toggle-checkbox` 来记录“展开/收起”状态。三者的 DOM 顺序很重要：复选框必须排在 `.nav-collapse` 与 `.nav-menu` **之前**，这样兄弟选择器 `~` 才能生效。

```html
<nav class="navbar">
  <a class="navbar-brand" href="#">MySite</a>

  <!-- 状态开关：隐藏的复选框 -->
  <input type="checkbox" id="nav-toggle" class="nav-toggle-checkbox">

  <!-- .nav-collapse 按钮：仅移动端可见，包含三条横杠 -->
  <label for="nav-toggle" class="nav-collapse" aria-label="展开/收起导航菜单">
    <span class="nav-collapse-bar"></span>
    <span class="nav-collapse-bar"></span>
    <span class="nav-collapse-bar"></span>
  </label>

  <!-- 菜单列表 -->
  <ul class="nav-menu">
    <li><a href="#">首页</a></li>
    <li><a href="#">产品</a></li>
    <!-- ... -->
  </ul>
</nav>
```

`<label for="nav-toggle">` 与复选框的 `id` 绑定，因此点击按钮等价于勾选/取消复选框，无需任何脚本。

---

## 3. 移动端显示

桌面端 `.nav-collapse` 处于隐藏状态（`display: none`），菜单以横向一行呈现。当视口宽度 **≤ 768px** 时，媒体查询接管布局：

```css
/* 桌面端：按钮隐藏 */
.nav-collapse {
  display: none;
  flex-direction: column;
  justify-content: space-between;
  width: 28px;
  height: 22px;
  cursor: pointer;
}

/* 移动端：显示按钮 */
@media (max-width: 768px) {
  .nav-collapse { display: flex; }
}
```

在移动端：

- `.nav-collapse` 显示为右上角的**汉堡图标**（三条横杠），由 `margin-right: auto` 作用在 `.navbar-brand` 上将其推至右侧；
- `.nav-menu` 改为**纵向堆叠**并占满整行（`flex-basis: 100%`），默认收起（`max-height: 0`）。

断点阈值在变量 `--nav-breakpoint`（默认 `768px`）中标注，修改媒体查询的 `max-width` 即可调整移动端的触发宽度。

---

## 4. 点击展开：样式与动画

### 4.1 菜单展开动画

菜单的收起/展开通过 `max-height` 过渡实现。收起时 `max-height: 0` 且 `overflow: hidden`；当复选框被勾选（即按钮被点击）时，相邻的 `.nav-menu` 的 `max-height` 被放大到设定值，从而产生**自上而下滑出**的展开动画。

```css
@media (max-width: 768px) {
  .nav-menu {
    flex-direction: column;
    flex-basis: 100%;
    max-height: 0;                 /* 收起状态 */
    overflow: hidden;
    transition: max-height var(--nav-anim-duration) ease;  /* 展开动画 */
  }

  /* 勾选 == 展开 */
  .nav-toggle-checkbox:checked ~ .nav-menu {
    max-height: var(--nav-menu-max-height);
  }
}
```

> 提示：`--nav-menu-max-height`（默认 `320px`）需设置为**大于菜单完全展开后的真实高度**，否则菜单底部会被裁掉。若菜单项较多，请适当调大该值。

### 4.2 按钮图标动画（汉堡 → ✕）

展开时，三条横杠会变换为一个“✕”：上下两条平移并旋转 ±45°，中间一条淡出。

```css
.nav-collapse-bar {
  width: 100%;
  height: 3px;
  background: var(--nav-fg);
  transition:
    transform var(--nav-anim-duration) ease,
    opacity   var(--nav-anim-duration) ease;
}

@media (max-width: 768px) {
  .nav-toggle-checkbox:checked ~ .nav-collapse .nav-collapse-bar:nth-child(1) {
    transform: translateY(9.5px) rotate(45deg);
  }
  .nav-toggle-checkbox:checked ~ .nav-collapse .nav-collapse-bar:nth-child(2) {
    opacity: 0;
  }
  .nav-toggle-checkbox:checked ~ .nav-collapse .nav-collapse-bar:nth-child(3) {
    transform: translateY(-9.5px) rotate(-45deg);
  }
}
```

平移量 `9.5px` 与按钮高度（`22px`）及横杠间距相关：在 `22px` 高、`space-between` 排布、每条 `3px` 的前提下，上下两条各需移动 `9.5px` 才能在中线交汇成 ✕。若改变按钮尺寸，请按比例调整该值。

再次点击按钮时复选框取消勾选，菜单与图标按相同时长反向过渡，回到收起状态。

---

## 5. 自定义

所有可调参数集中在 `:root` 的 CSS 变量中：

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `--nav-bg` | `#1f2933` | 导航栏背景色 |
| `--nav-fg` | `#f5f7fa` | 文字与横杠颜色 |
| `--nav-accent` | `#3b82f6` | 链接 hover 强调色 |
| `--nav-breakpoint` | `768px` | 移动端阈值（标注用，需同步修改媒体查询） |
| `--nav-anim-duration` | `0.35s` | 展开与图标动画时长 |
| `--nav-menu-max-height` | `320px` | 展开动画的目标高度上限 |

示例——改为更快的动画与更浅的主题：

```css
:root {
  --nav-bg: #ffffff;
  --nav-fg: #1f2933;
  --nav-anim-duration: 0.2s;
}
```

---

## 6. 浏览器兼容性

依赖 Flexbox、CSS 变量、`:checked` 与兄弟选择器 `~`，在所有现代浏览器（Chrome / Firefox / Safari / Edge）中均受支持。
