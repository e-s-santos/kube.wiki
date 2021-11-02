Instalando o Kubernets, Minikube em Ubuntu. 

* Sistema operacional = Ubuntun Server 20.4.3 

`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`
`sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl`
`kubectl version --client`

Instalando o minikube, os comandos foram coletados diretamente do site do Kubernets 

`curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64`