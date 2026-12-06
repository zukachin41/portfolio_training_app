# portfolio_training_app
陸上競技者向けトレーニング記録アプリ

## アプリ概要
Next.jsとSupabaseを用いた、選手と指導者が練習・体調・食事写真を共有できる記録アプリです。

## サイトイメージ
選手ログイン後の画面です。
![アプリ画面](https://github.com/zukachin41/portfolio_training_app/blob/d86d7767dc7c2d45cdd841124707a5f77ede118f/docs/trainingapp_calendar.png?raw=true)

## サイトURL
https://training-app-delta-wine.vercel.app/login

## 設計ドキュメント
[要件定義・基本設計・詳細設計の一覧_Googleスプレッドシート](https://docs.google.com/spreadsheets/d/1KxtfCEfAfx7U3z1XSebaiFD6EfPbKNDJLRLvw0jmpE0/edit?usp=sharing)

詳細設計時のワイヤーフレーム、ER図、ワークフロー図の画像はdocsディレクトリに格納しています。（[こちらからアクセス](./docs)）

## 機能一覧
  - ユーザー登録・ログイン（選手・指導者のロール管理）
  - 練習・体調記録の登録、編集、削除（走行距離、練習内容、睡眠時間、疲労度、体調、感想）
  - 食事写真のアップロード・表示
  - カレンダーでの記録・走行距離の確認
  - 週間・月間の走行距離の集計
  - 記録詳細画面での閲覧、および指導者との情報共有（担当選手の切り替え・閲覧）
