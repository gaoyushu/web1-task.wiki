# Recording problems
----
## Contents
* [Github](#github)
  * [Gitbash](#gitbash)
  * [Makedown](#makedown)
* [Web](#web)
----
## Github
### Gitbash
* #### git push 文件太大无法上传
> ****原因****：http.postBuffer默认上限为1M   
> ****解决****：git config更改http.postBuffer上限（操作以500MB为例）  
> ****操作****：git config --global http.postBuffer 524288000  
### Makedowm
* #### 无法定位本文件内锚点
> ****原因****：每一个标题都是一个锚点，标题中的英文字母都被转化为小写了  
> ****操作****：将英文大写改为小写
----
## Web