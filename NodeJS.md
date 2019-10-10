# 一、安装
### 1. Ubuntu安装
```bash
# 查询版本
apt-get install -y apt-show-versions
apt-show-versions -a nodejs
# 安装
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
apt-get install nodejs=8.16.1-1nodesource1
# 最新版本
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
apt-get install nodejs
#查看状态
node -v
npm -v
#设置镜像
npm config set registry https://registry.npm.taobao.org
```