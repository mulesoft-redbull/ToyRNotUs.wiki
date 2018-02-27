Welcome to the ToyRNotUs wiki!


Please set up your ssh so that you can enjoy contributing

1.  ssh-keygen -t rsa -C "your.email@example.com" -b 4096
2.  press enter until it's done
3.  pbcopy < ~/.ssh/id_rsa.pub
4.  paste it into github setting ssh

Our server landscape is

* Jenkins :  http://10.10.99.29:8080  admin admin
* Database server : 
* Mule dev: 188.166.213.123
* Mule prod: 188.166.218.82
* Cloudhub: https://anypoint.mulesoft.com 
* ID: tanetgFeb2018
* web dev: http://188.166.213.123:8081/web
* web prod http://188.166.218.82:8081/web
* api dev: http://188.166.213.123:8081/api
* api prod http://188.166.218.82:8081/api
* db dev: 128.199.254.6    user: redbull password: P@ssw0rd (case sensitive)
* db prd: 188.166.185.217  user: redbull password: P@ssw0rd (case sensitive)

#### Maven
--
Home directory Location: /usr/local/Cellar/maven/3.5.2


#### AnypointStudio.ini
--
-startup
../Eclipse/plugins/org.eclipse.equinox.launcher_1.3.100.v20150511-1540.jar
-vm
/Library/Java/JavaVirtualMachines/jdk1.8.0_151.jdk/Contents/Home/bin
--launcher.library

