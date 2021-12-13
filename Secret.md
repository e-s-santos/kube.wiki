### Detalhes Lab 

Os tipos de secret testadas foram

1. TLS 
2. Password - (Opaque)

Em ambos os casos foram usados linhas de comandos. Neste cenários se mostraram melhor dado que por arquivo yaml, notei que o kubernetes não faz o enconding necessário para o funcionamento, sendo necessário o imput antes de realizar o apply (kubectl apply -f <yaml>) 

### Para Password

1. Cria arquivo
2. Executa a linha de comando

Nota.: Há outras formas de se fazer

kubectl create secret generic 'nome da secret'  --from-file=./'arquivo' 

![pass](https://github.com/e-s-santos/kube/blob/main/img/2021-12-12%2022_56_44-Email.png)


### Para TLS 

1. Gera o certificado 
2. Executa a linha de comando 
3. Referencia no YAML 
4. Publica o Ingress

### Leitura: 
https://kubernetes.io/pt-br/docs/tasks/configmap-secret/_print/