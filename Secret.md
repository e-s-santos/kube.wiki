### Detalhes Lab 

Os tipos de secret testadas foram:

1. TLS;
2. Password - (Opaque)

Em ambos os casos, as configurações foram aplicadas por linhas de comandos, desta forma os tratamentos foram melhores que por arquivo yaml; notei que o kubernetes não faz o enconding necessário para o correto funcionamento quando por arquivo, ou seja, se feito o uso de arquivos o encoding devem ser aplicados no dado antes de ser adicionados ao arquivo.

### Para Password

1. Cria arquivo com a senha;
2. Executa a linha de comando

Nota.: Consulte as documentações para mais detalhes. 

kubectl create secret generic 'nome da secret'  --from-file=./'arquivo' 

![pass](https://github.com/e-s-santos/kube/blob/main/img/2021-12-12%2022_56_44-Email.png)


### Para TLS 

1. Gera o certificado;
2. Executa a linha de comando; 
3. Referencia no YAML do ingress, no local correspondente;
4. Publicar o Ingress

A execução de linha de comando para criar a secret  com OpenSSL: 

        echo $HOST; echo $KEY_FILE; echo $CERT_FILE </ br>
        lab.com.br.teste </ br>
        lab_key.cert </ br>
        lab.cert </ br>


`openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ${KEY_FILE} -out ${CERT_FILE} -subj "/CN=${HOST}/O=${HOST}"`

`kubectl create secret tls 'nome' --cert 'arquivo cert' --key 'arquivo key' `

Foi referenciado no ingress e posteriormente testado no navegador. 

![tls1](https://github.com/e-s-santos/kube/blob/main/img/tls1.png)
![tls2](https://github.com/e-s-santos/kube/blob/main/img/tls2.png)
![tls3](https://github.com/e-s-santos/kube/blob/main/img/tls3.png)


<strong>Leitura: </strong>  
* https://kubernetes.io/pt-br/docs/tasks/configmap-secret/_print/
* https://kubernetes.github.io/ingress-nginx/user-guide/tls/