其他安装方法:  

测试通过:  
~~~
bash <(wget -qO- --no-check-certificate https://github.com/Aniverse/qbittorrent-nox-static/raw/master/install.sh) -u admin -p admin -w 8081
~~~
手动方法：  
~~~
wget https://github.com/userdocs/qbittorrent-nox-static/releases/download/release-4.3.5_v2.0.4/x86_64-qbittorrent-nox
chmod +x x86_64-qbittorrent-nox
~~~
后台运行：  
~~~
./x86_64-qbittorrent-nox -d
~~~
然后IP:8080就能访问了,用户：admin，密码:adminadmin  
