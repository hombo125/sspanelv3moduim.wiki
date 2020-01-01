本教程转载自VINGA的博客，已获作者授权

市面上有很多一键部署sspanel v3 mod的脚本。但又不太好使。可以有使用条件。而且安装时间也比较长。于是做了个docker。利用HyperApp可一键解决

更新记录
2018.07.27：修复了一个由sed导致的严重bug。目前已经修复。新的已经上传。为大家带来不便非常抱歉。已知bug会引发如下问题：
NODE_ID> 100时错乱
MYSQL_PORT = 33066时错乱
2018.07.23：修改了dockerfile中替代变量的值并更新了新的副本。新的替换变量在重置中已经提供。也可以在我的GitHub仓库中查看
2018.02.26：可移除的db分支，更新了另外的：增加了单端口限速补丁以及增强了补充健壮性。
2018.02.18：完全重新合并。合并了latest和db替代。现在完全使用原版赵大魔改ssr的环境变量。具体设置看文章。注意!!!需要根据新版本的环境变量进行修改!!不予向后兼容!!
2017.12.29：通过重新调整参数-restart = always来提高稳定性。请自行在选项中增加。
2017.12.18：压缩了叠加。
2017.11.21：增加glzjinmod的链接方式
环境变量
NODE_ID=0                     
SPEEDTEST=6                   
CLOUDSAFE=0                   
AUTOEXEC=0                    
ANTISSATTACK=0                
MU_SUFFIX=zhaoj.in            
MU_REGEX=%5m%id.%suffix       
API_INTERFACE=modwebapi       
WEBAPI_URL=https://zhaoj.in   
WEBAPI_TOKEN=glzjin           
MYSQL_HOST=127.0.0.1          
MYSQL_PORT=3306               
MYSQL_USER=ss                 
MYSQL_PASS=ss                 
MYSQL_DB=shadowsocks          
REDIRECT=github.com           
FAST_OPEN=fals
普通配置：
安装docker

docker version > /dev/null || curl -fsSL get.docker.com | bash
service docker restart
webapi方式对接：

docker run -d --name=ssrmu -e NODE_ID=节点ID -e API_INTERFACE=modwebapi -e WEBAPI_URL=需要对接的地址 -e WEBAPI_TOKEN=前端设置的token --network=host --log-opt max-size=50m --log-opt max-file=3 --restart=always fanvinga/docker-ssrmu
数据库方式对接：

docker run -d --name=ssrmu -e NODE_ID=节点ID -e API_INTERFACE=glzjinmod -e MYSQL_HOST=MYSQL地址 -e MYSQL_USER=mysql用户名 -e MYSQL_DB=数据库名 -e MYSQL_PASS=数据库密码 --network=host --log-opt max-size=50m --log-opt max-file=3 --restart=always fanvinga/docker-ssrmu
这样就对接完成了，如果对接不成功，可以查看log进行排错（见下方docker常见命令）

使用HyperApp进行配置（仅IOS）
转到商店页面。找到Docker Image然后选择服务器和保存进入配置界面
请完全按照下图配置进行填写！
应用设置名称	内容
图片	fanvinga / docker-ssrmu
选件	-e环境变量名称=你需要的值-e环境变量名称=你需要的值--network = host --restart = always
命令	
精氨酸	
保存和进行安装。
现在的ssrmu完全完全复刻出userapiconfig.py和user-config.json文件里面的所有常见配置选项。只需要使用-e的映射方式。参考相关格式进行填充即可
注意最后两个变量REDIRECT和FAST_OPEN是user-config.json里面的。如果不知道应该改成什么值。保持替换就行
注意REDIRECT的可能形式为*:80#127.0.0.1:2333。*:80#127.0.0.1:2333直接填充-e REDIRECT = 即可
docker常用命令
docker container ls
#查看所有正在运行的 docker 
docker logs -f dockername
#查看选定 docker 的 log
docker rm -f dockername
#删除指定 docker
docker system df
#查看容器使用的磁盘空间
docker system prune -a
#对 docker 进行全面垃圾回收
