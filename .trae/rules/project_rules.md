# 一、核心项目规则

## 1.目录结构规范

```bash
vue-vben-admin/
├── apps/
│   └── web-naive/          # 主要开发的应用
│       ├── src/
│       │   ├── assets/      # 静态资源
│       │   ├── libs/        # 工具库核心
│       │   ├── views/       # 页面
│       │   ├── store/       # 状态管理
│       │   ├── router/      # 路由
│       │   └── main.ts      # 入口
│       ├── index.html
│       └── package.json
│
├── packages/               # 共享的代码（工具函数、常量等）
│
├── turbo.json              # TurboRepo配置
└── package.json


vue-vben-admin/apps/web-naive/src/
├── libs/                  # 工具库核心
│   ├── browser/           # 浏览器相关工具（DOM/Storage/Cookie等）
│   ├── node/              # Node专用工具（文件处理/路径操作等）
│   ├── shared/            # 通用工具（日期/字符串/数据结构等）
│   │   ├── date.ts        # 日期格式化
│   │   ├── string.ts      # 字符串处理
│   │   └── validate.ts    # 校验工具
│   ├── network/           # 新增目录
│   │   ├── request.ts     # axios封装
│   │   └── websocket.ts   # WebSocket封装
│   └── index.ts           # 统一导出入口
├── docs/                  # 工具文档与示例
│   ├── components/        # 示例组件
│   └── views/             # 示例页面
├── playground/            # 本地测试沙盒
└── utils/                 # 项目内部工具（构建脚本等）
```

```bash
 ├── apps/
   │   └── web-naive/          # 主要开发的应用
   │       ├── src/
   │       │   ├── assets/      # 静态资源
   │       │   ├── components/  # 组件
   │       │   ├── pages/       # 页面
   │       │   ├── utils/       # 应用专用的工具函数
   │       │   ├── store/       # 状态管理
   │       │   ├── router/      # 路由
   │       │   └── main.js      # 入口
   │       ├── index.html
   │       └── package.json
   │
   ├── packages/
   │   ├── shared/             # 共享的代码（工具函数、常量等）
   │   │   ├── src/
   │   │   │   ├── utils/      # 共享工具函数
   │   │   │   └── constants/  # 共享常量
   │   │   └── package.json
   │   └── ...                 # 其他共享包
   │
   ├── turbo.json              # TurboRepo配置
   └── package.json
```

## 2.编码规范

- 所有工具函数使用 JSDoc + TypeScript 标注类型和注释
- 工具函数必须是 纯函数（无副作用、不修改输入）
- 文件名：小写短横线命名（format-date.js）
- 导出名：驼峰命名（formatDate）

## 3.质量保证

- 单元测试：使用 Vitest 覆盖核心工具（覆盖率 > 90%）
- 示例驱动：每个工具必须配 Vue 示例组件（放在 /docs）
- 版本管理：遵循 Semantic Versioning（主版本.次版本.修订号）

# 二、优化建议

## 1.构建优化

- 配置 vite.config.js 生成独立工具包：

```js
build: {
  lib: {
    entry: 'src/libs/index.js',
    name: 'trae',
    fileName: 'trae-utils'
  }
}
```

- 使用 Tree-shaking 按需加载（ESM 格式导出）

## 2.文档体验

- 集成 VitePress 或 Storybook 实现交互式文档
- 每个工具页包含：
  - 功能描述
  - 参数说明
  - 代码示例（可复制）
  - 实时预览（嵌入 Vue 组件）

## 3.性能优化

- 使用 Web Workers 封装 CPU 密集型工具（如加密/大数据处理）
- 浏览器工具添加 debounce/throttle 标识（如 resizeObserver）

# 三、功能点

## 基础工具

| 分类   | 示例工具                  | 说明                       |
| ------ | ------------------------- | -------------------------- |
| 日期   | formatTime(time, pattern) | 智能格式化（支持相对时间） |
| 字符串 | truncate(str, maxLen)     | 带省略号的截断             |
| URL    | parseQuery(url)           | 解析 URL 参数为对象        |
| 数据   | deepClone(obj)            | 支持循环引用的深拷贝       |

