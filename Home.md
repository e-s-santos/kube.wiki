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