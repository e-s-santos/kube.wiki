<strong> Instalando o Kubernets, Minikube em Ubuntu. </strong> 

| Lab - Requisitos| 
|----------------|
|Sistema operacional : Ubuntun Server 20.4.3 Nota: Utilizado neste Lab|
|2GB RAM|
|2Core+ de CPU|


<strong>  Kubernetes  </strong> 

1. Baixando 

`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`

2. Instalando 

`sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl`

3. Validando

`kubectl version --client`

<strong>  Minikube </strong> 

* 2 CPU para a VM 
* 2 GB para a VM 
Instalando o minikube, os comandos foram coletados diretamente do site do Kubernets 

1. Baixando

 `curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64`

2. Instalando 
 `sudo install minikube-linux-amd64 /usr/local/bin/minikube`

3. instalando o conntrack, docker-compose 

 `yes | apt install conntrack docker docker-compose`


<strong>  Iniciando o Minikube </strong> 

Iniciando o minkube: 

`minikube start --driver=none`

<strong>  Subindo PODs e outras configurações.  </strong> 

Arquivo yaml testado consta no repositório. 

`kubectl apply -f <arquivo> `

`kubectl get pods`

`kubectl get deployments`

`kubectl get ingress`

<strong> Referências e leituras </restrong>  
> *  _https://github.com/docker/machine_
> *  _https://github.com/manusa/actions-setup-minikube/issues/7_
> *  _https://minikube.sigs.k8s.io/docs/drivers/none/_
> *  _https://kubernetes.io/ 
> *  _https://www.treinaweb.com.br/painel/cursos/kubernetes-fundamentos/_ 
> *  _https://www.alura.com.br/_
> *  _https://github.com/kubernetes/_
> *  _https://kubernetes.github.io/ingress-nginx/_ 
> *  _entre outras_