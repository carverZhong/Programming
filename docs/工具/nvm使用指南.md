## nvm使用指南
nvm是个优秀的Node版本管理工具。非常适合多项目要求不同的Node版本，使用nvm便捷切换。

### 安装
```bash
brew install nvm
```
### 常用命令
```bash
# 查看可安装的 Node.js 版本
nvm ls-remote
# 安装指定版本的 Node.js
nvm install <version>
# 卸载指定版本的 Node.js
nvm uninstall <version>

# 查看已安装的 Node.js 版本
nvm ls
# 切换 Node.js 版本
nvm use <version>
# 设置默认 Node.js 版本
nvm alias default <version>
# 查看当前使用的 Node.js 版本
nvm current
```