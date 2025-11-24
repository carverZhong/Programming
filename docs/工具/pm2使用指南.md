## pm2使用指南
pm2是个nodejs进程管理工具，能够帮助开发者轻松的管理和监控应用进程。

### 安装
```bash
npm install pm2 -g
```

### 基本使用
```bash
# 启动一个应用
pm2 start app.js
# 启动一个应用并别名
pm2 start app.js --name "my-app"
# 查看运行中的应用
pm2 list
# 停止指定应用
pm2 stop my-app
# 重启指定应用
pm2 restart my-app
# 查看日志
pm2 logs
# 清空日志
pm2 flush
# 监控应用CPU和内存使用情况
pm2 monit
```

### 控制命令
```bash
# 开机自启动
pm2 startup
# 取消开机重启
pm2 unstartup launchd
# 保存当前应用列表
pm2 save
```

