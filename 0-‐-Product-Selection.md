# Choix de la solution de monitoring

## L'éditeur
* [Au sujet de Prometheus](https://prometheus.io/docs/introduction/overview/)

## Licence
Contrainte : soit gratuite, soit licence académique

* Prometheus est sous la licence [Apache 2.0](https://github.com/prometheus/prometheus/blob/main/LICENSE)

Utilisation de la [dernière version stable du projet](https://prometheus.io/download/). Le support de la [version 2.45 arrivant à expiration prochainement](https://prometheus.io/docs/introduction/release-cycle/)
* 2.51
  - [Releases notes](https://github.com/prometheus/prometheus/releases)

## Aspects techniques

### Serveur
####  OS supporté
Contrainte : distribution Linux

Sur [la documentation d'installation officielle](https://prometheus.io/docs/prometheus/latest/installation/), aucun OS n'est clairement indiqué comme choix. Ils préconisent l'utilisation de container docker. Prometheus est disponible sur les distributions Linux, la plupart des autres explications se font sur Ubuntu.

* Ubunu 22.04

#### Dimensionner le serveur
Contrainte : identifier les pré-requis en fonction de l'utilisation

La documentation officielle de prometheus ne spécifie pas les pré-requis hardware mais cette [source tiers](https://www.oreilly.com/library/view/hands-on-infrastructure-monitoring/9781789612349/bc69aa2f-7482-421f-b070-9116ca39cae7.xhtml) traite la question.

| Monitored Nodes  | Monitored Services  | Hard Drive Space  | CPU Cores  | RAM  |
|:-:|:-:|:-:|:-:|:-:|
|1-10|5-10|50 GB|2|4 GB|


Nous allons donc opter pour une instance AWS de type [m5a.large](https://aws.amazon.com/ec2/instance-types/) présentant les caractèristiques suivantes:

| vCPU  | Mem(GiB)  | Network Performance (Gbps)  |
|:-:|:-:|:-:|
|2|8|Up to 10|

#### Système d'écoute
Contrainte: CPU, RAM, HDD

* [Documentation pour l'écoute du CPU et du disque](https://www.tigera.io/learn/guides/prometheus-monitoring/prometheus-metrics/)

Contrainte: Service

* [Documentation pour l'observabilité de service](https://observability.thomasriley.co.uk/prometheus/configuring-prometheus/using-service-monitors/)

#### Système d'alerte

* [Alertmanager](https://prometheus.io/docs/alerting/latest/configuration/)

Contrainte : réseau sociaux 

* [Alertmanager Webhook Receiver](https://prometheus.io/docs/operating/integrations/#alertmanager-webhook-receiver)

Contrainte : création d'un ticket (ticketing)

* [Alertmanager Webhook Receiver](https://prometheus.io/docs/operating/integrations/#alertmanager-webhook-receiver)

### Clients
Contrainte: multiplatforme (windows et linux)
Contrainte : réaliser des actions (redémarrer un service, relancer un client)

* [Windows](https://github.com/prometheus-community/windows_exporter)
* [Linux](https://github.com/prometheus/node_exporter)

### Schéma Architecture
Contrainte : architecture logicielle (serveur web, serveur applicatif, serveur de base de données

```mermaid
graph LR;
	
	 subgraph Webhook
  Discord
  end
  
  subgraph ps[Prometheus server]
	  httpsrv[Apache2 HTTP Server]
	  tsdb[Local TSDB]
	  am[Alertmanager]
	  httpsrv -->|stores metrics| tsdb
  end
  
  subgraph clients
		  Win
		  Deb
	  end
	subgraph Visualization
    tsdb<-->|queries metrics| Grafana[Grafana Dashboard]
  end  
	  
  ps <--Pull metrics--> clients
  am --Push alerts --> Discord
```

| Logical component  | Name  | Version  |
|:-:|---|---|
|HTTP Server|Apache2|?|
|Local TSDB|Inclu dans Prometheus|?|
|Alertmanager|?|?|
|Vizualiser|Grafana|?|

Contrainte réseau : ports, protocoles

* Les ports sont disponibles sur le [wiki github du projet](https://github.com/prometheus/prometheus/wiki/Default-port-allocations)

| Port | Protocol | Component |
| ---- | -------- | --------- |
| 9090 | http | Prometheus server |
| 9091 | http | Pushgateway |
| 9092 | n/a | UNALLOCATED (to avoid collision with Kafka) |
| 9093 | http | Alertmanager |

* Exporters

| Port | Exporter                |
|------|-------------------------|
| 9261 | Grafana Exporter        |
| 9823 | Grafana Alerts Exporter |
