`passwd`：修改用户账户的登录密码。

```bash
# 修改当前用户自己的密码
passwd

# 修改指定用户的密码（需 root 权限）
sudo passwd alice

# 锁定用户账户，禁止其登录
sudo passwd -l bob

# 解锁被锁定的用户账户
sudo passwd -u bob
```

- `-l`：锁定用户账户，使其无法登录。
- `-u`：解锁已锁定的用户账户。
- `-d`：删除账户密码，使其免密登录（不安全）。
- `-e`：强制用户在下次登录时立即修改密码。
