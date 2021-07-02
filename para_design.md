# pd docker部署8000步骤



（部署测试端口 web 10000 ，mysql  10306，redis  10379）

*******

1. 移除原来的product8000上的代码：

   * rm -r extension_parametric_design

2. 克隆 release分支代码 ：

   * git clone -b release_v0.1.1 https://github.com/jaid-cn/extension_parametric_design.git

3. 修改配置文件：

   * uwsgi.ini文件：http=0.0.0.0:9000 修改为 http=0.0.0.0:8000

   * requerments.txt文件：增加uwsgi库   uwsgi==2.0.19.1

   * docker-compose.yml文件: 

     * 服务器名必须更改（不能与9000重复）
       * redis9379  ====>  redis6379
       * db9306      ====>  db3306
       * web9000   ====>   web8000
     * container_name
       * redis_9379 ====>  redis_6379
       * db_9306     ====>  db_3306
       * su_9000      ====>  su_8000
     * port
       * "9379:6379" ====>"6379:6379"
       * "9306:3306"====>"3306:3306"
       * "9000:9000"====>"8000:8000"
     * links&depends_on
       * db9306     ====> db3306
       * redis9379 ====> redis6379

   * config.py文件：

     * 注释loacaldb mysql ,释放 mysql,更改port 端口号为3306 ，更改redis_local_base 端口号为6379

4. 生成docker images

   * docker-compose build

5. 启动镜像

   * docker-compose -p projectname(要与其他的project不一致) up -d

6. 初始化数据库表

   * python3 manage.py drop_db
   * python3 manage.py create_db

7. **修改企业微信应用中后台管理应用回调域名为8000，重新build前端界面**

8. copy 后台管理前端界面的build 到 server目录

9. 使用Navicat将数据表内容导入8000数据库

   * so.sql
   * su_version.sql
   * sutoolitems.sql
   * itemcategory.sql

11. 将tool图片信息和准备好的components copy到repo目录中
12. 给予logs目录至少读写权限

    * chmod 777 -R app/server/logs/
13. 重启容器

    * docker-compose -p projectname restart
14. 修改企业微信扫码登录前端login.html中callback端口号为8000
15. 删除原来9000上的qywx容器与镜像

    * docker rm -f 6d8d70344ece
    * docker rmi qywx9000
16. 重新build qywx镜像
    * docker build -t "qywx_8000" .
17. 启动qywx镜像

    * docker run -p5000:5000 -d qywx_8000
18. 最终重启容器

    * docker-compose -p projectname restart
19. done！

