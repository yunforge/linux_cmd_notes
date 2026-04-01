Arch Linux AUR（Arch User Repository）是由Arch社区维护的一个包仓库，其中包含了用户贡献的各种软件包。

```bash
# 1. 安装 ysy AUR 助手：用于简化 AUR 软件包安装的工具
sudo pacman -S yay
# 2. 使用 AUR 助手搜索软件包 
yay -Ss <package_name>
# 3. 使用 AUR 助手安装软件包
yay -S <package_name>
# 4. 更新官方仓库和AUR中的所有软件包
yay -Syu
# 5. 删除一个 AUR 软件包及其所有依赖
yay -Rns <package_name>
# 6. 清理 AUR 安装包缓存
yay -Yc
```