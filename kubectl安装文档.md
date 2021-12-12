# armbian安装k8s
先把docker装好吧
```
curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun
```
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
再然后
```
apt uppdate

apt install kubelet kubernetes-cni kubeadm
```