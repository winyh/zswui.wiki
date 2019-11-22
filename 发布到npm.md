### 新建目录 zswui
1. 进入到 `zswui`目录执行 `npm init` 命令初始化项目。根据提示信息填充将会生成的package.json文件。
2. 在 `zswui` 目录下新建 `config` 目录，存放 `webpack` 配置。
3. 在 `config` 文件夹下新建 `webpack.config.js` 打包配置文件。
4. 新建 `README.md` 项目说明文件。
5. 新建 `.gitignore` 项目忽略文件。
6. 安装 `webpack` 用于编译 `JavaScript` 模块。

```npm install webpack webpack-cli --save-dev```

7. 安装 babel 相关的编译库，将Javascript代码转换成 浏览器兼容的代码。

```npm install babel-loader @babel/core --save-dev```

8. 给 `webpack.config.js` 配置 `babel-loader` 解析信息。 

```
module: {
        rules: [
            { test: /\.js$/, exclude: /node_modules/, loader: "babel-loader" }
        ]
}
```