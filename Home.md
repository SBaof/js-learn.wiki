## 项目初始结构

```
├── bundle.js           // 使用`webpack`打包生成的文件
├── index.html
├── js
│   ├── entry.js        // 入口文件
│   ├── module-one.js   // 依赖文件
│   └── module-two.js   // 依赖文件
├── style               // 相关样式
│   └── main.css
```

### 为项目添加其他`Js`依赖库

* 创建**package.json**文件:

    ```
    cd /path/to/project && npm init
    ```

* 添加**jquery**:

    ```
    npm install jquery --save-dev
    ```

### [webpack相关](./webpack)

### [ES6相关](./es6)

### [Scss相关](./scss)
