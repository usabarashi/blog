---
title: "Pi Roam で作る Remote Agent 環境"
date: "2026-12-31"
tags:
  - Pi Roam
  - NixOS
  - Agent
  - MCP
  - Homelab
---

個人で運用しているプライベート LAN の NixOS ホストで, Pi Roam を使った **Remote Agent** 環境を動かしています.
Pi Roam はブラウザからエージェントにタスクを渡せるエージェントサーバで, 現在は public alpha です.
この環境では, リモートからの入口とセッションごとの実行環境の分離を, 自作のプラグインとホスト側の基盤で補い, LAN や tailnet のブラウザに加えて LAN の外の MCP クライアントからもタスクを渡してホスト上のコンテナで実行できるようにしています.

この環境を組んだ動機は 2 つあります.
1 つは, プライベート端末でエージェントを動かすリスクを抑えることです.
プライベート端末には個人用のアプリ, 認証情報, ファイルがあり, 同じ LAN には他の機器もつながっています.
仕事で使うシステムのように決められた権限管理や監査の手続きがあるわけではなく, 構築も運用も 1 人で担っています.
常時の監視や専任の事故対応担当もいないため, エージェントの誤った判断, プロンプトインジェクション, 実装のバグが起きても影響範囲が広がらないよう, 事前に被害を小さく抑える構成をとっています.

もう 1 つは, 複数のエージェントに分業させて開発を進める **Software Factory** の構成を, コストを抑えながら検証することです.
ホスト上のローカル LLM やコストを抑えられる外部モデルを組み合わせつつ, 複数エージェントの分業を自分の環境で試せるようにしています.

境界を置いたのは, 入口, 実行環境と資格情報, 複数エージェントの統制の 3 か所です.
さらに, 複数エージェントの統制とコンテナ管理の状態遷移は形式モデルとテストで確かめています.
以下, 全体像, 入口の分離, 実行環境の分離, 資格情報ゲートウェイ, 複数エージェントの統制, 形式モデルによる検証の順に書きます.

