阅读index.js源码

我来为你详细讲解 loader.pitch 的逻辑：

  什么是 Pitch 阶段？

  在 Webpack loader 链中，loader 的执行分为两个阶段：
  1. Pitch 阶段：从右到左执行 loader 的 pitch 方法
  2. Normal 阶段：从左到右执行 loader 的正常方法

  Style Loader 的 Pitch 逻辑分析

  1. CSS 实验性功能检查 (第40-58行)

  if (this._compiler && this._compiler.options.experiments && this._compiler.options.experiments.css) {
    // 发出警告并返回
  }
  - 检查是否启用了 Webpack 的 CSS 实验性功能
  - 如果启用了，发出警告并停止执行，因为与 style-loader 冲突

  2. 配置选项处理 (第60-77行)

  const options = this.getOptions(schema);
  const injectType = options.injectType || "styleTag";
  const esModule = typeof options.esModule !== "undefined" ? options.esModule : true;
  const runtimeOptions = {};
  - 获取 loader 配置选项
  - 确定注入类型（默认为 styleTag）
  - 设置 ES 模块支持
  - 准备运行时选项

  3. 注入类型分支处理 (第79-207行)

  A. linkTag 模式 (第80-102行)

  - 生成 <link> 标签来加载 CSS
  - 包含 HMR（热模块替换）支持
  - 返回引入链接 API 的代码

  B. 懒加载模式 (第104-165行)

  包括：lazyStyleTag、lazyAutoStyleTag、lazySingletonStyleTag
  - 提供 use() 和 unuse() 方法
  - 支持引用计数，只有当 refs > 0 时才实际注入样式
  - 适用于需要动态加载/卸载样式的场景

  C. 普通模式 (第167-206行)

  包括：styleTag、autoStyleTag、singletonStyleTag
  - 直接注入样式到页面
  - singleton 模式确保只有一个 style 标签
  - auto 模式会自动检测 IE 浏览器并使用相应的 DOM API

  核心特点

  1. 代码生成：pitch 阶段生成运行时 JavaScript 代码，这些代码负责将 CSS 注入到页面
  2. 模块化支持：通过 esModule 选项支持 ES 模块和 CommonJS
  3. HMR 支持：当启用热模块替换时，生成相应的 HMR 代码
  4. 灵活的注入策略：支持多种 CSS 注入方式以适应不同场景
  5. 运行时配置：将 loader 配置转换为运行时选项，传递给注入逻辑

  这个 pitch 方法的核心作用是生成将 CSS 注入到页面的 JavaScript 代码，而不是处理 CSS 内容本身。
