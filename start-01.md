1. create Dockfile to prepare to create docker image  
   create your application in different language ,such as python ,java etc.   
   docker run -p   to reflect container's port to localport  

   there is docker such as nginx etc. for us to download from public resources.  


2. docker build image to create image  

some commands 👍   :  
docker image ls   
docker container ls  
docker tag  -- 给image设置标签 （一个image可以设置多个标签，这些标签所显示的属性除了ID其它都是一致的。）   
docker stack deploy -c  --可以看到image的多个复制版本，可以进行load-balance等等  

必须在Dockerfile中配置好信息  
Flask : python 的一个流行的框架  
使用python制作的一个hello world应用  。  


今日学习达到了如下目标：  
docker中包含：image，仓库，container，service，tag 对象  
1.创建docker image的基本方法；Dockerfile中指定了所使用的语言类型，启动的文件，工作路径，启动命令等等。   
2.image，container，tag，service之间的关联关系  image 的实例即是container，image可以设置多个标签（tag），service应该是提供某个服务的image，可以使用stack 实现负载均衡； 
3.注册docker hub账号，并可以将自己创建的docker image 的tag上传到docker hub  
4.基本对象都有唯一的ID
5.命令基本上和Linux相同，docker image ls -a ,docker container ls ,docker container stop ,docker image rm , docker service ls 等等。
6.docker push 将创建的image相关的tag 发布到docker hub 上（应该可以如maven一样创建本公司的docker hub ）  
7.docker stack 可以创建相关的分布式应用，并可以将app进行负载均衡 ，创建 docker-compose.yml(文件名可以随意取)，在docker stack deploy -c filenname 中需要指定，在这个文件中说明了  
