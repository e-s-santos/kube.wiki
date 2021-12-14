### Geral 

Neste cenário será avaliado o processamento de arquivos com o POD de backend de forma unitária e múltipla. Os recursos para cada pod em cpu e memoria estão definidos da seguinte forma: 

`        resources:</ br> 
          requests:</ br>
            memory: "200Mi"</ br>
            cpu: "40m"</ br>
          limits:</ br>
            memory: "300Mi"</ br>
            cpu: "100m"</ br>
`

1. 7 Arquivos enviados a partir do front
1. de tempos em tempos o POD cron irá informar para o backend os arquivos à serem analisados
1. Este por sua vez, fará o controle e analisará um arquivo de cada vez. 

Para o backend o controle é feito da seguinte forma: 

Uma vez que é informado que há um arquivo à ser analisado, ele verifica a tabela proc e identifica se pode analisar o arquivo, a seguir o status e seus significados. 

> 0 - O POD / Container está analisando um arquivo ;
> 1 - O POD / Container está disponível para analisar um arquivo;

Posteriormente será marcado na tabela 'arquivo' a flag para informar que o arquivo está sendo analisado, e ao termino que o processamento acabou. A seguir os status e seus significados: 

> 0 - Arquivo ainda não foi analisado ;
> 1 - Arquivo sendo analisado ;
> 2 - Analise concluída



### Sem HPA

O processamento foi como esperado e definido em código e configurações (vide página home) 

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