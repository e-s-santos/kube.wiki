## Resumo 

Neste Lab, será feito alguns testes com objetivo de aprendizado em kubernetes e algumas de suas funcionalidades, tais como: 

* Deployments > DataSet> Pods 
* ConfigMap 
* CronJob 
* Services : ClusterIP, NodeIP e LoadBalance* (este último ainda verificando com mais detalhes) 
* Ingress (muito básico)
* Volumes (especificamente Hostpath, PV e PVC não será observado dado que é um teste em on-premisse em VM) 
* HPA - Horizontal Pod Autoscaling: este último observando métricas quando auto escalado. 

Como processo de usuário de "negócio", veremos o seguinte fluxo: 

> o Usuário deseja fazer a regressão logística de um ou mais dataset, deste modo: 
1. O usuário a partir de uma página amigável enviará o dataset para ser analisado 
2. Um processo informará o ambiente que o arquivo está pronto e pode ser analisado (incluindo o arquivo em base) 
3. Um segundo processo identificará os arquivos pendentes e informará o backend 
4. backend fará a analise e entregará o resultado 

Nota.: Será possível disponibilizar uma URL para retry (ainda verificando) 

Umas das funcionalidades que farei alguns testes será o autoscaling, pois um dos grandes motivadores do LAB foi o desejo de observar esta funcionalidade em execução. 


O Desenho do ambiente para validar segue logo abaixo: 


![LAB](https://github.com/e-s-santos/kube/blob/main/Lab.drawio.png)


### Detalhe do LAB 
|Front End | Front | 
| --- | ---| 
