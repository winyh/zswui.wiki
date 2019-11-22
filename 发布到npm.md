### 新建目录 zswui
1. 进入到zswui目录执行npm init命令初始化项目。根据提示信息填充配置package.json文件。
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

9. 安装 env-preset

```
npm install @babel/preset-env --save-dev
```

10. 安装编译jsx语法的库

```
npm install --save-dev @babel/preset-react
```

11. 根目录创建并配置.babelrc文件
```
{
    "presets": [
        "@babel/preset-env",
        "@babel/preset-react"
    ]
}
```

12. 安装html-webpack-plugin, clean-webpack-plugin, extract-text-webpack-plugin插件，配置到webpack.config.js文件

```
npm install  html-webpack-plugin clean-webpack-plugin extract-text-webpack-plugin  --save-dev
```

13. 安装 react 相关的包

```
npm i react react-dom --save-dev
```

14. 安装 webpack-dev-server 作为本地开发环境
```
npm  i webpack-dev-server -g
```

15. 安装 sass, less处理库
```
npm install style-loader css-loader less-loader less  sass-loader node-sass --save-dev 
``` 
