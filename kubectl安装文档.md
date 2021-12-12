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

apt install kubelet kubernetes-cni kubeadm conntrack
```

查看需要的镜像，及版本
```
kubeadm config images list
```
然后逐条拉镜像，这一步骤需要翻墙
```
docker pull XXX
```

初始化环境
```
kubeadm init --ignore-preflight-errors=SystemVerification --ignore-preflight-errors=Swap
```
剩下步骤，看这个  
https://sbilly.github.io/post/howto-setup-kubernetes-cluster-on-armbian-linux-based-on-phicomm-n1-arm64-sbc/  
https://guoqing.me/posts/use-n1-install-kubernetes-cluster/  