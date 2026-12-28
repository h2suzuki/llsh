# Sources of the requirements

The words of the maintainer from which each [requirement](../requirements.md) was taken, in the original Japanese, from December 2026. If the two differ, the requirement holds.

## Requirements

| No. | Words of the maintainer |
|---|---|
| 1 | 「sandbox 関連の操作で繰り返し失敗し、無駄なトークンを使い込む」 |
| | 「問題行動そのものが消滅して、スムーズな開発になる」 |
| 2 | 「ホスト環境から切り離されて、ホストの調査・変更ができなくなる」 |
| | 「sudo を使えなくてもホストの調査や変更はできる」 |
| 3 | 「ホストも操作でき、かつ、Claude Code のミスを誘発する状況を消し去る方法を追求する」 |
| | 「手探りでどちらのモードか毎回調査するといったことを撲滅します」 |
| 4 | 「cage から消せないファイルになったりしませんか」 |
| 5 | 「独自の shell なのでエラーメッセージも親切であり」 |
| 6 | 「独自の sandbox excluded command のメカニズムを確立し、安全なコマンドだけをホストで実行できるようにします」 |
| 7 | 「exec() 直前に実行する内容のパターンを抽出し、安全判定することで AST レベルでチェックする」 |
| | 「文字列マッチではなく、argv や regex を使ったある程度の精度と汎用性が求められる」 |
| 8 | 「サービス経由の抜け道は、cage外に出すことを明記する仕組みになっていれば、その範囲で受け入れるのが妥当」 |
| | 「制限されたユーザーからのアクセス」 |
| 9 | 「gh は cage 外コマンドにすべきだろ」 |
| 10 | 「sudo は Claude Code から許したらダメだろ」 |
| | 「sudo が必要なところは、いまのsandboxだって私に依頼している」 |
| 11 | 「Claude Code 本体はホストで実行します」 |
| | 「Claude Code からの credential 読み取りは、settings.json で拒否できるようになっているはず。この部分は無効にはしない」 |
| 12 | 「標準の sandbox の仕組みを OFF にし、自分で sandbox の仕組みを組み込み」 |
| 13 | 「sandbox shell 機能を持つどのエージェントからも利用可能であるべき」 |
| 14 | 「llsh を使うのに MCP が必須というのは許可していない」「新たな attack surface を生み出したように見える」 |
| 15 | 「docker や VM といった仮想環境を使うことは解になりえません」 |
| 16 | 「Ubuntu 24.04 と 26.04 が最初のターゲットとする」 |
| | 「llsh が完成したら、WSL2 でトークン数を比べるのは良い案ですね」 |
| 17 | 「新しいレポジトリで汎用コマンドとして考えてほしい。terminal configs に逆依存させない」 |
| 18 | 「もっとシンプルに同じ要件を満たせないか」「変に複雑にしたくない」 |
| 19 | 「設定項目が多すぎる」「git の仕様が少し変わったら、設定項目を追加するようでは保守性の悪さが懸念される。ssh も同様」 |
| 20 | 「実行時の高速性と小ささを考える」 |
| 21 | 「検証で見つかった欠陥は、重さに関係なく、直すことを考えること」「深刻なものが1件でもあれば、新設計は破綻している」 |
| 22 | 「原理的に発生し得ない設計にしないと、パッチを当て続けてソフトウェアが複雑化し、さらに壊れやすくなる」 |
| 23 | 「フルスクラッチで開発する必要がある。README.md やデザイン、仕様、解決する課題など、必要なドキュメントの検討と整備も必要です」「基本は英語で行ってください」 |
| 24 | 「ファーストリリースが完成リリース」 |
| 25 | 「価値のない歴史情報は全てバグだ」「あなたの判断は単なる判断であり、accept でも reject でもない」 |

## Not the task of llsh

| Point | Words of the maintainer |
|---|---|
| services that let anybody in | 「それらのサービスは、適切に入口に制限をかけているものとします」 |
| two agents in one working tree | 「llsh とは無関係なので、terminal-configs の agent-coord に作り込みが必要」 |

## Allowed

| Point | Words of the maintainer |
|---|---|
| root rights for the installation | 「インストール時には、root 権限が必要でよい」 |
| namespaces, bubblewrap, socat | 「活用できる部分があるなら、landlock と組み合わせて活用して良い」 |
| rootless Docker only | 「docker は、rootless で使えればよい。rootful docker は閉じてよい。privileged も閉じてよい」 |
| programs with a sandbox of their own | 「docker / codex / agy は、それぞれで独自の制限をかけ、二重で書けなくても良い」 |
| environment variables | 「cage 外から cage 内には環境変数を持ち込んでもよいが、cage 内から cage 外へは持ち出すときに税関がいる」 |
| a broker beside bash | 「broker は sidecar 的なプロセスで cage 外で動く」 |
| an open network | 「第一段階では受け入れても良い」 |
