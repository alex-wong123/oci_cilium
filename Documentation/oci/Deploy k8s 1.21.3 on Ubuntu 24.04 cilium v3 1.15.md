
## 环境准备：
如果Master与Worker节点不在一个子网，放通两个子的security-list
关闭防火墙(所有节点)
`sudo ufw disable`
### 1. 安装docker (所有节点)
```
sudo apt install apt-transport-https curl -y
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y 
sudo systemctl is-active docker
```

### 2. 配置节点iptables链 (所有节点)
```
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
br_netfilter
EOF
​
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
```

### 3. 安装kubeadm都(所有节点)
```
sudo apt install -y ca-certificates
curl https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg | sudo apt-key add - 
cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://mirrors.aliyun.com/kubernetes/apt/ kubernetes-xenial main 
EOF
sudo apt update 
sudo apt-get update
```

`sudo apt-get install -y  kubeadm=1.21.3-00 kubelet=1.21.3-00 kubectl=1.21.3-00`
锁住版本
`sudo apt-mark hold kubeadm kubelet kubectl`

### 4. 下载镜像
`sudo kubeadm config images pull --kubernetes-version v1.21.3`


### 5. 解决veth 问题
cilium agent pod logs :
  failed to probe managed neighbor support" error="failed to add dummy veth: operation not supported" 
```
sudo grep menuentry /boot/grub/grub.cfg | grep oracle

# 设置默认启动内核为 Oracle Cloud 官方 6.14.0-1015
# 执行以下命令查看内核可用项：
sudo grub-set-default 'Ubuntu, with Linux 6.14.0-1015-oracle'

# 重新生成 grub 配置
sudo update-grub

# 重启系统
sudo reboot

# 验证
sudo modprobe veth
```


## 7 配置IAM权限

### 步骤1: 创建Dynamic Group
登录OCI控制台 → Identity → Dynamic Groups → Create Dynamic Group
名称: cilium-k8s-nodes
规则:
```
Any {instance.compartment.id = '<compartment_ocid>'}
```

### 步骤2: 创建Policy
登录OCI控制台 → Identity → Policies → Create Policy
名称: cilium-oci-ipam-policy
在Compartment下添加以下Policy Statements:

```
Allow dynamic-group cilium-k8s-nodes to manage vnics in compartment <YOUR_COMPARTMENT_NAME>
Allow dynamic-group cilium-k8s-nodes to manage vnic-attachments in compartment <YOUR_COMPARTMENT_NAME>
Allow dynamic-group cilium-k8s-nodes to use subnets in compartment <YOUR_COMPARTMENT_NAME>
Allow dynamic-group cilium-k8s-nodes to use private-ips in compartment <YOUR_COMPARTMENT_NAME>
Allow dynamic-group cilium-k8s-nodes to use network-security-groups in compartment <YOUR_COMPARTMENT_NAME>
Allow dynamic-group cilium-k8s-nodes to read instances in compartment <YOUR_COMPARTMENT_NAME>
Allow dynamic-group cilium-k8s-nodes to inspect vcns in compartment <YOUR_COMPARTMENT_NAME>
Allow dynamic-group cilium-k8s-nodes to read virtual-network-family in compartment <YOUR_COMPARTMENT_NAME>


```

##########################################################

## 部署Cluster
### 1. ubuntu 环境设置
```
# ubuntu 持久化iptables 设置
sudo apt update && sudo apt install iptables-persistent -y

# 设置默认策略为允许（INPUT/OUTPUT/FORWARD链）
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -P FORWARD ACCEPT

#添加下面k8S端口
sudo iptables -I INPUT -p tcp --dport 10250 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 6443 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 4240 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 10256 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 9879 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 9890 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 9234 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 4244 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 30080 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 32290 -j ACCEPT

# 可通过以下命令查看已添加的规则
sudo iptables -L INPUT -n --line-numbers | grep -E '10250|6443|443|4240|10256|9879|9890'

# 保存 filter 表规则（最常用，包含 INPUT/OUTPUT/FORWARD 链）
sudo netfilter-persistent save
```
### 2. 集群初始化
```
sudo kubeadm init  --kubernetes-version v1.21.3  --pod-network-cidr=10.0.0.0/16  --apiserver-advertise-address=10.0.4.9  --image-repository registry.aliyuncs.com/google_containers  --ignore-preflight-errors=all

~注：
pod-network-cidr=10.0.0.0/16  VNC 网段，覆盖节点和POD 
apiserver-advertise-address=10.0.4.7  是主节点IP
```

