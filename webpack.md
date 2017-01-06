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

## Foo

## Bar
