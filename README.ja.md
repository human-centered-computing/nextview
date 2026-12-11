[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextView

> この非公開リポジトリは Framework 仕様を基に作成されています。実装、リリース、運用準備は個別に審査が必要です。Framework の元資料と履歴は保持されています。
>
> [原仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextView/README.md) · [計画と分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextView)

> **ローカライズ標準:** 英語が正本・既定・フォールバックです。言語選択から 8 種類の文書を開けます。 [HCC ポリシー](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## リポジトリとモジュールの依存関係

- **独立した製品リポジトリ:** [NextView](https://github.com/human-centered-computing/nextview)
- [Framework リポジトリ一覧](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**関連するモジュールとリポジトリ（設計上の参照で、実行時の統合を示すものではありません）：**

- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)
- [NextData](https://github.com/human-centered-computing/nextdata) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.md)
- [NextReport](https://github.com/human-centered-computing/nextreport) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextReport/README.md)
- [NextResult](https://github.com/human-centered-computing/nextresult) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextResult/README.md)

## 目的

再利用可能な UI ビュー、ダッシュボード、情報表示のための NextLife のアプリ作業領域です。

## 設計と受け入れ基準（案）

アクセシブルでレスポンシブなローカライズ済みコンポーネント、キーボード操作、権限を反映した描画を定めます。UI の表示可否でサーバー側の認可を代替しません。

## アーキテクチャ

アプリケーション固有の設定、インターフェース、連携はここで管理します。共有のオープンソース Core コンポーネントは独立してバージョン管理し、このモジュールに複製せず [中央 Core カタログ](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md)から参照します。

## 既存の作業

個人の NextLife リポジトリには [既存のアプリ作業領域 NextView](https://github.com/muratdelen/NextLife/tree/main/apps/NextView)があります。将来の評価と移行の参考資料であり、**ソースコードや構成はここにコピーされていません**。移行前に依存関係、ライセンス、プライバシー、秘密情報を確認してください。

**状態:** ドキュメントの土台のみです。移行されたアプリケーションの実装はこのリポジトリにはまだありません。
