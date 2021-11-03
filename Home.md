Instalando o Kubernets, Minikube em Ubuntu. 

* Sistema operacional = Ubuntun Server 20.4.3 

### Kubectl 
A instalação abaixo funcionou bem em um VM com Virtualbox, mas não interagiu bem com um Raspberry PI 3.

1. Baixando 
`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`
2. Instalando 
`sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl`
3. Validando se foi com sucesso
`kubectl version --client`

### Minikube 

* 2 CPU para a VM 
* 2 GB para a VM 
Instalando o minikube, os comandos foram coletados diretamente do site do Kubernets 

1. Baixando
 `curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64`
2. Instalando 
 `sudo install minikube-linux-arm64 /usr/local/bin/minikube`
3. instalando o conntrack, docker-compose 
 `apt install conntrack docker-compose`
4. Demais instalados mais que possívelmente não foi utilizado nos testes
 `apt install virtualbox docker` 

### Iniciando o Minikube

Aqui encontrei bastante problemas para iniciar minikube com a VM, muitos relacionados a ausência do docker, da instalação do pacote do virtualbox, e do conntrack. Embora esses modulos tenham sido instalados, outros problemas com o docker-machine (deprecated) foram encontrados, o que foi sanado com a instalação do docker-compose e o start do processo desse modulo, o conntrack foi obrigatório para o start do minikube, e, no fim, não foi utilizado o modulo do virtualbox. 

o start do minikube foi realizado com a seguinte linha de comando

`minikube start --driver=none`

A primeira execução é para downloads adicionais que é realizado e o start em definido, a saída neste teste foi a seguinte: 

`root@ubuntu:/home/ubuntu# minikube start --driver=none
* minikube v1.23.2 on Ubuntu 20.04
* Using the none driver based on existing profile

X The requested memory allocation of 1989MiB does not leave room for system overhead (total system memory: 1989MiB). You may face stability issues.
* Suggestion: Start minikube with less memory allocated: 'minikube start --memory=1989mb'

* Starting control plane node minikube in cluster minikube
* Running on localhost (CPUs=3, Memory=1989MB, Disk=9003MB) ...
* OS release is Ubuntu 20.04.3 LTS
* Preparing Kubernetes v1.22.2 on Docker 20.10.7 ...
  - kubelet.resolv-conf=/run/systemd/resolve/resolv.conf
    > kubelet.sha256: 64 B / 64 B [--------------------------] 100.00% ? p/s 0s
    > kubectl.sha256: 64 B / 64 B [--------------------------] 100.00% ? p/s 0s
    > kubeadm.sha256: 64 B / 64 B [--------------------------] 100.00% ? p/s 0s
    > kubeadm: 43.71 MiB / 43.71 MiB [-----------] 100.00% 441.02 KiB p/s 1m42s
    > kubectl: 44.73 MiB / 44.73 MiB [-----------] 100.00% 438.70 KiB p/s 1m45s
    > kubelet: 146.25 MiB / 146.25 MiB [---------] 100.00% 679.31 KiB p/s 3m41s

  - Generating certificates and keys ...
  - Booting up control plane ...
  - Configuring RBAC rules ...
! initialization failed, will try again: kubeadm init timed out in 10 minutes
  - Generating certificates and keys ...
  - Booting up control plane ...
  - Configuring RBAC rules ...
* Configuring local host environment ...
*
! The 'none' driver is designed for experts who need to integrate with an existing VM
* Most users should use the newer 'docker' driver instead, which does not require root!
* For more information, see: https://minikube.sigs.k8s.io/docs/reference/drivers/none/
*
! kubectl and minikube configuration will be stored in /root
! To use kubectl or minikube commands as your own user, you may need to relocate them. For example, to overwrite your own settings, run:
*
  - sudo mv /root/.kube /root/.minikube $HOME
  - sudo chown -R $USER $HOME/.kube $HOME/.minikube
*
* This can also be done automatically by setting the env var CHANGE_MINIKUBE_NONE_USER=true
* Verifying Kubernetes components...
  - Using image gcr.io/k8s-minikube/storage-provisioner:v5
* Enabled addons: default-storageclass, storage-provisioner
* Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
`