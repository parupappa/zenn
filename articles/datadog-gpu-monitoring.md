---
title: "Datadog GPU Monitoring で実現する GPU 監視"
emoji: "⚙️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ['Datadog', 'GPU', 'オブザーバビリティ']
published: true
publication_name: datadog
---
こんにちは！
Datadog Advent Calendar 2025 の 12/15 担当の [@866mfs](https://x.com/866mfs)です。

https://qiita.com/advent-calendar/2025/datadog

みなさん、Datadog で **GPU監視** ができることをご存知でしょうか？

Datadog では現在、GPU Monitoring という機能を Preview にて提供しています。

https://docs.datadoghq.com/gpu_monitoring/

この記事では **Datadog GPU Monitoring** という機能に触れつつ、それ以外の方法でも GPU 監視が Datadog で実現できることを紹介していこうと思います。

# Datadog GPU Monitoring
## GPU Monitoring で出来ること
まず最初に Datadog の GPU Monitoring で何が見れるのかをみていきます。

こちらが全体的に出来ることがまとまっている内容です！

https://www.datadoghq.com/blog/datadog-gpu-monitoring/

### GPU Fleet Level View
GPU Fleet Level View では、GPU を搭載している Host（Node） と GPU Device 自体を監視することができます。

![alt text](/images/datadog-gpu-monitoring/gpu-fleet-view.png)

取得できる Metrics はこちらに公開されています。また、Datadog 独自での Metrics 定義もあり、`metadata.csv`に記載があります。

すべての GPU Metrics は `gpu.`から始まる Prefix を持っています。

https://github.com/DataDog/integrations-core/blob/master/gpu

また、取得された GPU Metrics を元に Datadog 側で効率的な GPU の使い方ができるようにサジェストしてくれ流ようにもなります。

例えば、以下の画像の `gpu.sm_active:>1` の場合だと、SM（Streaming Multiprocessor）^[GPU の中核的な並列処理ユニット（CPUでいう「コア」に相当）] が並列にスレッドを処理することで、GPU の高い処理能力を実現するのですが、SM がアクティブ割合が低いということは、その分 GPU の性能が無駄になっているというインサイトが指摘されています。

つまり、GPU は動いているけど、効率的に使用されていない、SM の多くがアイドル状態となっているので、プロファイリング
や計算処理中心のワークロードに再設計することがネクストアクションとして認識することが可能となります。


![alt text](/images/datadog-gpu-monitoring/gpu-fleet-view2.png)

GPU はお高いのでコストについても最適になるように監視できると嬉しいはずです。

そこで　[Datadog Cloud Cost Management](https://docs.datadoghq.com/cloud_cost_management/reporting/explorer/#create-a-cost-monitor) と連携することで、使用量からコスト`GPU IDLE COST` を算出することが可能です。

これによってこれまで、GPU に `H100` を使っていたけど、実は `A100` でも良いよねという議論ができたり、GPU インスタンスのサイズをダウンさせるといったコストパフォーマンス高く、GPU / クラウドワークロードを使用することが可能です。

![alt text](/images/datadog-gpu-monitoring/gpu_monitoring_03.png)

### GPU Monitoring in Kubernetes Explorer
特に GPU 搭載の K8s Cluster（GKE, EKSなど） を使用しているケースは多くあるかと思います。

Kubernetes Cluster を監視する中で、`GPU USAGE` などの GPU Metrics も合わせて確認することが可能です。

![alt text](/images/datadog-gpu-monitoring/gpu-k8s.png)

### GPU Network Performance
[こちらのブログ](https://www.datadoghq.com/blog/datadog-gpu-monitoring/#detect-hardware-and-networking-issues-impacting-performance)にありますが、少し将来的な Capability としてお伝えすると、GPU Network Performance という機能も出てくる予定となっています。

GPU間/ホスト間のデータ転送レイヤーに関わるボトルネックを特定するための指標群（例：PCIe/NVLink のスループットやエラー、プロセス単位の転送状況など）を可視化することが可能となります。

これにより、学習・推論ジョブの実行時間が伸びてしまっている要因が「 GPU 計算不足」か「データ搬送（ネットワーク/バス）起因」かを切り分け、プロビジョニング最適化（過大/過小）やコスト抑制につなげられます。

![alt text](/images/datadog-gpu-monitoring/gpu_monitoring_04.png)

## GPU Monitoring のアーキテクチャ
GPU Monitoring には eBPF が使用されるようになり、大幅に Setup の手間が短縮されました。

これまでは、eBPF を使用せず DCGM Exporter を使用する形式でした。
1. Datadog Agent のインストール
2. NVIDIA DCGM Exporter Integration 有効化
3. Datadog Agent と DCGM Exporter の連携
   1. Agent の設定ファイルで DCGM Exporter のエンドポイントを指定
4. Datadog で確認

ですが、Datadog Agent の system‑probe と eBPF によりプロセス/Pod 等の文脈を取得し、NVML 経由でデバイス属性・温度・電力・メモリ・PCIe/NVLink などのGPUメトリクスを取得することが可能となりました（つまり、DCGM 依存なし）

純粋な ホストGPUインスタンスの場合は、Datadog Agent の設定ファイルに以下を追記するだけで収集が可能となります。

```yaml:/etc/datadog-agent/datadog.yaml
gpu:
  enabled: true
```

```yaml:/etc/datadog-agent/system-probe.yaml
gpu_monitoring:
  enabled: true
```

詳細はこちらの [Setup Document](https://docs.datadoghq.com/gpu_monitoring/setup/?tab=linuxnoncontainerized) をご確認ください。


# Nvidia DCGM Exporter Integration

Datadog のネイティブの GPU Monitoring の他にも一般的な方法から GPU Metrics の監視を行うことが可能です。

代表的なものは、[NVIDIA DCGM (Data Center GPU Manager)](https://developer.nvidia.com/dcgm) です。

Datadog では、[Nvidia DCGM Exporter Integration](https://docs.datadoghq.com/integrations/dcgm/?tab=hostdocker) を提供しており、いわゆる DCGM Metrics を簡単に取得することができます。

Host, Container, Kubernetes すべてに対応しているので、オンプレ GPU インスタンスや 各 クラウドプロバイダーの GPU 搭載のマネージド K8s Cluster でも GPU Metrics を監視することができます。

![alt text](/images/datadog-gpu-monitoring/nvidia-dcgm-exporter-integration.jpg)

このあたりは従来だと [Prometheus, Grafana を駆使して頑張って GPU Metrics の収集と可視化を実施する](https://grafana.com/grafana/dashboards/14574-nvidia-gpu-metrics/)必要がありましたが、Datadog の中でも Datadog の機能を使いながら実現できるようになっています。


# Slurm Integration
GPU ワークロードの管理には、多くの場合 Slurm (Simple Linux Utility for Resource Management) を使います。

Slurm は大規模クラスターにおけるジョブスケジューリングと管理に使用される OSS のワークロードマネージャーです。

Slurm ではリソースの割り当て、ジョブキューの監視、そして高性能コンピューティング環境における並列ジョブとバッチジョブの効率的な実行を実現しますが、これらを監視できるように Datadog では Slurm Integration を提供しています。

https://docs.datadoghq.com/integrations/slurm/


Datadog で Slurm (Simple Linux Utility for Resource Management) を監視する Overview については[こちら](https://www.datadoghq.com/blog/monitor-slurm-with-datadog/)の Blog をご確認ください。

設定方法は以下の図のようになっており、Head Node と Worker Node それぞれに対して設定を行います。

![alt text](/images/datadog-gpu-monitoring/slurm-integration.jpg)

[Slurm の関する Metrics](https://docs.datadoghq.com/integrations/slurm/#data-collected-) が収集できるようになり、プリセットで以下のようなダッシュボードが使用可能となります。

![alt text](/images/datadog-gpu-monitoring/slurm-dashboard.png)

![alt text](/images/datadog-gpu-monitoring/slurm-dashboard2.png)


## GPU Monitoring の今後

GA になるのを期待してお待ちください😇


# まとめ
Datadog での GPU 監視がさまざまな観点から可能ということをお伝えしてきました。

会社や個人の大事な資産（高価）である GPU は日頃からモニタリングする仕組みを持っておくことが重要なので、この機会にぜひ Datadog の GPU Monitoring をお試しください！

12/16 は [@ryuichi_1208](https://x.com/ryuichi_1208) から Datadog の好きなところのお話があります！

https://ryuichi1208.hateblo.jp/entry/2025/12/25/143831

