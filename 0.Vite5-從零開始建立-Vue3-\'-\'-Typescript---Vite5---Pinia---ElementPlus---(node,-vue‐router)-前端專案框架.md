# 安裝 Nodejs v18.14.0 以上

# 安裝 pnpm

```
npm install pnpm -g
```

# 透過 Vite 建立 Vue3 + Typescript 專案 (vite project template: vue-ts)

```
pnpm create vite@latest [vite-vue-ts-project-name] -- --template vue-ts
```

# 安裝與設置 vue-router

## 安裝

```
pnpm add vue-router@4
```

## 設置

### 新增目錄與檔案 ./src/router/index.ts

```typescript
// router/index.ts 文件
import { createRouter, createWebHashHistory, RouterOptions, Router, RouteRecordRaw } from 'vue-router'
//由于router的API默认使用了类型进行初始化，内部包含类型定义，所以本文内部代码中的所有数据类型是可以省略的
//RouterRecordRaw是路由组件对象
const routes: RouteRecordRaw[] = [
 { path: '/home', name: 'Home', component: () => import('../views/Home.vue') },
 { path: '/my', name: 'My', component: () => import('../views/My.vue') },
]

// RouterOptions是路由选项类型
const options: RouterOptions = {
 history: createWebHashHistory(),
 routes,
}

// Router是路由对象类型
const router: Router = createRouter(options)
// 揭露 router plugin 給 app.use
export default router
```

### 修改 main.ts

```typescript
import router from './router'

createApp(App).use(router)
```

