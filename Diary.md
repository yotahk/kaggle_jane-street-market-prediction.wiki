### TODO
- EDA

### 20201212
Done
- #1にてリポジトリ構築
- dockerで計算環境構築

Know
- setup.pyの動作
- パッケージの大体の作り方
- pytestの作成
- dockerを一般ユーザで実行する方法
- dockerコンテナとホストのユーザ名, グループ名の不一致を解消する方法
- 一度やったことがあるので迷わず進められた
- 一般ユーザ使っているとpip uninstallできないことがあるのでrootでattachしてuninstallする必要がある
  docker exec -it --user root {コンテナ名} /bin/bash
- gsutilでgcsにアップロードするときの権限設定
  gcs側にgceのサービスアカウントでオブジェクト管理者ロール, gce側にgcsのフルアクセス(読み書きのみではエラーとなる)を付与

Next
- Baseline構築
- Submit
- nyaggleを使ってみる
