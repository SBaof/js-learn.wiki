## 安装

* 全局安装: `npm install webpack -g`

## 基本使用


* 查看帮助

    ```
    webpack -h
    ```

* 命令行方式打包`js/entry.js`并生成`bundle.js`

    ```
    webpack js/entry.js bundle.js
    ```

* 使用配置文件：*webpack.config.js*，在项目根目录创建文件 & 输入相关配置

    ```
    module.exports = {
	    devtool: "sourcemap",
	    entry: "./js/entry.js",    // 待打包文件
	    output: {
		    filename: "bundle.js"  // 输出文件
	    }
    };
    ```

* 当项目中配置好*webpack.config.js*文件之后，直接在项目根目录使用命令`webpack`即可

## 使用loader (anything to Js)

* 用途
    * 其他语言编译到Js
    * 对代码细节微调
    * 校验 & 压缩
    * 打包

* 示例：
    * 使用`style-loader` & `css-loader`将样式文件编译到`bundle.js`中

    ```
    # 安装css-loader style-loader

    npm install css-loader style-loader --save-dev
    ```

    ```
    # 相关配置

    module: {
        loaders: [
            {
                test: /\.css$/,             // test的值为正则表达式，当匹配符合是启用
                loader: "style!css"         // 指定使用的loader，多个loader使用`!`分割
                // loader: ['style', 'css'] // 使用数组指定需要的loader
            }
        ]
    }
    ```

    * 使用`babel`编译`ES6`

    ```
    # 安装相关loader

    npm install babel-core babel-loader babel-plugin-transform-runtime babel-preset-es2015 babel-preset-stage-0 babel-runtime  --save-dev
    ```

    ```
    # 相关配置

    module: {
        loaders: [
            {
                test: /\.css$/,             // css文件编译相关配置
                loader: "style!css"
            },
            {
            	test: /\.js$/,              // 正则，同上
            	loader: "babel",            // 指定使用的loader
            	exclude: /node_modules/     // 指定忽略的文件，提高执行效率
            }
        ]
  	},
  	babel: {                                // babel相关配置
  		presets: ['es2015', 'stage-0'],
  		plugins: ['transform-runtime']
  	}
    ```

[参考](https://webpack.toobug.net/zh-cn/chapter4/using-loaders.html)

## Bar
