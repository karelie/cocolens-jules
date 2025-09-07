# 写真リレーアプリ 仕様書 (最終版 v4.0)

> **主テーマ：感動の共有と共感** — 世界中のユーザーが、撮った“いまこの瞬間”の一枚をリレー方式で交換し、その出会いをFeedとして記録し、つながりを可視化する。

-----

## 0\. 要約 (Executive Summary)

  * **体験**: ユーザーがカメラで撮影→すぐに他人の一枚を受け取る→受け取った写真はFeedとして閲覧できる。
  * **マッチング**: 世界中のユーザーとランダムにマッチング。デフォルトでは自国以外のユーザーと繋がる設定。
  * **セーフティ**: AIで不適切画像を検知し、PIIはGemini APIで自然に除去。
  * **プライバシー**: GPS位置情報に最小10km〜最大20kmのランダムな揺らぎを加えたデータを基に、プライバシーを厳格に保護する。
  * **実装基盤**: フロントエンドはFlutter。バックエンドは\*\*Supabase（データベース, 認証, ストレージ, Edge Functions）\*\*で完全に統合する。
  * **収益**: 広告を基本とし、有料の広告非表示オプションを提供する。

-----

## 1\. 目的と価値 (Purpose & Value)

  * **偶発的な驚きと共感**: 世界中の誰かと写真を交換する一期一会の体験を提供し、その出会いを記録する。
  * **つながりの可視化**: 自分の写真がどこに届き、どこから写真が来たのかを地図上で見ることで、世界とのつながりをより深く実感する。
  * **共有の喜び**: お気に入りの出会いを外部SNSでシェアし、感動を広げる機会を提供する。
  * **安全性とプライバシー**: PIIのAIによる自動除去や、GPS位置情報の厳格な秘匿化により、ユーザーが安心して利用できる環境を構築する。

-----

## 2\. スコープ (Scope)

### 2.1 In-Scope (機能範囲)

  * **撮影機能**: カメラ撮影のみ
  * **リレー体験**:
      * 写真の送受信とリレー完了通知
      * ランダムマッチング
      * 自国ユーザーを除外する設定機能
      * テーマタグによるマッチング（機能実装のみで運用は将来）
  * **記録と閲覧**:
      * 受信した写真のFeed形式での閲覧機能
      * 写真へのお気に入り登録機能
  * **共有と可視化**:
      * 受信した写真の外部SNSシェア機能（ウォーターマーク付与）
      * 送受信履歴の地図マッピング機能
  * **収益化**:
      * アプリ内広告の表示
      * 有料の広告非表示オプション
  * **安全性**:
      * NSFW/PIIの自動フィルタリング、通報・ブロック機能、アカウント削除

### 2.2 Out-of-Scope (対象外)

  * ダイレクトメッセージ（DM）や自由テキストコメント機能
  * 複数枚の同時投稿
  * 正確な位置情報の共有
  * 写真のエフェクト・編集機能

-----

## 3\. 非機能要件 (Non-Functional Requirements)

  * **対応OS**: iOS 15+ / Android 8+
  * **パフォーマンス**: 撮影確定 → 他人の写真表示: p95 \< 1.0秒
  * **可用性**: 月間SLO 99.9%
  * **プライバシー**:
      * EXIF情報を完全に削除。
      * **元のGPS座標はサーバに送信・保存せず**、クライアント側で**最小10km〜最大20kmのランダムな揺らぎ**を加えた座標のみを扱う。
      * 地図マッピング機能では、この揺らぎが加えられた後の座標のみを使用する。
      * SNSシェア機能で共有される画像には、ユーザーを特定する個人情報は一切含まない。

-----

## 4\. アーキテクチャ (Architecture)

### 4.1 概要

