## Resumo 

Neste Lab, com o objetivo de aprendizado faremos alguns testes de algumas funcionalidades kubernetes, um pequeno ambiente será construído permitindo testar e entender algumas das funcionalidades, tais como: 

* Deployments > ReplicaSet > Pods 
* ConfigMap 
* CronJob 
* Services : ClusterIP, NodeIP e LoadBalance* (este último ainda verificando com mais detalhes) 
* Ingress (de forma básica)
* Volumes (especificamente Hostpath, PV e PVC não será observado dado que é um teste em on-premisse em VM) 
* HPA - Horizontal Pod Autoscaling: este último observando métricas quando auto escalado. 
* Secret - armazenamento de senha e TLS

Todo o material foi avaliado a partir de treinamentos, e em consultas na internet.

Como processo de usuário de "negócio", veremos o seguinte fluxo: 

> o Usuário deseja fazer o treino de um dataset, deste modo: 
1. O usuário a partir de uma página amigável enviará o dataset para ser analisado 
2. Um processo informará o ambiente que o arquivo está pronto e pode ser analisado (incluindo o arquivo em base) 
3. Um segundo processo identificará os arquivos pendentes e informará o backend 
4. backend fará a analise e entregará o resultado 

Umas das funcionalidades que farei alguns testes será o autoscaling, pois um dos grandes motivadores do LAB foi o desejo de observar esta funcionalidade em execução. 


O Desenho do ambiente para validar segue logo abaixo: 


![LAB](https://github.com/e-s-santos/kube/blob/main/Lab.drawio.png)


### Detalhe do LAB 
|Escopo| Detalhes | 
| --- | ---| 
| Frontend | <div align="justify"><p> Consiste de um POD criado a partir de um contêiner HTTPD acomplando códigos html e php. Ambos os códigos foram obtidos na internet e adaptados a necessidade do lab. O objetivo é simplesmente permitir que o usuário selecione um arquivo e envie a um repositório para posterior análise do modulo de backend. </p> <p>O usuário acessará a página intermediado pelo Ingress Nginx, sendo possível fazer o acesso a partir de outro endereço e porta especifico exposto por outra funcionalidade (Service : Nodeport).</p> <p> <strong> Nota </strong>: O Frontend apenas recepcionará a arquivo, não o registrando em banco de dados. Essa função ficará a cargo do cronjob conecta. </p> </div>| 
| Conecta | <div align="justify"><p> Dado que o Frontend não registrar as recepções em banco de dados, o Cronjob Conecta o fará. </p> <p>Esta é uma funcionalidade semelhante ao contrab linux, onde, programamos a execução de um código em determinado período de tempo, no entanto, aqui, o cronjob criará um pod que executará uma ação codificada. </p> <p> Em nosso lab, este cronjob coletará os arquivos recepcionados pelo Front e salvará em banco de dados, tornando os arquivos conhecidos. </p> </div>| 
| Cron | <div align="justify">Este é mais um cronjob que executará de tempos em tempos. O modulo ficará procurando arquivos em base, que ainda não processados, enviando aqueles que encontra para o Backend. Ele executará independente de haver arquivos pendentes de análise, dessa forma, garantindo que caso algum novo seja recepcionado, este seja analisado.  </div>| 
| Backend | <div align="justify"> <p> O Backend é responsável por recepciona os datasets que precisam ser analisados e treinados, entregando um modelo final de regressão logística múltipla. O código é simples, feito somente para gerar processamento para validações gerais de HPA e retorno ao usuário das variáveis consideradas importantes para um modelo (treino). </p> <p>Ele expõe uma API que ficará aguardando requisições do Cron, informando que há arquivos pendentes para serem processados. O tratamento será de um arquivo por vez e o output será gravado em arquivo num ponto de montagem (volume), bem como o controle de arquivos processados feito em banco de dados. </p> <p> <strong> Nota: </strong>  além do Cron, o usuário poderá enviar a partir do postman, requisições para que determinado arquivo seja analisado, uma vez que o ‘service’ configurado expõe um meio de comunicação acessível ao usuário</p> </div>  |
| Banco de dados| Banco de dados mysql para armazenar os dados dos testes|