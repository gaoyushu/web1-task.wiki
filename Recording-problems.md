
----
## Contents
* [Github](#github)
  * [Gitbash](#gitbash)
  * [Makedown](#makedown)
* [Web](#web)
----
## Github
### Gitbash
* #### 本地仓库上传远程仓库操作 
> git pull  
> git add -A  
> git commit -m"message"  
> git push  
> ****注意****：git pull！！
* #### git commit 撤销
> ****解决****：将仓库状态恢复到commit之前同时不更改错误commit的文件  
> ****操作****：
>> `git log`             //找到之前提交的git commit的id  
>> `git reset -hard id`  //撤销commit操作 恢复到前一个版本（错误commit之前的状态）  
>> `git raset id`        //完成commit撤销 同时不对代码进行修改  
* #### git push 文件太大无法上传
> ****原因****：http.postBuffer默认上限为1M   
> ****解决****：git config更改http.postBuffer上限（操作以500MB为例）  
> ****操作****：git config --global http.postBuffer 524288000  
### Makedowm
* #### Makedowm 基本语法
> 基础语法：https://github.com/mimvp/mimvp-markdown-syntax  
> 部分进阶：https://help.github.com/articles/working-with-advanced-formatting/  
* #### 无法定位本文件内锚点
> ****原因****：每一个标题都是一个锚点，标题中的英文字母都被转化为小写了  
> ****解决****：https://www.jianshu.com/p/baa5aaab4018  
> ****操作****：将英文大写改为小写  
----
## Web
### HTML
* #### 常用快捷键
> ****多选框词****：ctrl+d  
> ****选择注释****：ctrl+/  
### CSS
* #### 页面与浏览器边框有距离
> ****原因****：未定值则有固定padding值  
> ****操作****：.body{padding: 0}
* #### 鼠标滑过图片放大被其他图片遮挡
> ****原因****：被放大的图片层级低于遮挡图片  
> ****解决****：设置hover时同时增加所在div层级 / 图片postion没有absolute或relative  
> ****操作****：
>> .big{  
>> `transform: scale(2)` //放缩比例  
>> `transition: all 1s` //放缩时间  
>> `z-index:999` //提高层级  
>> }