### 3. 设置Cluster访问
```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 4. 其他节点加入节点命令
```
sudo kubeadm join 10.0.1.191:6443 --token zxajxx.xxxx \
        --discovery-token-ca-cert-hash sha256:xxx0274589e964cb9d536a774b8e47cxx \
        --ignore-preflight-errors=all
```

### 4.1 在各个节点上 修改 /var/lib/kubelet/kubeadm-flags.env
```
替换 
  KUBELET_KUBEADM_ARGS="--network-plugin=cni --pod-infra-container-image=registry.aliyuncs.com/google_containers/pause:3.4.1"
为
  KUBELET_KUBEADM_ARGS="--network-plugin=cni --pod-infra-container-image=registry.k8s.io/pause:3.4.1"
  

重启服务 ：
  sudo systemctl restart containerd
  sudo systemctl restart kubelet
```

### 5. 查看集群状态
```
kubectl get node
kubectl get pod -A
```

### 6. 下载cilium 1.15
https://github.com/iafboy/oci_cilium/tree/main
```
git clone --branch oci-cilium-jim --single-branch https://github.com/iafboy/oci_cilium.git
```

### 7. 创建cilium agent 镜像
```
cd oci_cilium

# 构建cilium-agent镜像
sudo make docker-cilium-image

[opc@cilium-oke-client Cilium-for-OCI]$ sudo docker images
REPOSITORY              TAG       IMAGE ID       CREATED          SIZE
quay.io/cilium/cilium   latest    5dcee3934d65   42 seconds ago   498MB

# 为已构建的Cilium agent镜像添加OCIR标签：
sudo docker tag quay.io/cilium/cilium:latest nrt.ocir.io/sehubjapacprod/cilium:1.15.0

[opc@cilium-oke-client Cilium-for-OCI]$ sudo docker images
REPOSITORY                          TAG       IMAGE ID       CREATED         SIZE
nrt.ocir.io/sehubjapacprod/cilium   1.15.0    5dcee3934d65   6 minutes ago   498MB
quay.io/cilium/cilium               latest    5dcee3934d65   6 minutes ago   498MB

# 登录OCIR
docker login nrt.ocir.io -u 'sehubjapacprod/oracleidentitycloudservice/jim.kong@oracle.com' -p '********'

# 推送镜像到OCIR
sudo docker push nrt.ocir.io/sehubjapacprod/cilium:1.15.0

# 设置镜像为pulic access, 方便后面部署cilium
```

### 7. 创建cilium operator 镜像
```
# 构建 cilium-operator-oci 二进制文件 ，及cilium-operator 镜像
cd oci_cilium
make -C operator cilium-operator-oci
sudo make docker-operator-oci-image

[opc@cilium-oke-client Cilium-for-OCI]$ sudo docker images
REPOSITORY                          TAG       IMAGE ID       CREATED          SIZE
nrt.ocir.io/sehubjapacprod/cilium   1.15.0    5dcee3934d65   28 minutes ago   498MB
quay.io/cilium/cilium               latest    5dcee3934d65   28 minutes ago   498MB
quay.io/cilium/operator-oci         latest    e92cbf22495b   2 weeks ago      80.8MB

# 为已构建的Cilium operator 镜像添加OCIR标签：
sudo docker tag quay.io/cilium/operator-oci:latest nrt.ocir.io/sehubjapacprod/cilium-operator-oci:1.15.0

[opc@cilium-oke-client Cilium-for-OCI]$ sudo docker images
REPOSITORY                                       TAG       IMAGE ID       CREATED          SIZE
quay.io/cilium/cilium                            latest    5dcee3934d65   30 minutes ago   498MB
nrt.ocir.io/sehubjapacprod/cilium                1.13.90   5dcee3934d65   30 minutes ago   498MB
nrt.ocir.io/sehubjapacprod/cilium-operator-oci   1.13.90   e92cbf22495b   2 weeks ago      80.8MB
quay.io/cilium/operator-oci                      latest    e92cbf22495b   2 weeks ago      80.8MB

