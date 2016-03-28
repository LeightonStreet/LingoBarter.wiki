工作流程
=======
安装设置 git
-----------
下载最新版本的git

```
http://git-scm.com/downloads
```

当你安装完成git的时候，你需要简单的配置一下，打开终端：

用户名
--------------
第一步，你需要告诉git你的名字，这个名字会出现在你的提交记录中。

```
git config --global user.name "你的名字"
```

Email
-------------
然后是你的Email，同样，这个Email也会出现在你的提交记录中，请尽量保持此Email和您的Github的注册Email一致。

```
git config --global user.email "你的Email"
```

Clone 和 Push
----------
Clone 项目

```
git clone https://github.com/LeightonStreet/LingoBarter.git
```

创建特性分支

```
git checkout -b $feature_name
```

写代码，提交变更

```
git commit -am "My feature is ready"
```

将你的提交推送到 Github

```
git push origin $feature_name
```

在提交页面你可以查看你的变更，例如：

[https://github.com/LeightonStreet/LingoBarter/commits/master](https://github.com/LeightonStreet/LingoBarter/commits/master)

创建一个 pull request
----------
你可以fork任意的公开项目，当你修改了你fork的项目，你可以向源项目提交pull request。项目的作者在审阅过代码后可以决定是否将此变更应用到源项目。


<a name="ssh_keys"></a>
SSH Keys
========
SSH key 可以让你在你的电脑和Github之间建立安全的加密连接。

你可以按如下命令来生成sshkey

```
ssh-keygen -t rsa -C "xxxxx@xxxxx.com"# Creates a new ssh key using the provided email
# Generating public/private rsa key pair...
```

查看你的public key，并把他添加到Github的[https://github.com/settings/keys](https://github.com/settings/keys)

```
cat ~/.ssh/id_rsa.pub
# ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC6eNtGpNGwstc....
```

