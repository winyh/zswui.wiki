### 新建目录 zswui
1. 进入到zswui目录执行npm init命令初始化项目。根据提示信息填充将会生成的package.json文件。
2. 在zswui目录下新建config目录，存放webpack配置。
3. 在config文件夹下新建webpack.config.js打包配置文件。
4. 新建README.md项目说明文件。
5. 新建.gitignore项目忽略文件。
6. 安装webpack用于编译JavaScript模块。

```npm install webpack webpack-cli --save-dev```

7. 安装 babel 相关的编译库，将Javascript代码转换成 浏览器兼容的代码。

```npm install babel-loader @babel/core --save-dev```

8. 给webpack.config.js配置babel-loader解析信息。 

```
module: {
        rules: [
            { test: /\.js$/, exclude: /node_modules/, loader: "babel-loader" }
        ]
}
```