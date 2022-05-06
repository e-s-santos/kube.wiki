## Resumo 

Com o objetivo de conhecer algumas das funcionalidades do kubernetes, um laboratório foi montado; um pequeno ambiente será construído permitindo assim, interagir com a ferramenta. A seguir, veremos algumas funcionalidades que foram exploradas: 

* Deployments > ReplicaSet > Pods 
* ConfigMap 
* CronJob 
* Services : ClusterIP, NodeIP e LoadBalance*  (pequenos detalhes)  
* Ingress (básico)
* Volumes (especificamente Hostpath) 
* HPA - Horizontal Pod Autoscaling. 
* Secret - armazenamento de senha e TLS

>  Nota: Todo o material foi avaliado a partir de treinamentos e em consultas na internet.

Como processo de usuário de "negócio", veremos o seguinte fluxo: 

o Usuário deseja fazer o treino de um dataset, deste modo: 
1. O usuário a partir de uma página amigável enviará o dataset para ser analisado 
2. Um processo informará o ambiente que o arquivo está pronto e pode ser analisado (incluindo o arquivo em base) 
3. Um segundo processo identificará os arquivos pendentes e informará o backend 
4. backend fará a análise e entregará o resultado (um pouco mais abaixo veremos o front e a entrega dos resultados) 

A seguir, é possível visualizar o desenho final do laboratório: 

