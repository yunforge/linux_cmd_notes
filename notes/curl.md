**功能**：在终端基于 URL 协议传输数据，支持 HTTP、HTTPS、FTP、SFTP 等多种协议。
**基本语法**：`curl [选项] URL`

## 常用选项

- `-I`（`--head`）：（HTTP、FTP、FILE）仅获取标头。

  - HTTP 服务器具有命令 HEAD，它只用于获取文档的标头。
  - 用于 FILE 或 FTP 文件，curl 仅显示文件大小和最后的修改时间。
- `-s`（`--silent`）：静默执行模式，不显示进度条或错误信息。