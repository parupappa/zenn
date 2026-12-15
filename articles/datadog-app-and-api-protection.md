---
title: "Datadog App and API Protection で始めるアプリケーション & API セキュリティ"
emoji: "🛡️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ['Datadog', 'Security', 'AAP', 'Observability']
published: true
publication_name: datadog
---
# はじめに
こんにちは 👋 Datadog Advent Calendar 2026 の 12/12 担当の [parupappa](https://x.com/866mfs) です。

https://qiita.com/advent-calendar/2026/datadog

みなさん、Datadog で **アプリケーションや API のセキュリティ対策** ができることをご存知でしょうか？

Datadog には **App and API Protection（通称：AAP）** という機能があります。

以前は **Application Security Management（ASM）** と呼ばれていましたが、ランタイムの脅威検知に加えて、API の検出やポスチャ管理、防御までをカバーするようになり、名前が変わりました。

https://docs.datadoghq.com/security/application_security/

この記事では、AAP で何ができるのか、どういう仕組みで動いているのか、どう始めればよいのかを紹介します。

はじめに言っておくと、AAP は Datadog の中でもかなりニッチプロダクトの一つとなるので、これを機に **「AAP はいいぞぉ👍」** と思ってもらえると嬉しいです。

# App and API Protection とは
一言で言うと、**APM のトレースを使って、アプリケーションと API への攻撃を検知・調査・防御する機能**です。

従来の WAF はアプリケーションの「手前」でリクエストを検査するので、
- その攻撃が実際にアプリケーションのどのコードに届いたのか
- 本当に影響があったのか（誤検知ではないのか）

までは分かりにくい、という課題がありました。

AAP は **アプリケーションの中（APM のトレーシングライブラリ）** で動くので、攻撃リクエストを **トレース・ログ・インフラのメトリクスと紐づけて** 見ることができます。
「どの攻撃が、どのサービスの、どのエンドポイントに来て、DB にどんなクエリが投げられたか」まで一つの画面で追えるのが大きな特徴です。

AAP の機能は、大きく次の 2 つに分かれます。

| 分類 | できること |
| --- | --- |
| API Discovery & Posture Management | API の自動検出、認証のないエンドポイントなどリスクのある API の可視化、OWASP API Top 10 などに基づくポスチャ評価 |
| Runtime Threat Detection & Protection | インジェクション攻撃やアカウント乗っ取り（ATO）などのリアルタイム検知、In-App WAF / Exploit Prevention によるブロック |

# App and API Protection は誰のためのプロダクトなのか？
これはもう一言で言うと、**開発者（プロダクトエンジニア / アプリケーションエンジニア）のためのプロダクト** になります。

よくセキュリティ系のプロダクトだと PSIRT チームや SRE、あるいは組織横断のセキュリティチームのような部門がペルソナとなりますが、**AAP は開発者がプロダクト開発サイクルの中で、継続的にセキュリティ的な取り組みを行えるようにするものです。**

検討の入り口として、PSIRT / SRE などが検討することがありますが、現実的に AAP の実運用を行なっていくのは 各プロダクトチームとなります。

# AAP の主な機能
## API Discovery & Posture Management
### API の自動検出（API Catalog）
AAP を有効にすると、サービスが公開している API エンドポイントが **トラフィックから自動で検出** されます。

「ドキュメントに載っていない API」や「誰も管理していない古いエンドポイント」は、攻撃者にとって狙いやすい入り口です。
実際のトラフィックをもとに一覧化されるので、**本当に公開されている API の棚卸し** ができます。

**Overview > API Posture** の Coverage Map を見ると、どこから API が検出されているのかが分かります。
AAP や分散トレーシングのトラフィックだけでなく、ソースコード、Software Catalog の OpenAPI 定義、API Gateway などのクラウド連携からもエンドポイントが集められます。
集めたエンドポイントは検知ルール（Finding Rules）で評価され、深刻度ごとの API Findings として表示されます。

![API Posture の Coverage Map](/images/datadog-app-and-api-protection/api-posture-coverage-map.png)

### API のポスチャ評価
検出したエンドポイントは、セキュリティのベストプラクティスや OWASP API Top 10 などをもとにしたルールで評価されます。たとえば次のようなものです。

- 認証なしでアクセスできるエンドポイント
- 個人情報（PII）などの機密データを返しているエンドポイント
- 実際に攻撃を受けているエンドポイント

エンドポイントごとに具体的な指摘が出るので、どこから手を付けるべきかの優先度を決めやすくなります。

実際の画面を見てみます。
こちらは **Inventory > API Endpoints** の画面で、`web-store` というサービスで絞り込んでいます。

![API Endpoints 一覧](/images/datadog-app-and-api-protection/api-inventory-endpoints.png)

画面上部のサマリーで、API 全体のリスクを一目で把握できます。

| 項目 | 意味 |
| --- | --- |
| Shadow API | トラフィックがあるのに、API 定義（OpenAPI など）に載っていないエンドポイント |
| Orphan API | API 定義には載っているのに、トラフィックがないエンドポイント |
| With business logic | ログインや決済など、ビジネスロジックを持つエンドポイント |
| Processing sensitive data | 機密データを扱っているエンドポイント |
| Exposed to attacks | 実際に攻撃を受けているエンドポイント |
| With security findings | ポスチャ評価で問題が見つかったエンドポイント |

一覧では、エンドポイントごとに受けた攻撃の数（Attacks Detected/Blocked）、ポスチャの指摘（Findings）、ライブラリの脆弱性（Vulnerabilities）が並びます。
「攻撃を受けていて、しかも指摘や脆弱性もある」エンドポイントから対応する、といった判断がしやすくなります。

画面を右にスクロールすると、エンドポイントの性質も見られます。

![API Endpoints の認証・機密データ・公開範囲](/images/datadog-app-and-api-protection/api-inventory-posture.png)

たとえば枠で囲んだ `POST /checkout` を見ると、次のことが分かります。

- **Authentication**: `AUTHENTICATED`。認証がかかっている
- **Sensitive Data (Request)**: リクエストに `credentials:bearer_token` が含まれる
- **Sensitive Data (Response)**: レスポンスでメールアドレス（`pii:email`）を返している
- **Visibility**: `PUBLIC`。インターネットに公開されている
- **API**: Software Catalog の `Checkout API` に紐づいている

一方で、6 行目の `POST /customers` は、リクエストとレスポンスの両方でメールアドレスやパスポート番号（`pii:passport_number`）を扱い、`PUBLIC` なのに、Authentication が `UNDETECTED`（認証が検出されない）になっています。
こういうエンドポイントは、本当に認証なしで個人情報を返していないか、優先して確認すべきだと分かります。
コードを読んだり設計書を探したりしなくても、**実際のトラフィックから** こうした情報が自動で集まるのがポイントです。

さらに [Endpoint Scanning](https://docs.datadoghq.com/security/application_security/api_posture/endpoint_scanning/) を使うと、エンドポイントに外から到達できるか、認証がかかっているかを能動的に確認することもできます。

## Runtime Threat Detection & Protection
### 脅威の検知（Security Signals）
AAP には [すぐに使える検知ルール](https://docs.datadoghq.com/security/default_rules/?category=cat-application-security) が用意されているので、**自分でルールを書かなくても** 次のような脅威を検知できます。

- SQL インジェクションや XSS などのインジェクション攻撃
- 脆弱性スキャナーによるスキャン
- クレデンシャルスタッフィングやアカウント乗っ取り（ATO）
- ビジネスロジックの悪用

検知された攻撃は **Security Signal** としてまとめられ、[Security Signals Explorer](https://app.datadoghq.com/security) で確認できます。
Signal を開くと、攻撃の流れ（Attack Flow）、関連するトレース、攻撃元の IP やユーザー、推奨される対応策が一つのパネルに表示されます。

<!-- TODO: Security Signal パネルのスクリーンショット -->

### In-App WAF
AAP には **In-App WAF** が組み込まれていて、IP アドレス、User-Agent、ヘッダーなどの属性をもとに、悪意のあるリクエストを **アプリケーションの中でブロック** できます。

Remote Configuration が有効な Datadog Agent を使っていれば、**Datadog の UI から攻撃元の IP やユーザーをブロック** できます。アプリケーションの再デプロイは必要ありません。
（※ Cloud Run , Lambda などの Serverless 系のリソースについては Remote Configuration に対応していないので、UI 上からのブロックは行えません）

たとえば攻撃ツール（Zgrab）からのリクエストを検知したトレースでは、攻撃元の IP からそのまま **Block IP** を選べます。

![トレースから攻撃元 IP をブロック](/images/datadog-app-and-api-protection/waf-trace-block-ip.png)

ブロックする期間を決めて、正規のトラフィックへの影響を確認してから実行できます。

![Block IP の設定画面](/images/datadog-app-and-api-protection/waf-block-ip-dialog.png)

ブロックした IP やユーザーは **Policies > Denylist** で一覧として管理できます。いつ・どこからブロックしたのか（手動か、検知ルールによる自動ブロックか）や、ブロックの範囲・期間をまとめて確認できます。

![Denylist の一覧](/images/datadog-app-and-api-protection/waf-denylist.png)

### Exploit Prevention（RASP）
In-App WAF をすり抜けた攻撃を止めるのが **Exploit Prevention** です。
RASP（Runtime Application Self-Protection）の技術を使い、次の脆弱性への攻撃を防ぎます。

- SQL インジェクション（SQLi）
- Server-Side Request Forgery（SSRF）
- Local File Inclusion（LFI）
- コマンドインジェクション

Exploit Prevention のルールは In-App WAF のポリシーの中で管理されていて、ルールごとに **Monitoring（検知のみ）** と **Blocking（ブロック）** を切り替えられます。
まずは Monitoring で様子を見て、問題がなければ Blocking に切り替える、といった段階的な導入ができます。

![Exploit Prevention のルール](/images/datadog-app-and-api-protection/exploit-prevention-rules.png)

In-App WAF との違いは、**アプリケーションが実際に何をしたか**（実行した SQL、アクセスしたファイルなど）まで見ている点です。

たとえば SQL インジェクションの場合、Exploit Prevention は SQL を実行する直前にパースし、ユーザーの入力によってクエリの意味が変わっていないか（入力が複数の SQL トークンとして解釈されていないか）を確認します。
変わっていればインジェクションと判断してブロックします。

リクエストの見た目だけで判断するのではなく **実際にクエリが改ざんされたかどうか** で判断するので、誤検知が少ないのがポイントです。
また、検知にはスタックトレースが付くので、**脆弱性がコードのどこにあるのか** まで分かります。

https://docs.datadoghq.com/security/application_security/threat_protection/exploit-prevention/

# 仕組み
AAP は、APM のトレーシングライブラリ（Datadog SDK）に組み込まれたセキュリティ機能を有効にすることで動きます。

```mermaid
flowchart LR
    U[Client / Attacker] -->|Request| P[Proxy / Ingress]
    P --> A[Application<br/>+ Datadog SDK]
    A -->|Traces + Security events| AG[Datadog Agent]
    AG --> DD[Datadog<br/>App and API Protection]
    DD -.->|Remote Configuration<br/>ブロックルール配信| AG
    AG -.-> A
```

1. Datadog SDK が、リクエストやアプリケーションの動き（SQL の実行、ファイルへのアクセスなど）を検査する
2. 攻撃の疑いがあるリクエストは、トレースにセキュリティ情報が付いて Datadog に送られる
3. Datadog 側で検知ルールが評価され、Security Signal が作られる
4. UI でブロックを設定すると、Remote Configuration でルールが SDK に配信され、アプリケーションの中でブロックされる

アプリケーションに SDK を入れられない場合は、**NGINX / Envoy / HAProxy などのプロキシや、Kubernetes の Ingress** で AAP を動かすこともできます。

https://docs.datadoghq.com/security/application_security/how-it-works/

# 始め方
すでに APM を使っている場合、**環境変数を 1 つ追加するだけ** で始められます。

```bash
DD_APPSEC_ENABLED=true
```

Remote Configuration が有効な Agent と対応バージョンの SDK を使っていれば、**Datadog の UI からワンクリックで有効化** することもできます。

言語やプロキシごとの手順は、こちらにまとまっています。

https://docs.datadoghq.com/security/application_security/setup/

## 動作確認
有効にしたら、テスト用の User-Agent `dd-test-scanner-log` を付けてリクエストを送ってみます。
既存のルートと存在しないルートの両方に送ると、スキャナー検知のルールが反応します。

```bash
for ((i=1;i<=250;i++)); do
  # 既存のルート
  curl https://your-application-url/existing-route -A dd-test-scanner-log
  # 存在しないルート
  curl https://your-application-url/non-existing-route -A dd-test-scanner-log
done
```

少し待ってから Security Signals Explorer を開くと、Signal が作られているはずです。

<!-- TODO: テスト実行後の Signal のスクリーンショット -->

# ユースケース
AAP は、たとえば次のような場面で役に立ちます。

- **本番 API で扱う顧客データを守りたい**
  - 認証のない API や機密データを返す API を見つけ、優先度を付けて対応する
- **クレデンシャルスタッフィングやアカウント乗っ取りを防ぎたい**
  - ログインの成功・失敗をユーザー単位で追い、怪しい IP やユーザーをブロックする
- **チームや環境をまたいで API のセキュリティを揃えたい**
  - ポスチャ評価で、チームごとのばらつきをなくす
- **インシデントを素早く調査したい**
  - 攻撃・トレース・ログを紐づけて、影響範囲をすぐに特定する

# おわりに
Datadog App and API Protection を紹介しました。

APM を使っていれば、環境変数を 1 つ追加するだけで、
- 公開している API の棚卸し
- 攻撃のリアルタイム検知
- アプリケーションの中での防御

までまとめて始められます。オブザーバビリティとセキュリティを同じ画面で扱えるのが、Datadog ならではの強みです。

APM を使っている方は、ぜひ一度試してみてください！

明日は 逆井さん([@k6s4i53rx](https://x.com/k6s4i53rx))です！

## 参考
- [App and API Protection | Datadog Docs](https://docs.datadoghq.com/security/application_security/)
- [How App and API Protection Works](https://docs.datadoghq.com/security/application_security/how-it-works/)
- [Getting Started with App and API Protection](https://docs.datadoghq.com/getting_started/security/application_security/)
- [From discovery to defense: Securing APIs with Datadog App and API Protection](https://www.datadoghq.com/blog/secure-api-with-datadog)
- [Mitigate account takeovers with Datadog App and API Protection](https://www.datadoghq.com/blog/mitigate-account-takeovers/)
