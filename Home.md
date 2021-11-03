Instalando o Kubernets, Minikube em Ubuntu. 

* Sistema operacional : Ubuntun Server 20.4.3 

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
![image one](https://github.com/e-s-santos/kube/blob/main/imsg.PNG)

### Subindo PODs e outras configurações. 

Arquivo yaml testado consta no repositório. 

`kubectl apply -f <arquivo> `

`kubectl get pods`

`kubectl get deployments`

`kubectl get ingress`

## Referencias 
> *  _https://github.com/kubernetes/minikube/issues/5532_
> *  _https://stackoverflow.com/questions/45836296/error-with-pre-create-check-vboxmanage-not-found-make-sure-virtualbox-is-inst_
> *  _https://github.com/docker/machine_
> *  _https://github.com/docker/machine/issues/4590_
> *  _https://docs.docker.com/compose/install/_
> *  _https://github.com/manusa/actions-setup-minikube/issues/7_
> *  _https://minikube.sigs.k8s.io/docs/drivers/none/ (main read) _
> *  _https://phoenixnap.com/kb/install-minikube-on-ubuntu (main read)_
> *  _https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/_ (main read)
> *  _https://www.treinaweb.com.br/painel/cursos/kubernetes-fundamentos/_ (main) 