[![Pi Roam の公式サイト](https://pi.dev/social.png)](https://pi.dev/roam)

## 2 つの入口と 2 つの実行場所

Remote Agent 環境は, タスクを渡す入口と, エージェントを実行する場所に分けて組み立てています.
構成は NixOS のモジュールと Terraform で宣言的に管理しています.

入口は, LAN と tailnet から使うブラウザと, LAN の外から使う MCP の 2 本です.
実行場所も, This device のセッションが動く Pi Roam コンテナと, ホスト側のサービス **AgentRuntime** がセッションごとに作る NixOS コンテナ (スロットコンテナ) の 2 つに分けています.
LAN の外から MCP で受け取ったタスクは後者のコンテナで実行します.

![ブラウザと MCP の 2 つの入口と, NixOS ホスト内の構成](/images/2026-12-31-pi-roam-remote-agent-paths.svg)

| コンポーネント | 役割 |
| --- | --- |
| Pi Roam コンテナ | 画面, セッション管理, プラグインを動かす systemd-nspawn コンテナ |
| AgentRuntime | セッションごとの NixOS コンテナを割り当て, 実行と破棄を管理する |
| スロットコンテナ | エージェントの実行環境. セッション専用の `/workspace` を持つ |
| `credential-gateway` | ツール用の実資格情報を保持し, 許可した経路だけを中継する |

## ブラウザと MCP で入口を分ける

ブラウザの操作面と MCP のタスク投入は, 到達範囲と認証の仕組みを分けています.
ブラウザ経路は LAN と tailnet の内側に閉じて HTTPS で受け, インターネットからの接続は受け付けません.
ネットワークの内側にいるだけでは通さず, Zero Trust の考え方に沿って `oauth2-proxy` で利用者を認証したうえで, Pi Roam 自身のサインインも通す構成です.

一方, LAN の外の MCP クライアントからの要求は, Okta で認証する Cloudflare Zero Trust の MCP ポータルと Cloudflare Tunnel を経由して, ホスト上の Pi Roam に届きます.
Pi Roam は標準では MCP に対応していないため, 自作の MCP プラグインで入口を追加しています.

[![Cloudflare One (Zero Trust) のドキュメント](https://developers.cloudflare.com/cloudflare-one/og.png?v=f7b33ed7a4a33247)](https://developers.cloudflare.com/cloudflare-one/)

[![Cloudflare One: MCP server portals のドキュメント](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/og.png?v=0b257854e7de7b3f)](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/)

MCP 経由では, エージェントへのタスク投入と, 実行状態や回答の取得ができます.
タスク完了時は, 指定した URL への Webhook か, Muse の SDK を使った通知用のリレーで結果を受け取れます.

[![meta/muse-gadget-sdk のリポジトリカード](https://opengraph.githubassets.com/009dca0c44a22dece1979e6b210f264ff3e1a517df45b683831d3db279334b33/meta/muse-gadget-sdk)](https://github.com/meta/muse-gadget-sdk)

## Pi Roam 本体とセッションの実行場所を分ける

入口を所有者に限っても, 受け取ったタスクを実行する場所の権限が広ければ, プロンプトインジェクションや誤操作の影響を抑えられません.
そのため Pi Roam サーバ本体をコンテナに収めたうえで, 分離が必要なセッションは AgentRuntime が管理する別のコンテナで実行します.

Pi Roam のサーバは systemd-nspawn の NixOS コンテナで動かしています.
コンテナのルートファイルシステムは一時的で, 会話や設定だけをホストからバインドマウントして残します.
ネットワーク名前空間, systemd のサービス制限, ホストのファイアウォールと合わせて分離を作ります.
Pi Roam はコンテナ内の loopback で待ち受けます. コンテナ内の socat が, LAN や tailnet から見えないホスト専用の veth で受けた接続を Pi Roam の loopback へ転送します.
Pi Roam コンテナからの外向き通信はホストのファイアウォールで制限します.
公開 DNS と公開先への HTTPS に加え, ホスト上の資格情報ゲートウェイ, 通知用のリレー, AgentRuntime, ローカル LLM への通信を許可します.
それ以外の通信は拒否します.

ただし, Pi Roam コンテナはホストのカーネルを共有しており, ユーザ名前空間も分けていません.
コンテナ内でそのまま動かす This device のセッションにはセッション間の分離がないため, 所有者が画面から直接試す作業として扱います.
MCP から受け取ったタスクの実行には必ず AgentRuntime のマシンを使い, This device にはフォールバックしません.

| 項目 | Pi Roam コンテナ内 (This device) | AgentRuntime のスロット |
| --- | --- | --- |
| 実行ユーザ | `pi-roam` | コンテナ内の非特権ユーザ `agent` |
| セッション間の分離 | ない | ユーザ名前空間とネットワーク名前空間を分ける |
| 外向き通信 | 公開 DNS と公開先への HTTPS, ホスト上の許可したサービス | 資格情報ゲートウェイとホスト上のローカル LLM だけ |
| 後始末 | セッションごとのコンテナとワークスペースはない | サスペンドでコンテナだけ破棄し, 削除でワークスペースも破棄する |

AgentRuntime は Rust で書いたホスト側のサービスです.
セッションごとに 1 つのマシンを割り当て, 実行中のマシンごとに 1 つの `nixos-container` を起動して, マシンをセッションのワークスペースに結び付けます.
別のセッションが同じマシンを使おうとした場合は拒否します.
各セッションには呼び出し元ごとに決めた CIDR の `/30` ブロックと UID/GID の範囲を動的に確保し, ユーザ名前空間とネットワーク名前空間を分離します.
microVM ではなく `nixos-container` を採用しているのは, 仮想マシンごとのオーバーヘッドを抑えて複数のスロットを動かすためです.

ワークスペースはセッションごとのプロジェクト quota でブロック数と inode 数を制限します.
quota の設定に失敗した場合や, ホストの空き容量が基準を下回るあいだは, 新しい割り当てを止めます.
アイドル状態のセッションは一定時間でサスペンドし, コンテナを破棄してスロットを返します.
ワークスペースは残すので同じセッションを開けば続きから作業でき, マシンを削除したときにコンテナ, ワークスペース, リースをまとめて破棄します.

別コンテナ上のファイル操作やコマンド実行を代行する Pi Roam のリモート実行デーモン `pi-env` は, AgentRuntime の framed interactive stream の上で動かします.
標準出力は `pi-env` のプロトコルによる通信に, 標準エラーは診断情報の出力に使います.
標準エラーに出力する診断情報ではトークンをマスクします.
接続が切れて張り直したときは, 同じワークスペースで `pi-env` のプロセスを新しく起動します.

## ツール用の実資格情報をゲートウェイに集める

ファイルシステムとネットワークを閉じても, 外部サービスを操作する実資格情報をコンテナ内に渡せば, 漏えいや意図しない書き込みは防げません.
そこで, ツール用の実資格情報はすべてホストの `credential-gateway` に置きます. コンテナにはダミー値とゲートウェイの URL に加え, ゲートウェイを呼び出すためのトークンを渡します. 上流サービスの実資格情報は渡しません.
ワークロードに実資格情報を持たせず, 仲介プロキシ側で認証を代理付与する Secretless (Credential Injection Proxy) の考え方です.

[![cyberark/secretless-broker のリポジトリカード](https://repository-images.githubusercontent.com/107414536/b0c6a980-7e4a-11e9-8ba5-5cd51a04212c)](https://github.com/cyberark/secretless-broker)

ゲートウェイは, 起動ごとに作る呼び出し元トークンでプロファイルを判定し, プロファイルと経路の許可リストにない要求は中継しません.
クライアントが付けた認証ヘッダは消し, 実資格情報を代理で付けて上流へ送ります. 上流の応答ヘッダは Content-Type だけを返します.
スロットはゲートウェイとホスト上のローカル LLM 以外への外向き通信を許さないため, スロットから公開 Web を読むときもゲートウェイの `/fetch` を通します.

| 対象 | 許可する操作と制約 |
| --- | --- |
| Terraform Cloud | GET のみ許可. `include` パラメータを拒否し, 応答からダウンロード用 URL を落とす |
| Slack | 読み取りと `chat.postMessage` のみ許可 |
| GitHub | 読み取り, 非既定ブランチへの push, pull request の作成を許可. マージは拒否 |
| 公開 Web (`/fetch`) | 公開 HTTPS の URL のみ取得. プライベートなアドレスとリダイレクトを拒否 |

ゲートウェイで制限できるのは操作の種類と対象です. 許可した操作の範囲内では, 意図しない書き込みが起こる可能性は残ります.

LLM へのアクセスは, ローカルと外部プロバイダで扱い方が異なります.
ホスト上のローカル LLM は OpenAI 互換の API を提供するプロバイダとして登録し, コンテナにはホスト専用のアドレスだけを渡します.
外部モデルには, Software Factory の検証費用を抑えるため, 利用単価の低いモデルを選んでいます.
外部プロバイダの API キーは Nix ストアに書きません. Nix が管理するシンボリックリンク `models.json` の参照先に, 実行時にバインドマウントしたファイルから API キーを読み取るコマンドを設定します.
ただしツール用の実資格情報とは異なり, この API キーは `pi-roam` ユーザから読め, 同じユーザで動く This device のエージェントからも読めます.
そのためモデルの利用には, 利用上限を設けた専用のキーを充てています.

## Software Factory で複数エージェントを統制する

実行環境と資格情報を絞っても, 複数のエージェントを協調させるオーケストレーションの側に抜け道があれば前提が崩れます.
Worker が別の Worker を再帰的に起動する, 統括役や Worker が自分自身を閉じる, Worker が親を閉じる, 終了済みの Worker から遅れて届いた完了通知でセッションの状態が更新される, セッションに対応しないコンテナやワークスペースが残る, といった挙動を防ぐ必要があります.

現在の Software Factory では, 統括役の **Chief of Staff** が複数の **Worker** に作業を分けて進める形をとっています.

[![StrongDM Software Factory](https://factory.strongdm.ai/images/og-image.png)](https://factory.strongdm.ai/)

このオーケストレーションと入口の連携を担うため, Pi Roam に 3 つの自作プラグインを入れています.

| プラグイン | 役割 |
| --- | --- |
| AgentRuntime 連携プラグイン | セッション, マシン, コンテナの対応を管理する |
| Software Factory プラグイン | Chief of Staff の Worker 管理を担う |
| MCP プラグイン | MCP の入口を提供し, タスクを Chief of Staff に渡す |

セッション, マシン, コンテナの対応を決める場所は AgentRuntime 連携プラグインだけに絞っています.
AgentRuntime で実行するセッションの作成時は, マシンを作り, リースを確保し, ワークスペースを作って結び付けます.
途中で失敗した場合は, そこまで作ったものを戻します.
1 分ごとの reconciler も `pi-roam` のセッションだけを確認し, クラッシュや UI からのアーカイブで残ったコンテナとリースを片付けます.

Software Factory プラグインは, Chief of Staff 向けのツールとして `spawn`, `list`, `status`, `send`, `stop`, `close` を提供します.
Chief of Staff は Worker を非同期に起動し, 完了待ちのポーリングはしません.
完了は `[Worker completed]` の通知で受け取ります.
オーケストレータのツールは Chief of Staff のワークスペースにだけ置き, サーバ側の admission でも親セッションを持つ呼び出しや chief でない役割からの操作, 対象が呼び出し元自身や親セッションである操作を拒否します.
これにより, Worker が別の Worker を起動したり, 自分や親を閉じたりする経路や, 統括役が自分を閉じる経路を塞いでいます.

[![Anthropic Claude Cookbooks: The Chief of Staff Agent](https://opengraph.githubassets.com/c47710a1d381c1e5a10d6631d277f86895e38b03ccf197e5a6d6ab4affa4897a/anthropics/claude-cookbooks)](https://github.com/anthropics/claude-cookbooks/blob/main/claude_agent_sdk/01_The_chief_of_staff_agent.ipynb)

MCP プラグインは, 受け取ったタスクを単一のセッションへそのまま送らず, Software Factory の Chief of Staff に渡します.
MCP プラグインは AgentRuntime を直接呼びません. Worker の起動と終了は Software Factory プラグインが管理し, セッションに対応するマシンの確保と解放は AgentRuntime 連携プラグインが担当します.

## 状態遷移を形式モデルとテストで検証する

作成途中の失敗や, 閉じる操作と UI からの削除が同時に起きる競合は, 手動の動作確認だけでは追い切れません.
そこでプラグインと AgentRuntime の状態遷移を 3 つの層に分けて検証しています.

1 つ目は, プラグインのロジックを確かめる単体テストです.
Worker からの操作を admission が拒否すること, Worker の上限とスロットの残数を判定すること, 古い完了通知を捨てることをテストします.

2 つ目は, `tla-ts` を使い TypeScript で書いた TLA+ のモデルによるモデル検査です.
Chief of Staff と Worker の状態遷移, およびセッションとマシンの対応を小さな範囲に区切って記述し, CI でモデル検査を実行します.
あわせて実装の状態遷移を表す関数も単体テストで確かめています.

[![aidenybai/tla-ts のリポジトリカード](https://opengraph.githubassets.com/f67fd81367ee8eef9a3ee9165120f87858f5001dc39d997cd45d368d0b074e7f/aidenybai/tla-ts)](https://github.com/aidenybai/tla-ts)

| モデル | 確かめる性質 |
| --- | --- |
| Factory のオーケストレーション | Worker の再帰起動がない, 同時に動く Worker が上限以下, 閉じた Worker に通知が残らない |
| セッションとマシンの対応 | セッションとマシンの一意な対応, 実行中のマシンとコンテナの対応, 作成失敗時のロールバック, 閉じた状態でコンテナとリースが残らないこと, UI からの削除時の片付け |

Factory のモデルではエージェントの操作で問題が起きやすい境界を扱います. セッションとマシンのモデルでは, 閉じる操作と UI からの削除が競合する場合も扱い, 削除済みのセッションが実行中として残らないことを確かめます.

3 つ目は, AgentRuntime 本体の Quint モデルです.
セッションの割り当て, スロットの再利用, 隔離のためのファイアウォール, 実行が中断したときの扱いを 4 つのモデルに分けて記述しています.

[![quint-co/quint のリポジトリカード](https://opengraph.githubassets.com/d7c654732400bf08ab8d6398586f67463dd4aff0e9eedbfc384aec36f8a77148/quint-co/quint)](https://github.com/quint-co/quint)

| モデル | 対象 |
| --- | --- |
| セッションのライフサイクル | セッションの状態, スロットの一意性, 隔離, 孤児の片付け, 識別子を失ったときの不確実性 |
| ツール実行のライフサイクル | ツールの承認, 再試行の冪等性, 実行プロセス停止後の結果不明, セッションの世代, 後始末の失敗と回収 |
| 対話ストリーム | 接続が 1 本だけであること, 接続前のバッファ, 遅い接続, キャンセル, 切断時の片付け, フレームの配送数 |
| ファイアウォールのロック | AgentRuntime と Nix が共有するロック, ルールを入れ替えるあいだの一時的な破棄ルール |

CI では, 4 つのモデルの型検査とテスト, 不変条件を確かめるシミュレーションを実行します.
さらに, `quint-connect` を使い, モデルから生成したトレースを Rust の AgentRuntime と実際のスロットランナーに再生し, モデルの状態と実装の状態が一致するかを確かめるテストを置いています.
対話ストリームについても, スロットランナーと `pi-env` の代替を動かし, 接続, フレームの配送, 遅い接続, キャンセル, 二重接続の拒否を実際の Unix socket 越しに確認します.

[![quint-co/quint-connect のリポジトリカード](https://opengraph.githubassets.com/d9e4638cd3d9003ee0ba6a1ce4fc1880a7464e5ea12b8d095e3822972fec80e7/quint-co/quint-connect)](https://github.com/quint-co/quint-connect)

ただし, ここまでの検証は有界のモデルとテストによるものであり, すべての入力や実ホスト上のカーネルやファイアウォールの動作, ディスクの遅延まで含めて正しさを保証するものではありません.
実ホストでの隔離, quota, 起動時間, ディスク増加の測定は, モデル検査とは別に行う必要があります.

## おわりに

この構成にはいくつかの前提と限界が残ります.
仮想マシンごとのオーバーヘッドを抑えるため, microVM ではなく同一ホスト上の `nixos-container` でエージェントを動かしています.
そのためホストとカーネルを共有しており, カーネルの脆弱性まで含めた分離にはなりません.
ゆくゆくはエージェント専用のホストを別途立て, 物理ネットワークでも隔離したいと考えています.

ツール用資格情報の境界は `credential-gateway` のプロセスに集まります.
許可リストは侵害されたエージェントが使える操作を狭めますが, 許可した操作を通じた情報の持ち出しは防げません. ゲートウェイ自身が侵害された場合は防御の境界にならず, 影響はゲートウェイが持つ資格情報の権限で決まります.

外部の MCP 経路は Okta と Cloudflare に依存します. ブラウザ経路は Cloudflare Tunnel を経由しないため, MCP 用のトンネルが止まっているあいだも LAN と tailnet から開けます.
ただしブラウザ経路から開ける This device のセッションにはセッションごとの分離がないため, 分離が必要な作業は AgentRuntime のスロットで実行する前提です.
Pi Roam は現在 public alpha です. 今後の公式機能の追加に応じて, 自作プラグインやホスト側の構成を見直していきます.
