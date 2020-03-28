# 第六周-git小任务

你在code中可以看到，有一个`i can use git.md`文件  

这次的任务就是在这个文件中，加上自己的名字。（一定要用git哦）

## ！！本次任务有三个小前提！！ 
1. 成功安装了git
2. 在git上关联了自己的账号
3. 已经接受了GitHub上成为contributor的邀请


git教程地址：[廖雪峰的git教程](https://www.liaoxuefeng.com/wiki/896043488029600)

***
下面我们来继续操作！
## 1. 创建自己的本地库
创建一个文件夹，用来存放本次的课设项目。 
然后进入这个文件夹，右击鼠标，选择git Bash,打开git命令行  
输入`git init`，这样属于你自己的本地仓库就建好了。
## 2. 连接远程库  
1. 使用`git remote add origin git@github.com:buctcs1701-SEdesign/SEdesign-LibraryPlatfrom.git` 将远程仓库添加进来
2. 参考教程的 [分支管理->多人协作](https://www.liaoxuefeng.com/wiki/896043488029600/900375748016320) 内容，创建远程的origin的master到本地（因为本次任务要操作的文件在master里，不需要dev分支），使用`git pull`语句将远程仓库内容pull到本地，过程中可能会出现merge refuse等错误，可以使用`git pull --allow-unrelated-histories`语句。
## 3. 修改本地库内容
1. 使用notepad++或其他编辑器，打开要求操作的md文件（不建议用记事本，编码方式不一样）添加序号和姓名。参考教程的 [Git简介->创建版本库](https://www.liaoxuefeng.com/wiki/896043488029600/896827951938304) 内容，把文件添加到版本库。文件名称的格式可以是`i\ can\ use\ git.md`，也可以是`"i can use git.md"`。注意要先git add再git commit，具体见教程。  


_如果不添加引号，则需要使用`\`来讲空格转义，这样Git才能正确识别文件路径_
## 4. 上传修改文件到远程库
1. 为了防止提交冲突，先用`git pull`把最新的提交从origin抓下来，本地合并。
2. 使用`git push origin master`语句把最新内容push到远程库。
3. 具体参考教程的 分支管理->多人协作 的推送分支。
## Notes
1. 本次任务不需要考虑dev分支，但是关于分支的内容要掌握。
2. 遇到错误之后建议先百度，基本上都能在网上找到解决办法。

## Tips
1. git支持自动补齐，按键为`Tab`。  
比如在`git add`时，Tab一下，他就可以自动帮你输入发生变动的文件，提升你的git效率
2. git支持复制粘贴，他只是不能用`Ctrl+V`。粘贴的时候，鼠标右键就可以。
