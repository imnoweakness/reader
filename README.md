# 局域网私有阅览室
- 支持以下格式文件阅读：
-  ".txt", ".md", ".log", ".csv", ".html", ".htm",
-  ".srt", ".lrc", ".json", ".ini", ".cfg",
-  ".epub", ".chm", ".mobi", ".azw3有限支持", ".pdf",
# Docker run
docker run -d \
  --name=Reader \
  --net host \
  -v /reader/books:/books:ro 挂载/reader/books文档源可自定义挂载目录 \
  --restart unless-stopped \
  Demonking/reader:latest
# 局域网访问：
- 如部署在局域网docker
- 你的局域网ip:8080 访问畅读
# 预览图：
<img width="1651" height="143" alt="4" src="https://github.com/user-attachments/assets/65a172ac-61d5-4fc6-ad7b-9b3b50c72cf2" />
<img width="1666" height="949" alt="3" src="https://github.com/user-attachments/assets/79959b0e-8633-4a79-a33e-d0715e47d4a0" />
<img width="1661" height="957" alt="2" src="https://github.com/user-attachments/assets/9749b2ec-e52f-4ad9-8e27-aa455c6eaa65" />


