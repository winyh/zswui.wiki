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

12. 安装html-webpack-plugin, clean-webpack-plugin, extract-text-webpack-plugin(它会将所有的入口 chunk(entry chunks)中引用的 *.css，移动到独立分离的 CSS 文件)插件，配置到webpack.config.js文件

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

16. 安装处理字体和图标svg|png 等文件的库
配置项查看 package.json
```
npm install file-loader url-loader --save-dev
```

17. 安装 @babel/plugin-proposal-class-properties 解析 ES6 箭头函数
```
cnpm  i @babel/plugin-proposal-class-properties --save-dev
```

### package.json 字段含义
1. name 包名，如果有重名可以添加 scoped 前缀,例如（@winyh/zswui）
2. verson 版本号，每次发布版本前需要递增修改版本号
3. description 包简介。
4. private 是否私有。一定要设置为 false
5. main 项目入口。
6. directorities 描述模块的结构,暂时可以忽略。
7. scripts 执行脚本，可以在这里添加自定义的执行脚本。
8. registory 仓库地址，设置代码所在仓库地址。
9. keywords 关键字，设置仓库的关键字，方便检索。
10. author 作者，可以输入作者名称。
11. license 许可协议。
12. bugs 提交地址。
13. homepage 项目主页。
14. devDependencies 开发环境依赖包记录。

### 发布到npm
1. 修改 version 版本号，npm 发布版本时，会向上叠加（v0.0.1 -> v0.0.2)。发布前不修改版本号会报错。
2. 执行 npm login 登录 npm 账户（需要先在官网注册npm账号）。
3. 执行 npm publish 发布最新版本。（发布成功后一般注册邮箱会收到发布版本的消息）。


### package.json
```
const HtmlWebpackPlugin = require('html-webpack-plugin');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const ExtractTextPlugin = require("extract-text-webpack-plugin");
const webpack = require('webpack');
const path = require('path');

module.exports = {
    mode: 'development',
    entry: path.join(__dirname, "../src/components/index.js"),
    output: {
        filename: 'zswui.js',
        path: path.resolve(__dirname, '../lib'),
        library: 'zswui',
        libraryTarget: 'umd',
    },
    module: {
        rules: [
            {
                test: /\.css$/,
                use: ['style-loader', 'css-loader']
            },
            {
                test: /\.less$/,
                use: ExtractTextPlugin.extract({
                    fallback: 'style-loader',
                    use: ['css-loader', 'less-loader']
                })
            },
            {
                test: /\.scss$/,
                use: ExtractTextPlugin.extract({
                    fallback: 'style-loader',
                    use: ['css-loader', 'sass-loader']
                })
            },
            {
                test: /\.(png|jpg|gif|svg)$/,
                use: [
                  {
                    loader: 'url-loader',
                    options: {
                      limit: 8192
                    }
                  }
                ]
            },
            {
                test: /\.(png|jpg|gif|svg|woff|woff2|eot|otf|ttf)$/,
                use: [
                  {
                    loader: 'file-loader',
                    options: {}
                  }
                ]
            },
            {
                test: /\.(js|jsx)$/,
                exclude: /node_modules/,
                loader: "babel-loader"
            }
        ],
    },
    plugins: [
        new webpack.NamedModulesPlugin(),
        new webpack.HotModuleReplacementPlugin(),
        new ExtractTextPlugin('zswui.css'),
        new CleanWebpackPlugin(),
        new HtmlWebpackPlugin({
            title: 'lib发布',
            template: path.join(__dirname, '../public/index.html')
        })
    ]
}
```

### FAQ
Q1:Tapable.plugin is deprecated. Use new API on `.hooks` instead

A1:extract-text-webpack-plugin目前版本不支持webpack4, 解决办法：npm install extract-text-webpack-plugin@next

Q2:npm publish 会报错

A2:可能原因：修改package.json文件，配置 "private": false 设置当前组件库为非私有的。