# 推送镜像到OCIR
sudo docker push nrt.ocir.io/sehubjapacprod/cilium-operator-oci:1.15.0

# 设置镜像为pulic access, 方便后面部署cilium

```

### 8. 部署cilium

```
# Cilium KubeProxyReplacement模式会取代kube-proxy, 删除kube-proxy (Cilium将接管)
kubectl delete daemonset kube-proxy -n kube-system

# 在OCI 控制台上为POD Subnet 添加 tag , 可选， 也可以通过指定subnetIDs 告诉cilium使用哪些子网
  namespace: None(freeform tag)
  key : podSubnet
  value : yes

# 编辑 oci_cilium/install/kubernetes/cilium-oci-values.yaml, 指定vcn ocid , subnet ocid, network security group ocid
  vcnID: "ocid1.vcn.oc1.ap-tokyo-1.xxxx"  # VCN OCID，VNIC/IP 分配所在网络
  subnetIDs:  # 仅在这些子网中创建 VNIC/分配私有 IP
    - "ocid1.subnet.oc1.ap-tokyo-1.xxx"
    - "ocid1.subnet.oc1.ap-tokyo-1.xxx"
    - "ocid1.subnet.oc1.ap-tokyo-1.xxx"
  securityGroups: 
    - "ocid1.networksecuritygroup.oc1.ap-tokyo-1.xxx"


# 编辑cilium-oci-values.yaml文件，指定适合于用户环境的参数，然后部署cilium 
helm install cilium ./oci_cilium/install/kubernetes/cilium \
  --namespace kube-system \
  --values ./oci_cilium/install/kubernetes/cilium-oci-values.yaml


#安装 hubble
helm upgrade cilium ./oci_cilium/install/kubernetes/cilium \
   --namespace kube-system \
   --values ./oci_cilium/install/kubernetes/cilium-oci-values.yaml \
   --set hubble.enabled=true \
   --set hubble.relay.enabled=true \
   --set hubble.ui.enabled=true \
   --set hubble.ui.service.type=NodePort \
   --set hubble.ui.service.nodePort=31200

#获取主节点 cilium node 
[opc@cilium-oke-client oke_clium_deploy]$ k get cn 
NAME                          CILIUMINTERNALIP   INTERNALIP   AGE
cilium-xiaomi-master-verify   10.0.2.198         10.0.2.70    11m
cilium-xiaomi-node1-verify    10.0.2.75          10.0.2.131   11m
cilium-xiaomi-node2-verify    10.0.2.143         10.0.2.60    11m


#检查当前pod 状态 
[opc@cilium-oke-client oke_clium_deploy]$ kubectl get pod -A
NAMESPACE     NAME                                                  READY   STATUS    RESTARTS   AGE
cilium        cilium-gt4nn                                          1/1     Running   0          7m39s
cilium        cilium-lvs6v                                          1/1     Running   0          7m39s
cilium        cilium-operator-5d754dc4d6-tj4g5                      1/1     Running   0          7m39s
cilium        cilium-r9bx5                                          1/1     Running   0          7m39s
kube-system   coredns-5f6486dc54-d46g8                              1/1     Running   0          34s
kube-system   coredns-5f6486dc54-d4d8f                              1/1     Running   0          34s
kube-system   etcd-cilium-xiaomi-master-verify                      1/1     Running   0          3h21m
kube-system   kube-apiserver-cilium-xiaomi-master-verify            1/1     Running   0          3h21m
kube-system   kube-controller-manager-cilium-xiaomi-master-verify   1/1     Running   0          3h21m
kube-system   kube-scheduler-cilium-xiaomi-master-verify            1/1     Running   0          3h21m

#验证cilium 部署结果
cilium status 
cilium connectivity test --test pod-to-pod,pod-to-service 

#部署nginx 测试新pod 是否是VNC 私网IP，并可以通过nodeport 端口访问
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-test
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-test
  template:
    metadata:
      labels:
        app: nginx-test
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-test-service
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
  selector:
    app: nginx-test
EOF

```


### 9. 卸载Cilium安装
```
helm uninstall cilium -n kube-system
kubectl delete ciliumnode --all
kubectl delete crd --all
```






