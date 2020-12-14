### TODO
- Submit
- Load raw & save processed data
- nyaggleを使ってみる
- EDA
- NN系のモデルを使う[Jane Street: Neural Network Starter](https://www.kaggle.com/gogo827jz/jane-street-neural-network-starter) LB6876

### 20201214
Done
- Notebookをざっと確認
- [EDA of day 0](https://www.kaggle.com/carlmcbrideellis/jane-street-eda-of-day-0-and-feature-importance) 超大作のEDA
- Baseline構築開始
  [Market Prediction: XGBoost with GPU (Fit in 1min)](https://www.kaggle.com/hamditarek/market-prediction-xgboost-with-gpu-fit-in-1min?scriptVersionId=48127254)のVer25を使う. LB6005
- MacにPython3.7 & linterを入れる
  [参考記事](https://www.python.jp/install/macos/install_python.html)
- localからの実行方法[How to install 'janestreet' module locally?](https://www.kaggle.com/c/jane-street-market-prediction/discussion/199214)

Problem
- Code Competitionだったことが判明

### 20201213
Done
- GitHub ActionsでCI構築
- GitLabCIのバッジ表示

News
- CIの入れ方
- バッジの表示方法
- setup.cfgとtox.iniは同じ役割. どっちを使ってもいい. 
  lintについてはcookiecutterのテンプレートに従いtox.iniに記載した. 

### 20201212
Done
- #1にてリポジトリ構築
- dockerで計算環境構築
- gceのstartupスクリプトをリファクタリング
  ssh可能になるまで待ってから接続する仕組みを入れた
  引数にインスタンス名をとるようにして, インスタンスごとにスクリプトを作らなくていいようにした
- dockerを一般ユーザで動かせるようにした
- dataをgcsに置けるようにした
- pytestの1つ目を作った

News
- setup.pyの動作
- pythonパッケージの作り方(大体)
- PyPIというものがある
- pytestの作成方法
- dockerを一般ユーザで実行する方法
- dockerコンテナとホストのユーザ名, グループ名の不一致を解消する方法
- 一度やったことがあるので迷わず進められた
- 一般ユーザ使っているとpip uninstallできないことがあるのでrootでattachしてuninstallする必要がある
  docker exec -it --user root {コンテナ名} /bin/bash
- gsutilでgcsにrsyncする方法と権限設定
  gcs側にgceのサービスアカウントでオブジェクト管理者ロール, gce側にgcsのフルアクセス(読み書きのみではエラーとなる)を付与
- 今まで使いにくいと思っていたものが, ちょっと調べただけで解決した. ちゃんと調べることの大事さを痛感.
