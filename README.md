# ragas-poc

Amazon Q Business で作った RAG の回答を、[Ragas](https://docs.ragas.io/) で評価する検証です。AWS のワークショップ AIM318 をもとにしています。

> 2025年3月の検証用コードで、今は更新していません。

## ファイル

| 場所 | 内容 |
| --- | --- |
| `ragas_lambda/` | 評価を行う Lambda 関数。回答の適切さ、根拠への忠実さ、検索結果の網羅性と精度を測る |
| `self-paced/` | 環境を作る CloudFormation のテンプレート |

テンプレートが参照する `app.zip`（Streamlit の画面）と `qbusiness-ug.pdf`（Amazon Q Business のユーザーガイド）は AWS の資料なので、このリポジトリには含めていません。
