# 安裝 Nodejs v18.14.0 以上

# 安裝 pnpm

```
npm install pnpm -g
```

# 透過 Vite5 建立 Vue3 + Typescript 專案 (vite project template: vue-ts)

```
pnpm create vite@latest [vite-vue-ts-project-name] -- --template vue-ts
```

# 設置 src path alias

## tsconfig.json compilerOptions 區段新增以下設定

```json
    "baseUrl": ".",
    "paths": {
      "/@/*": ["src/*"]
    }
```

## vite.config.ts 修改如下

```typescript
import { defineConfig } from 'vite'
import { resolve } from 'path'; //新增 nodejs path 解析 lib
import vue from '@vitejs/plugin-vue'

//新增路徑解析
const pathResolve = (dir: string) => {
	return resolve(process.cwd(), '.', dir);
};
//新增 alias 設定
const alias: Record<string, string> = {
  '/@': pathResolve('src')
};

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [vue()],
  root: process.cwd(), //新增 root 設定
  resolve: { alias } //新增路徑解析設定
})
```

## 使用範例: 參考以下 ./src/router/index.ts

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
import Home from '/@/views/Home.vue' //使用 alias 的範例
import My from '/@/views/My.vue' //使用 alias 的範例
//由于router的API默认使用了类型进行初始化，内部包含类型定义，所以本文内部代码中的所有数据类型是可以省略的
//RouterRecordRaw是路由组件对象
const routes: RouteRecordRaw[] = [
 { path: '/home', name: 'Home', component: () => Home) },
 { path: '/my', name: 'My', component: () => My) },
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

### 修改 main.ts app.use 初始化 router

```typescript
import router from './router'

createApp(App).use(router)
```

# 安裝與設置 Pinia
## 安裝

```
pnpm add pinia
```

## 設置與使用

### 建立目錄放置 stores 相關程式碼
- src/stores/index.ts Pinia 初始化程式碼

```typescript
import { createPinia } from 'pinia';

// 创建
const pinia = createPinia();

// 导出
export default pinia;
```

- src/stores/counter.ts 範例 store；請注意檔名要與 store 名稱相同，而不是 export 的 name

```typescript
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', { // 檔名是 counter.ts
  state: () => {
    return { count: 0 }
  },
  // could also be defined as
  // state: () => ({ count: 0 })
  getters: {
    double: (state) => state.count * 2,
  },
  actions: {
    increment() {
      this.count++
    },
  },
})
```

### 使用範例
HelloWorld.vue

```typescript
//import { ref } from 'vue' //註解掉這一行
import { useCounterStore } from '/@/stores/counter'
import { storeToRefs } from 'pinia'

//const count = ref(0)
const { count } = storeToRefs(useCounterStore()) //用這一行取代上一行
```
