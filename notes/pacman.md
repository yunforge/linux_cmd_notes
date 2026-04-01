- [pacman-ArchWiki](https://wiki.archlinuxcn.org/wiki/Pacman)
- [镜像源-ArchWiki](https://wiki.archlinuxcn.org/wiki/%E9%95%9C%E5%83%8F%E6%BA%90)

```bash
# 1. 搜索软件包：在包仓库搜索某个软件包
sudo pacman -Ss <serach_term>
# 2. 显示包信息
sudo pacman -Qi <package_name>
# 3. 安装一个软件包
sudo pacman -S <package_name>
# 4. 删除一个软件包，保留配置文件
sudo pacman -R <package_name>
# 5. 删除一个软件包，删除所有配置文件
sudo pacman -Rns <package_name>
# 6. 列出所有已安装的软件包
sudo pacman -Q
# 7. 删除未安装的包缓存
sudo pacman -Sc
# 8. 删除所有缓存文件
sudo pacman -Scc
# 9. 同步软件包数据库：从镜像服务器获取最新的软件包信息，但不安装任何更新
sudo pacman -Sy
# 10. 强制刷新软件包数据库：强制重新下载所有软件包数据库，忽略本地缓存的时间戳
sudo pacman -Syy
# ✅（推荐）11. 完整的系统更新：先更新软件包列表，然后升级所有可用的软件包到最新版本
sudo pacman -Syu
```

- `​-S`​：同步、安装、升级软件包
- ​`-R`​：移除软件包
- ​`-Q`​：查询已安装软件包
- ​`-Ss`​：搜索软件包
- ​`-y`​：下载最新的软件包数据库
- ​`-yy`​：强制刷新，即便软件包数据库看起来上最新的
- ​`-yu`​：升级所有已安装的软件包
- ​`-Sc`​：清理缓存
- ​`-Qi`​：查询软件包信息