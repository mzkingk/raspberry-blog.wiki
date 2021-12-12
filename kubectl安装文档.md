# armbian安装k8s

vim /etc/apt/sources.list.d/kubernetes.list
```
deb http://mirrors.ustc.edu.cn/kubernetes/apt kubernetes-xenial main
```
更新一下
```
apt update
```
会报错
```
由于没有公钥，无法验证下列签名： NO_PUBKEY FEEA9169307EA071 NO_PUBKEY 8B57C5C2836F4BEB
```
执行以下，8B57C5C2836F4BEB这段换成实际的key
```
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 8B57C5C2836F4BEB
```