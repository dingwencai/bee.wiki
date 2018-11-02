Welcome to the bee wiki!
- 将本地仓库和远程仓库关联
```
#git初始化
git init

#设置remote地址
git remote add origin 地址

#获取远程仓库master分支上的内容
git pull origin master

#将全部文件加入git版本管理 .的意思是将当前文件夹下的全部文件放到版本管理中
git add .

#提交文件 使用-m 编写注释
git commit -m "注释"

#推送到远程分支( -u 参数,是推送内容并关联分支。)
git push -u origin master

# 指定本地 master 分支与远程 origin/master 分支的链接
git branch --set-upstream-to=origin/master master

#两个不同的项目,要把两个不同的项目合并,git需要添加一句代码,再git pull,最新的版本需要添加--allow-unrelated-histories
git pull origin master --allow-unrelated-histories
```