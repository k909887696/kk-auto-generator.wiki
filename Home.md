# 1.部署流程
![image](https://github.com/k909887696/kk-auto-generator/assets/9428919/2d05a826-68d8-43f1-bf2f-886a795cd0b1)
下载对应源码自行打包或者直接下载部署包，如图所示，db文件夹内部sql文件创建好数据库，在修改config文件夹内部启动配置文件里面数据库配置与端口配置，利用java -jar 命令启动jar包即可。
# 2.使用流程
## 1.数据源管理
在这里你可以，管理你需要生成代码的数据库链接，可以再代码生成界面选择所需要的链接。
![image](https://github.com/k909887696/kk-auto-generator/assets/9428919/d24d8c86-638c-4085-b160-f75749eebc2f)
![image](https://github.com/k909887696/kk-auto-generator/assets/9428919/10cfb686-e289-4404-a50a-56122a88ad12)
## 2.代码模板管理（目前只支持 ftl）
这里可以自定义你自己代码模板，以便于在代码生成界面可以选择自己模板。当然系统也提供固定模板。（模板语法自行百度 freemarker语法）
![image](https://github.com/k909887696/kk-auto-generator/assets/9428919/074a9097-1e5f-4026-9c83-497f08fb4db4)
![image](https://github.com/k909887696/kk-auto-generator/assets/9428919/20d5c9b6-770f-4ecc-a49b-a8e07d9b46b7)
## 3.模板分组管理
这里可以将自定义模板进行编组，在代码生成界面可以通过切换分组，快速切换不同风格代码模板。
![image](https://github.com/k909887696/kk-auto-generator/assets/9428919/7b2f05f1-4478-4b57-b31e-b53948a2907d)
![image](https://github.com/k909887696/kk-auto-generator/assets/9428919/e6748080-0262-479a-a4bf-28447347023c)
## 4.代码生成界面
这里左边是数据源选择，先在此处选择你所需数据源，点击 ‘获取表信息’按钮，勾选所需要生成的表。
右边上半部分为代码生成的包名、作者等基础信息填写，下半部分为模板选择与分组切换。
![image](https://github.com/k909887696/kk-auto-generator/assets/9428919/903d3e2a-1620-4e02-8443-b3bc6b5ce14c)
