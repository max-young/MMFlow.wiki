#### 参考资料
<https://hackernoon.com/creating-websites-using-react-and-django-rest-framework-b14c066087c7>  
<https://codeburst.io/build-simple-medium-com-on-node-js-and-react-js-a278c5192f47>  
<https://blog.csdn.net/zmx729618/article/details/60957363>

<https://www.valentinog.com/blog/tutorial-api-django-rest-react/#Django_REST_with_React_the_React_frontend>

#### 技术栈  
- Django  
- Django REST Framework  
  <http://www.django-rest-framework.org/api-guide/generic-views/>  
- React  
  <https://react.docschina.org/tutorial/tutorial.html>  
  学习文档部分的快速开始, 在学习教程部门, 完整做一遍, React算入门了  
  <https://github.com/facebook/create-react-app#creating-an-app>
- Node.js
- Redux  
  <https://www.jianshu.com/p/d6614feef303>

步骤参考这个链接, 一下记录遇到的一些坑
#### 后端

##### 1. 虚拟环境  
正常的步骤是`$ virtualenv venv`, 执行完之后进入虚拟环境, 会发现python和pip的版本都是2, 需要python3, 所以创建虚拟环境的时候需要指定python版本, 如下所示:
```shell
$ virtualenv --python=python3 venv
$ python --version
Python 3.6.5
$ pip --version
pip 18.0 from .../venv/lib/python3.6/site-packages/pip (python 3.6)
```
看到python和pip的版本路径都正确

采用virtualenvwrapper更好

##### 2. 数据库  
自己练习的项目, 用最简单的sqlite, 执行migrate之后进入sqlite  
```sql
$ sqlite3
>>> .tables
```
发现没有表, 我们看settings配置  
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```
默认配置, 所以应该这样进入sqlite, 需要加上配置的name
```shell
$ sqlite3 .../backend/db.sqlite3
```
> 后面的名称如果不确定可以进django shell从settins里面获取

#### 前端

React

reactstrap: https://reactstrap.github.io/

#### 整体架构

Django + React初体验: <https://medium.com/@nicholaskajoh/heres-a-dead-simple-react-django-setup-for-your-next-project-c0b0036663c6>

这篇文章详细介绍了Django + React的结合: <https://www.valentinog.com/blog/tutorial-api-django-rest-react/#Django_REST_with_React_the_React_frontend>

鉴于学习成本, 不做前后端分离, 采用Django + RESTFramework + React, 但是Django渲染React页面和RESTFramework接口做到分离, 也就是放到不同的Django APP里面



***

1. Github创建仓库并克隆到本地

2. 创建虚拟环境

   virtualenvwrapper

3. 创建git flow

4. 安装包

   ```shell
   $ pip install django
   $ pip install djangorestframework
   ```

5. 前端

   https://reactstrap.github.io/

6. 数据库

   - Mysql

     - Mac安装: https://dev.mysql.com/doc/refman/5.7/en/osx-installation-pkg.html

       dmg安装

     - Mac启动: http://osxdaily.com/2014/11/26/start-stop-mysql-commands-mac-os-x/

       用mysql prefPane启动

   - 配置

     - 安装mysqlclient

       1. `brew install mysql-connector-c`

       2. edit `mysql_config` (locate it: `which mysql_config`)

          correct this in mysql_config:

          ```
          # Create options 
          libs="-L$pkglibdir"
          libs="$libs -l "
          ```

          It shoud be:

          ```
          # Create options 
          libs="-L$pkglibdir"
          libs="$libs -lmysqlclient -lssl -lcrypto"
          ```

       3. `brew info openssl`
       4. and finally `LDFLAGS=-L/usr/local/opt/openssl/lib pip install mysqlclient`

     - Authentication plugin 'caching_sha2_password' cannot be loaded

       https://stackoverflow.com/questions/49194719/authentication-plugin-caching-sha2-password-cannot-be-loaded

7. 前端

   所有前端页面都放在frontend app里面, 页面数据由前端调用其他app的rest api接口来完成

   具体实现参照代码

8. 用户

   - 创建company表

     因为是saas服务

   - 用户表

     内置user表不满足需求, 因为我们需要有其他信息, 还需要关联company表, 来标识用户属于哪个公司

     https://docs.djangoproject.com/en/2.1/topics/auth/customizing/#django.contrib.auth.models.PermissionsMixin

     https://simpleisbetterthancomplex.com/tutorial/2016/07/22/how-to-extend-django-user-model.html#abstractuser

     所以我们需要自定义用户表, 有4种方式:

     1. proxy

        可自定义一些方法函数

     2. OneToOneField

        定义一个UserProfile和User一对一关联, 操作起来比较麻烦

     3. AbstractUser

        内置User表的属性字段都继承, 可以额外增加字段信息

     4. AbstractBaseUser

        只保留认证信息, 其他所有信息都是自定义

     对比了一下, 选择第3中方式, 如果以后不满足需求, 再酌情考虑第4种

   - group permission

