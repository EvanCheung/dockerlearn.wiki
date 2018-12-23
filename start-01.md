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