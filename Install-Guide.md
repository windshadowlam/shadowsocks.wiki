1: cd to folder you needed:

```
cd /etc/
```

2: pull the SS Server to local server

```
git clone https://github.com/windshadowlam/shadowsocks.git
```

3: Change to my branch

```
git checkout windshadowlam-patch
```

Follow install guide of the server
```
yum install -y python-setuptools && easy_install pip
yum install -y m2crypto git
pip install cymysql
```

4: Config Setting file Config.py

5: Copy config.json to user-config.json and setup

6: Add permission to all 

```
chmod +x *.sh
````

7: Run the Server

```
./stop.sh && ./run.sh && ./tail.sh
```