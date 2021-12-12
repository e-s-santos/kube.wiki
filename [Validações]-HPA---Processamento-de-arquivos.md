### Sem HPA

Neste cenário será avaliado o processamento de arquivos com o POD de backend de forma unitária. Os recursos para cada pod em cpu e memoria são os seguintes: 

`        resources: \n
          requests:
            memory: "200Mi"
            cpu: "40m"
          limits:
            memory: "300Mi"
            cpu: "100m"
`

1. 7 Arquivos enviados a partir do front
1. POD cron inseriu os registros em tabela 
1. POD conecta informa o backend que deve fazer analise do(s) arquivo(s)


![.](https://github.com/e-s-santos/kube/blob/main/img/2021-12-12%2019_30_35-root%40teste_%20_opt_kube_lab.png)