本アプリケーションは、Backend as a Service (BaaS) である**Supabase**をバックエンド基盤として全面的に採用し、開発の迅速化とアーキテクチャのシンプルさを実現する。

  * **クライアントフレームワーク**: **Flutter**
  * **バックエンド基盤**: **Supabase**
      * **データベース (Postgres)**: 全ての永続的データを格納する。
      * **認証 (Auth)**: ユーザーのサインアップ、ログイン、セッション管理を担う。
      * **ストレージ (Storage)**: ユーザーが撮影した写真ファイルを保存する。
      * **Edge Functions**: **すべてのサーバーサイドロジック**（マッチング処理、PII除去パイプラインの実行、通知の送信など）を担う。

### 4.2 処理フロー

  * **単純な処理 (クライアント ↔ Supabase Auto-generated API)**: ユーザー登録、ログイン、フィードの読み込みなど、基本的なCRUD操作はFlutterクライアントがSupabaseのクライアントライブラリを通じてAPIを直接呼び出す。
  * **複雑な処理 (クライアント ↔ Supabase Edge Function)**: 写真のアップロードとそれに伴うマッチング処理などは、クライアントがSupabase Edge Functionを呼び出し、バックエンドで一連の処理を実行する。

-----

## 5\. データモデル (Data Model)

### 5.1 DDL (Supabase / PostgreSQL)

データベースをPostgreSQLに変更し、**外部キー制約を活用**してデータの整合性を担保する。

```sql
-- 認証ユーザーはSupabaseの 'auth.users' テーブルを参照

-- Users (公開プロフィール情報)
CREATE TABLE users (
  id UUID PRIMARY KEY REFERENCES auth.users(id), -- auth.usersテーブルと連携
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  is_premium BOOLEAN NOT NULL DEFAULT FALSE,
  premium_expires_at TIMESTAMPTZ,
  country_code TEXT,
  exclude_own_country BOOLEAN NOT NULL DEFAULT TRUE
);

-- Photos
CREATE TABLE photos (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id UUID NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  storage_path TEXT NOT NULL,
  status TEXT NOT NULL, -- 'approved', 'rejected', 'redacted'
  geo_lat DOUBLE PRECISION,
  geo_lon DOUBLE PRECISION,
  geo_country_code TEXT
);

-- FeedItems
CREATE TABLE feed_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id UUID NOT NULL REFERENCES users(id),
  photo_id UUID NOT NULL REFERENCES photos(id),
  source_owner_id UUID NOT NULL REFERENCES users(id),
  received_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  is_favorited BOOLEAN NOT NULL DEFAULT FALSE
);
```

-----

## 6\. クライアント仕様 (Client - Flutter)

### 6.1 画面構成

1.  **スプラッシュ / ログイン**
2.  **カメラ画面**
3.  **写真受信画面**:
      * 受信した写真の全画面表示
      * お気に入りボタン、SNSシェアボタン、絵文字リアクション
4.  **フィード画面**:
      * 受け取った写真を時系列で表示する無限スクロール形式のFeed。
      * 各写真にはお気に入りボタンとSNSシェアボタンを配置。
5.  **つながりマップ画面**
6.  **プロフィール / 設定画面**:
      * 「自国のユーザーをマッチング対象から除外する」トグルスイッチ。
      * 広告非表示オプションの購入ページへの導線を含む。

-----

## 7\. 収益設計 (Monetization)

### 基本モデル：広告

アプリの基本機能はすべて無料で無制限に利用可能とする。その対価として、写真の受信後や画面遷移時など、ユーザー体験を著しく損なわないタイミングで広告（インタースティシャル、バナー等）を表示する。

### 有料オプション：広告非表示

ユーザーは、月額または年額の少額の料金を支払うことで、アプリ内のすべての広告を非表示にできる。購入はApp Store/Google Playのアプリ内課金を通じて行う。

-----

## 8\. モデレーションと安全性 (Moderation & Safety)