![LAB](https://github.com/e-s-santos/kube/blob/main/Lab.drawio.png)

A seguir veremos com o usuário interage com a portal : 

![Front](https://github.com/e-s-santos/kube/blob/main/img/Upload%20de%20Arquivos%20com%20PHP.png)
1. Antes de mais nada, é necessário escolher o dataset
2. Posteriormente envia-lo
3. Após recepcionado, o status do arquivo é demonstrado 
4. Por fim, o usuário poderá ver quando o processamento finalizou
5. e obter os resultados da analise
![Return](https://github.com/e-s-santos/kube/blob/main/img/teste_data1.csvdone.png) 


### Detalhe do LAB 
|Escopo| Detalhes | 
| --- | ---| 
| Frontend | <div align="justify"><p> Consiste de um POD criado a partir de um contêiner HTTPD acomplando códigos html e php. Ambos os códigos foram obtidos na internet e adaptados a necessidade do lab. O objetivo é simplesmente permitir que o usuário selecione um arquivo e envie a um repositório para posterior análise do modulo de backend. </p> <p>O usuário acessará a página intermediado pelo Ingress Nginx.</p> <p> <strong> Nota </strong>: O Frontend apenas recepcionará o arquivo, não o registrando em banco de dados. Essa função ficará a cargo do cronjob conecta. </p> </div>| 
| Conecta | <div align="justify"><p> Dado que o Frontend não registrar as recepções em banco de dados, o Cronjob Conecta o fará. </p> <p>Esta é uma funcionalidade semelhante ao contrab linux, onde, programamos a execução de um código em determinado período de tempo, no entanto, aqui o cronjob criará um POD. </p> <p> Em nosso lab, este cronjob coletará os arquivos recepcionados pelo Front e salvará em banco de dados, tornando os arquivos conhecidos. </p> </div>| 
| Cron | <div align="justify">Este é mais um cronjob que executará de tempos em tempos. O modulo ficará procurando arquivos em base que ainda não foram processados, e enviando para o Backend. </div>| 
| Backend | <div align="justify"> <p> O Backend é responsável por recepciona os datasets que precisam ser analisados e treinados, entregando um modelo final de regressão logística múltipla. O código é simples, feito somente para gerar processamento para validações gerais de HPA e retorno ao usuário das variáveis consideradas importantes para um modelo (treino). </p> <p>Ele expõe uma API que ficará aguardando requisições do Cron, informando que há arquivos pendentes para serem processados. O tratamento será de um arquivo por vez e o output será gravado em arquivo num ponto de montagem (volume), bem como o controle de arquivos processados feito em banco de dados. </p> <p> <strong> Nota: </strong>  além do Cron, o usuário poderá enviar a partir do postman, requisições para que determinado arquivo seja analisado, já que o 'svc' expõe uma porta ao mundo externo, tornando essa comunicação acessível ao usuário.</p> </div>  |
| Banco de dados| Banco de dados mysql para armazenar os dados dos testes|






### Alguns detalhes sobre a construção do ambiente

A partir daqui, descreveremos um pouco sobre o ambiente e como foi a construção. Tendo o código em mãos, é possível construir as imagens que serão usadas nos PODs, esse movimento foi observado em todos os módulos que de algum modo criará um pod, seja para o caso de um deployment seja para o caso dos cronjobs. Imagens também podem ser baixadas de um registry (como é o caso de mysql).  

<strong> Deployment </strong> 

Para criar um POD com um ou mais container (usando as imagens criadas ou baixadas) é possível faze-lo individualmente, no entanto, neste lab será criado a partir de um deployment. Importante observar que, quando criado um deployment um replicaset será criado, este por sua vez garantirá que o pod esteja sempre em execução, e no caso de uma 'queda' de um POD por qualquer motivo, o replicaset será responsável por criar um novo e deixa-lo em execução. 

A seguir, parte do código de um deployment sendo declarado (para visualizar o código completo consulte o Code) : 

	apiVersion: apps/v1                                # Declarando a versão da API 
	kind: Deployment                                   # Informando que é um deployment 
	metadata:                                          
	  name: backend                                    # Nome do Deployment 
	spec:                                              
	  replicas: 1                                      # Para o replicat set, é informado a quantidade pod que serão criados e estarão ativos como padrão
	  template:                                        
		metadata:                                      
		  name: backend                                
		  labels:                                      
			app: backend                               
		spec:                                          
		  containers:                                  
		  - name: backend                              # declarando o nome do pod 
			image: essantos70/emsantos70:back_v2       # informando qual imagem usará para criar os containers 


Os modulos que serão disponibilizados a partir de um deployment são: Backend, FrontEnd e Mysql 

<strong> CronJob </strong>

As demais configurações que criarão PODs são os cronjobs, a construção segue o template para esta funcionalidade, ainda sim chamando as imagens que serão necessárias para o container dentro do POD (modulos no lab são Conectar e Cron): 

	apiVersion: batch/v1                                # Informando a versão da API
	kind: CronJob                                       # Informando que está sendo criado um cronjob
	metadata:                                           
	  name: conecta                                     
	spec:                                               
	  schedule: "*/1 * * * *"                           # Declara os momentos que o POD fará a execução (neste caso é a cada um minuto) 
	  concurrencyPolicy: Forbid                         # Declara a política de concorrencia caso haja um POD em execução
	  jobTemplate:                                      
		spec:                                           
		  template:                                     
			spec:                                       
			  containers:                               
			  - name: conecta                           # Declara o nome do POD que será criado a partir do CronJob 
				image: essantos70/emsantos70:v1_conecta # Declara a imagem usada para criar o container usado no POD 


<strong> ConfigMap </strong> 

Para o caso de necessidade de declarar variáveis e seus valores para que sejam usados nos containers, a forma viável é por meio de configs maps>. No lab foi muito utilizado para informar dados de conexão com o banco de dados para os PODs que necessitavam dessa informação. A seguir observaremos a construção desse config map: 

	apiVersion: v1              # Versão da API 
	kind: ConfigMap             # Declarando ser configMap
	metadata:                   
	  name: confimapbackend     
	data:                       # A partir deste ponto, é declarado as variáveis e seus valores
	  db_user: root             
	  db_pass: passwordRoot     
	  db: mimosa                

Um pouco mais a frente, observaremos como um configMap é referenciado em um deployments (para um melhor entendimento, veja o código completo de backend):  

        envFrom:
          - configMapRef:
              name: confimapbackend #informa qual configMap o Pod deve usar 
 
Quando se pretende fazer uso de apenas um valor do configMap, será possível por meio das declarações a seguir:
      env: 
	[…] 
          - name: pass
            valueFrom:
              secretKeyRef:
                name: db-user-pass # O configMap 
                key: pass          # A chave 

Neste lab, as ConfigMap foram utilizadas tanto em CronJob e Deployments: 

<strong> Volumes </strong>

Existe alguns tipos de volumes, tanto aqueles que podem ser usados no próprio host (como é o caso aqui), quanto aqueles utilizados na Nuvem (os PV e PVC) - maiores detalhes consulte a documentação. Basicamente, deixa um diretório/volume externo disponível dentro do container, assim, arquivos e outros podem ser salvos externamente (mount point) 

No caso de criação de volumes usaremos o hostPath no Deployment, referenciando um diretório que consta na VM e disponibilizando dentro do container. A seguir, temos a referencia do diretório externo: 

      volumes:
      - name: dataset
        hostPath:
          path: /dataset/
          type: DirectoryOrCreate

Posteriormente informamos, onde no POD, será disponibilizado: 

      - name: backend
        image: essantos70/emsantos70:back_v2
        [...]
        volumeMounts:
          - mountPath: /dataset/
            name: dataset

Com isso, o diretório /dataset na VM, será montado/disponibilizado em /dataset dentro do POD, todos os exemplos neste lab seguirá esse modelo . 


<strong> Services </strong>

Estas configurações basicamente deixa um POD acessível para outro POD e / ou para o mundo externo. Foram usado algumas parametrizações como : ClusterIP, NodeIP e Loadbalance.

	apiVersion: v1
	kind: Service


	[...]
	spec:
	  type: LoadBalancer
	  ports:
		- port: 7777
		  targetPort: 7777
		  nodePort: 30008
	  clusterIP: 10.0.171.239

	[...]
	  type: ClusterIP
	  ports:
		- port: 3306
	  clusterIP: 10.104.233.99

	[...]
	  type: NodePort
	  ports:
		- port: 80
		  targetPort: 80
		  nodePort: 30007


<strong> Secrets </strong>  

As secrets tem algumas funcionalidades, dentre elas, armazenamento de senha e armazenamentos das chaves de certificados para comunicação TLS. 

Note que, existe uma pagina neste wiki para dar mais detalhes tanto em uso com ingress como a passagem de senha para um POD. 

A recuperação da senha a partir de um secret é feito da mesma forma que recuperando o valor de um configMap, vejamos um exemplo: 

            valueFrom:
              secretKeyRef:
                name: db-user-pass
                key: pass 


<strong> HPA </strong>

Horizontal Auto Scaling Pod (HPA ), tem com a princiapal atribuição o escalonamento horizontal dos PODS, monitorando o uso em recursos atribuídos a ele, e no caso de necessidade multiplicando esses PODs para que possam suportar a carga recebida. 
Para o uso do HPA, é necessário a ativação do addon "metrics-server" no minikube, caso contrário a funcionalidade não conseguirá monitorar o uso de memoria e CPU para cado POD. 
	#Ativando o addon 
	minkube addons list
	minikube addons enable metrics-server

O parâmetro TOP do kubectl é uma outra forma de monitorar quanto de recurso o POD está utilizando, sendo possível fazer os estudos necessários caso não saiba quanto alocar de memoria e cpu. 
	kubectl top pod 

Para uso do HPA, será necessário atribuir os recursos que ficarão reservados ao POD em execução. Vejamos a seguir a atribuição realizada neste lab: 


    spec:
      containers:
      - name: xx
        image: x
        [...]
        resources:
          requests:
            memory: "200Mi"
            cpu: "40m"
          limits:
            memory: "300Mi"
            cpu: "100m"

A seguir veremos alguns trechos relacionados as configurações para HPA: 

		apiVersion: autoscaling/v2beta2
		kind: HorizontalPodAutoscaler
		[…]
		spec:
		  scaleTargetRef: #Neste trecho você declara qual deployment esse HPA irá monitorar 
		[..]
		  minReplicas: 1 #qual o minimo de PODs  
		  maxReplicas: 4 #quantas replicas podem ser disponibilizadas 
		  metrics:
			- type: Resource 
			  resource:
				name: cpu # Qual recursos será monitorado 
				target:
				  type: Utilization	#tipo de monitoração 
				  averageUtilization: 90  #medida que, se alcançada o HPA irá criar uma nova replica. 

Para monitorar o comportamento do HPA, basta realizar o get pelo ctl: 

		kubectl get hpa –watch 

		Desta forma você observa o progresso de cada HPA 

		kubectl get hpa --watch
		NAME            REFERENCE             TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
		back-end-hpa    Deployment/backend    <unknown>/90%   1         4         0          6s
		front-end-hpa   Deployment/frontend   10%/50%         1         10        1          6d1h
		back-end-hpa    Deployment/backend    100%/90%        1         4         1          15s
		back-end-hpa    Deployment/backend    100%/90%        1         4         2          30s
		back-end-hpa    Deployment/backend    90%/90%         1         4         2          45s


		kubectl get pod
		NAME                            READY   STATUS      RESTARTS        AGE
		backend-6cf4645d58-bhsdz        1/1     Running     1 (3h44m ago)   5d14h
		backend-6cf4645d58-dwmm5        1/1     Running     0               44s

Veja a validação do HPA<a href="https://github.com/e-s-santos/kube/wiki/HPA---Processamento-de-arquivos"> nesta página </a>, 

<strong>Video do lab em funcionamento</strong> 
https://github.com/e-s-santos/kube/blob/main/envLab.rar