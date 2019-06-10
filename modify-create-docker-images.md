docker commit -m="Added json gem " -a="Evan Cheung"

Dockerfile 编写实践：  
问题：  
1.COPY -from=0 /root .  Go SDK 和任何中间层都被遗忘  ？？   多阶段构建的意思     
http://www.manongjc.com/article/94875.html  