1.  **端末判定**: 撮影時に画像内に文字が存在するかどうかを軽量に判定。
2.  **サーバ判定**:
      * **NSFW検知**: すべてのアップロード画像を対象に、不適切コンテンツでないか判定。不適切な場合は即時**拒否**。
      * **PII検知・除去**: 文字ありと判定された画像に対しOCRを実行。PIIが検出された場合、**Gemini APIを呼び出し、該当箇所の文字を背景に馴染むように自然に除去**する。
3.  **ユーザー報告**: 通報・ブロック機能を提供し、コミュニティの安全性を維持する。

-----

## 9\. 開発環境 (Development Environment)

開発フローをSupabaseのエコシステムに完全に統合する。

### 9.1 プロジェクト構成: モノレポ

フロントエンドとバックエンド（Supabase設定）のコードは、単一のGitリポジトリ（モノレポ）で管理する。

```plaintext
/photo-relay-app
├── supabase/
│   ├── migrations/      # データベーススキーマ
│   ├── functions/       # Edge Functions (TypeScript)
│   └── config.toml      # Supabaseプロジェクト設定
├── frontend/
│   ├── pubspec.yaml       # Flutter/Dart設定
│   ├── lib/               # Dartソースコード
│   └── ...
├── .gitignore
└── README.md
```

### 9.2 開発フロー

ローカルでの開発と本番環境へのデプロイは、**Supabase CLI**に一本化する。

1.  **ローカル環境のセットアップ**: `supabase init`でプロジェクトを初期化し、`supabase start`でDockerコンテナ上に完全なSupabase環境をローカルで起動する。
2.  **スキーマ変更（マイグレーション）**: `supabase/migrations`ディレクトリにSQLファイルとしてスキーマ変更を記述し、`supabase db push`等でローカルDBに適用する。
3.  **Edge Functionsの開発**: `supabase/functions`ディレクトリ内にTypeScriptで関数を記述し、`supabase functions serve`でローカルでテストする。
4.  **デプロイ**: `supabase deploy`コマンド、またはSupabaseのGitHub連携機能を用いて、マイグレーションとEdge Functionsを本番環境に安全にデプロイする。

### 9.3 AIコーディングエージェントへの指示 (Prompt Guideline)

  * **データベース関連**:
      * 「PostgreSQL互換のDDLを生成してください。`FOREIGN KEY`制約を積極的に利用してデータの整合性を担保してください。」
  * **ライブラリ**:
      * 「フロントエンドでは`supabase-flutter`を、Edge Functions内ではSupabaseのDenoクライアントライブラリを使用してSupabaseサービスと連携するコードを生成してください。」
  * **認証**:
      * 「Supabase Edge Functionでは、リクエストヘッダーの認証情報から自動的にユーザーセッションが解決されます。その認証済みユーザーとしてデータベース操作を行ってください。」

-----

## 10\. マッチングロジック (Matching Logic)

1.  **候補の取得**: システム内の待機中写真プールから候補を取得する。
2.  **除外フィルタの適用**:
      * 自分自身の写真、ブロック関係にあるユーザーの写真を除外する。
      * ユーザー設定に基づき、自国のユーザーの写真を除外する。
3.  **テーマによるスコアリング**: (機能は実装するが、ローンチ時点では重みを`0`に設定し、実質無効化する)。
4.  **最終選定**: フィルタを通過した候補の中から**完全にランダムで1枚**を選定する。

-----

## 11\. ロードマップ (Roadmap)

  * **M0 (1週)**: **開発環境の構築** (モノレポ設定, CI/CD, **Supabaseプロジェクト設定**)
  * **M1 (3週)**: 基本機能（撮影、リレー、Feed、お気に入り）、GPS+揺らぎ実装
  * **M2 (2週)**: モデレーション（NSFW, PII除去）、通知機能
  * **M3 (2週)**: 広告モデルと広告非表示オプションの実装
  * **M4 (2週)**: SNSシェア機能と地図マッピング機能の実装
  * **M5 (1週)**: 最適化、ベータテスト、審査申請
  * **v2以降**: SNS機能（プロフィール拡充、コメント、フォロー等）の検討