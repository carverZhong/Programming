## HomeBrew安装openjdk

Mac上有HomeBrew真是帮了大忙，可以不用管好多繁琐的软件安装，敲敲命令即可。

### 安装openjdk

```bash
# 查询openjdk的版本
brew search openjdk
# 安装指定版本
brew install openjdk@8
```

### 设置环境变量

在``~/.zshrc``中配置：

```
export JAVA_HOME="$(brew --prefix)/opt/openjdk@11"
```
