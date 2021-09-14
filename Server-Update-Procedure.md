### Server Update Procedure (10000端口)

1. 从github同步最新代码(framework 分支)

   ```git
   git pull
   ```

2. 修改.env 中各个IMAGE_TAG与CONTAINER_NAME,避免与之前的镜像与容器同名冲突

3. 重新构建镜像

   ```docker
   docker-compose build
   ```

4. stop 之前启动的镜像

   ```docker
   docker-compose -p server10000 stop
   ```

5. 启动新构建的镜像并重命名

   ```docker
   docker-compose -p server10000-010 up -d
   ```

6. 数据库迁移同步

   ```python
   python3 manage.py db migrate -m "Upgrade Server 010"
   python3 manage.py db upgrade
   ```

7. 静态资源更新(如有更新):

   1. 前端资源更新,替换static 与 template 文件夹内容;
   2. 企业微信扫码界面更新,替换compose/qywx/下static 与 template 文件夹内容.

8. 重启服务器

   ```docker
   docker-compose -p server10000-010 restart