## 高级工具

1. 加密工具

```js
// src/libs/shared/crypto.js
export function hash(str, algorithm = 'SHA-256') {
  // Web Crypto API 实现
}
```

2. 文件处理

```js
// src/libs/node/file.js
export function imageCompress(file, maxSize = 500) {
  // 压缩图片到指定大小
}
```

3. 调试增强

```js
// src/libs/browser/debug.js
export function debug(name) {
  return process.env.NODE_ENV === 'development'
    ? console.log.bind(console, `[${name}]`)
    : () => {};
}
```

4. Vue 专属工具

```js
// src/libs/browser/vue.js
export function useLocalStorage(key, defaultValue) {
  // 响应式 localStorage 封装
}

export function copyToClipboard(text, successMsg = 'Copied!') {
  // 复制文本 + NaiveUI 通知反馈
}
```

# 四、Git 工作流

1. 分支规则

- main：稳定版本（受保护分支）
- feat/xxx：功能开发分支
- fix/xxx：问题修复分支
- docs/xxx：文档更新分支
- chore/xxx：构建/依赖/工具更新分支

2. 提交规范

```bash
feat(元素): add scrollToTop helper
fix(日期): handle invalid date in formatTime
docs(剪贴板): add clipboard usage example
```

# 五、扩展建议

1. 插件化设计

```js
// 扩展自定义工具
trae.use({
  install: (trae) => {
    trae.prototype.$newMethod = () => { ... }
  }
})
```

# TypeScript配置规则

1. 类型定义规则

- 全局类型：放在 `apps/web-naive/src/types/` 目录
- 模块扩充：使用 `declare module` 或 `*.d.ts` 文件
- 禁止使用 `any`：必须显式定义类型，特殊情况下使用 `unknown` 或 `@ts-ignore`（需注释说明）

1. 类型导出规范

- 每个工具函数/模块必须有明确的输入输出类型
- 使用泛型增强灵活性
- 公共类型放在 `packages/types/` 下共享
  ```bash
  packages/
    └── types/
        ├── user.d.ts
        ├── api.d.ts
        └── index.ts
  ```

# 七、类型文档规则

1. **JSDoc类型标注**

```typescript
/**
 * 格式化日期
 * @param date - 日期对象或时间戳
 * @param pattern - 格式模式 (默认: 'YYYY-MM-DD')
 * @returns 格式化后的字符串
 */
export function formatDate(date: Date | number, pattern?: string): string {
  // ...
}
```

2. **复杂类型说明**

- 使用 `@typedef` 定义复杂类型：
  ```typescript
  /**
   * @typedef {Object} User
   * @property {string} id - 用户ID
   * @property {string} name - 用户名
   */
  ```
  > ### 总结规则
  >
  > 1. **强制类型**：所有代码必须通过类型检查（`noImplicitAny: true`）
  > 2. **分层配置**：TS配置分层管理，应用配置继承根配置
  > 3. **类型共享**：跨项目类型定义在 `packages/types/`
  > 4. **严格校验**：提交和CI流程必须通过类型检查
  > 5. **文档注释**：公开API必须有JSDoc类型注释通
  >
  > 过以上规则，可确保在TurboRepo架构下，`web-naive`应用的类型安全性和可维护性，同时为团队协作提供清晰的类型约束

2. CLI 工具

- 通过 npm create trae-tool 快速生成工具模板
- 自动初始化单元测试和示例文件

3. 在线 Playground

- 用 Vue 实现代码编辑器 + 实时预览（类似 JSFiddle）

> 项目启动建议：
>
> 1. 优先实现 10个高频工具（如日期处理/URL操作/数据转换）
> 2. 搭建基础文档框架
> 3. 配置自动化测试和构建流程
> 4. 每新增一个工具，同步更新文档和测试
