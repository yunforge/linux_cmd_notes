```bash
# 搜索软件包
apt search "midnight commander"
# 安装指定软件包
sudo apt install <package_name>

# 更新软件包列表，以确保获取到的是最新的软件包版本
sudo apt update
# 升级系统中所有已经安装的软件包到最新版本
sudo apt upgrade
# 全面升级（升级软件包、删除旧的、无用的软件包）
sudo apt full-upgrade

# 卸载一个软件包
sudo apt remove <package_name>
# 卸载一个软件包并删除软件包的配置文件
sudo apt remove --purge <package_name>
# 清除无用的软件包
sudo apt autoremove
```
