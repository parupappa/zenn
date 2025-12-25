---
title: "Datadog GPU Monitoring で実現する GPU 監視"
emoji: "⚙️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ['Datadog', 'GPU', 'オブザーバビリティ']
published: true
---
こんにちは！
Datadog Advent Calendar 2025 の 12/15 担当の [@866mfs](https://x.com/866mfs)です。

https://qiita.com/advent-calendar/2025/datadog

みなさん、Datadog で **GPU監視** ができることをご存知でしょうか？

Datadog では現在、GPU Monitoring という機能を Preview にて提供しています。

https://www.datadoghq.com/product-preview/gpu-monitoring/

この記事では **Datadog GPU Monitoring** という機能に触れつつ、それ以外の方法でも GPU 監視が Datadog で実現できることを紹介していこうと思います。

# Datadog GPU Monitoring
## GPU Monitoring で出来ること
まず最初に Datadog の GPU Monitoring で何が見れるのかをみていきます。

こちらが全体的に出来ることがまとまっている内容です！

https://www.datadoghq.com/blog/datadog-gpu-monitoring/

### GPU Fleet Level View
GPU Fleet Level View では、GPU を搭載している Host（Node） と GPU Device 自体を監視することができます。

![alt text](../images/datadog-gpu-monitoring/gpu-fleet-view.png)

取得できる Metrics はこちらに公開されています。（Datadog 独自での Metrics 定義もあります）

すべての GPU Metrics は `gpu.`から始まる Prefix を持っています。

https://github.com/DataDog/integrations-core/blob/master/gpu/metadata.csv

また、取得された GPU Metrics を元に Datadog 側で効率的な GPU の使い方ができるようにサジェストしてくれ流ようにもなります。

例えば、以下の画像の `gpu.sm_active:>1` の場合だと、SM（Streaming Multiprocessor）^[GPU の中核的な並列処理ユニット（CPUでいう「コア」に相当）] が並列にスレッドを処理することで、GPU の高い処理能力を実現するのですが、SM がアクティブ割合が低いということは、その分 GPU の性能が無駄になっているというインサイトが指摘されています。

つまり、GPU は動いているけど、効率的に使用されていない、SM の多くがアイドル状態となっているので、プロファイリング
や計算処理中心のワークロードに再設計することがネクストアクションとして認識することが可能となります。


![alt text](../images/datadog-gpu-monitoring/gpu-fleet-view2.png)

GPU はお高いのでコストについても最適になるように監視したいと思います。

[Datadog Cloud Cost Management](https://docs.datadoghq.com/cloud_cost_management/reporting/explorer/#create-a-cost-monitor) と連携することで、使用量からコスト`GPU IDLE COST` を算出することが可能です。

これによって、`H100`を使っていたけど、実は`A100`でも良いよねという議論ができたり、GPU インスタンスのサイズをダウンさせるといったコストパフォーマンス高く、GPU / クラウドワークロードを使用することが可能です。 

![alt text](../images/datadog-gpu-monitoring/gpu_monitoring_03.png)

### GPU Monitoring in Kubernetes Explorer
特に GPU 搭載の K8s Cluster（GKE, EKSなど） を使用しているケースは多くあるかと思います。

![alt text](../images/datadog-gpu-monitoring/gpu-k8s.png)

### GPU Network Performance

![alt text](../images/datadog-gpu-monitoring/gpu_monitoring_04.png)

## GPU Monitoring のアーキテクチャ

## GPU Monitoring の今後

# Nvidia DCGM Exporter Integration

Datadog のネイティブの GPU Monitoring の他にも一般的な方法から GPU Metrics の監視を行うことが可能です。

代表的なものは、[NVIDIA DCGM (Data Center GPU Manager)](https://developer.nvidia.com/dcgm) です。

Datadog では、[Nvidia DCGM Exporter Integration](https://docs.datadoghq.com/integrations/dcgm/?tab=hostdocker) を提供しており、いわゆる DCGM Metrics を簡単に取得することができます。

Host, Container, Kubernetes すべてに対応しているので、オンプレ GPU インスタンスや 各 クラウドプロバイダーの GPU 搭載のマネージド K8s Cluster でも GPU Metrics を監視することができます。

![alt text](../images/datadog-gpu-monitoring/nvidia-dcgm-exporter-integration.jpg)

このあたりは従来だと [Prometheus, Grafana を駆使して頑張って GPU Metrics の収集と可視化を実施する](https://grafana.com/grafana/dashboards/14574-nvidia-gpu-metrics/)必要がありましたが、Datadog の中でも Datadog の機能を使いながら実現できるようになっています。


# Slurm Integration
GPU ワークロードの管理には、多くの場合 Slurm (Simple Linux Utility for Resource Management) を使います。

Slurm は大規模クラスターにおけるジョブスケジューリングと管理に使用される OSS のワークロードマネージャーです。

Slurm ではリソースの割り当て、ジョブキューの監視、そして高性能コンピューティング環境における並列ジョブとバッチジョブの効率的な実行を実現しますが、これらを監視できるように Datadog では Slurm Integration を提供しています。

https://docs.datadoghq.com/integrations/slurm/


Datadog で Slurm (Simple Linux Utility for Resource Management) を監視する Overview については[こちら](https://www.datadoghq.com/blog/monitor-slurm-with-datadog/)の Blog をご確認ください。

設定方法は以下の図のようになっており、Head Node と Worker Node それぞれに対して設定を行います。

![alt text](../images/datadog-gpu-monitoring/slurm-integration.jpg)

[Slurm の関する Metrics](https://docs.datadoghq.com/integrations/slurm/#data-collected-) が収集できるようになり、プリセットで以下のようなダッシュボードが使用可能となります。

![alt text](../images/datadog-gpu-monitoring/slurm-dashboard.png)

![alt text](../images/datadog-gpu-monitoring/slurm-dashboard2.png)

# まとめ
Datadog での GPU 監視がさまざまな観点から可能ということをお伝えしてきました。

会社や個人の大事な資産（高価）である GPU は日頃からモニタリングする仕組みを持っておくことが重要なので、この機会にぜひ Datadog の GPU Monitoring をお試しください！

12/16 は [@ryuichi_1208](https://x.com/ryuichi_1208) から DDOT のはなしがあります！


