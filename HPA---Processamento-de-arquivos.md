### Geral 


### Sem HPA


### Com HPA 

Uma vez inserido o HPA, é possível monitorar através do comando: 

`kubectl get hpa`

`kubectl top pods`

A seguir iremos ver o histórico dos dados obtidos pelo HPA a partir do metric-server no minkube, além disso, o processamento e memoria de cada POD.
![hist](https://github.com/e-s-santos/kube/blob/main/img/chpa_hist_proc.PNG)


### Resultado 

Os testes com 14 datasets de 300kb tiveram resultados interessantes:
 
1. Tempo médio sem HPA: 25 Seg
1. Tempo médio com HPA: 24 Seg
1. Tempo total sem HPA: 6Min24
1. Tempo total com HPA: 4Min45

Neste cenário o tempo médio está praticamente igual, com diferença de um seg para HPA, já o tempo total vem sendo bem expressivo, uma vez que podemos observar quase dois minutos de ganho quando usado a funcionalidade de HPA (Horizontal Pod AutoScaling).  


Na imagem a seguir observamos dois grupos de colunas: 
1. O primeiro grupo a esquerda veremos as datas do mesmo modo que foram tirados do banco de dados 
2. O segundo grupo a direita, observamos as datas ordenadas, para que saibamos quem iniciou primeiro e quem finalizou por último, desta forma, calculando o período decorrido corretamente. 

![resultado](https://github.com/e-s-santos/kube/blob/main/img/resultado1.PNG)