# Gemini API設定手順書

## 📋 目次
1. [概要](#概要)
2. [Gemini APIキーの取得](#gemini-apiキーの取得)
3. [環境変数の設定](#環境変数の設定)
4. [動作確認](#動作確認)
5. [トラブルシューティング](#トラブルシューティング)

---

## 概要

この手順書では、Blog WriterアプリでAI自動生成機能を使用するために必要な**Google Gemini API**の設定方法を説明します。

### Gemini APIとは？

Google Gemini APIは、Googleが提供する最新の大規模言語モデル（LLM）APIです。このAPIを使用することで、ブログ記事の自動生成が可能になります。

### 機能

Gemini APIを設定することで、以下の機能が使用できます：

- ✅ **記事見出しの自動生成** - テーマに基づいて複数の見出し候補を生成
- ✅ **目次の自動生成** - 見出しから詳細な記事構成を生成
- ✅ **本文の自動生成** - 各セクションの詳細な本文コンテンツを生成

---

## Gemini APIキーの取得

### Step 1: Google AI Studioにアクセス

1. ブラウザで以下のURLにアクセス
   ```
   https://makersuite.google.com/app/apikey
   ```

2. Googleアカウントでログイン
   - まだGoogleアカウントを持っていない場合は、新規作成してください

### Step 2: APIキーの作成

1. **「Create API Key」**ボタンをクリック

2. プロジェクトの選択
   - 既存のGoogle Cloud Projectがある場合：そのプロジェクトを選択
   - ない場合：**「Create API key in new project」**を選択

3. APIキーが生成される
   - 表示されたAPIキーをコピー
   - ⚠️ **重要**: このAPIキーは一度しか表示されないので、必ず保存してください

### Step 3: APIキーの保存

生成されたAPIキーは以下のような形式です：
```
AIzaSyD-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

このキーを安全な場所にコピーして保存してください。

---

## 環境変数の設定

### Step 1: `.env.local`ファイルの作成

1. `blog-writer-app`フォルダを開く

2. `.env.local`という名前の新しいファイルを作成
   - Windowsエクスプローラーで新規テキストファイルを作成し、名前を`.env.local`に変更
   - またはVS Codeなどのエディタで直接作成

3. ファイルが見えない場合
   - Windowsエクスプローラーで「表示」→「隠しファイル」にチェック

### Step 2: 環境変数の設定

`.env.local`ファイルに以下の内容を記述：

```env
# Supabase設定
NEXT_PUBLIC_SUPABASE_URL=あなたのSupabaseプロジェクトURL
NEXT_PUBLIC_SUPABASE_ANON_KEY=あなたのSupabase匿名キー

# Google Gemini API設定
NEXT_PUBLIC_GEMINI_API_KEY=あなたのGemini APIキー
```

### Step 3: 実際の値を設定

先ほど取得したAPIキーを設定します：

**例：**
```env
# Supabase設定
NEXT_PUBLIC_SUPABASE_URL=https://abcdefghijk.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Google Gemini API設定
NEXT_PUBLIC_GEMINI_API_KEY=AIzaSyD-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Step 4: ファイルの保存

1. ファイルを保存
2. **必ず文字コードは「UTF-8」で保存**

---

## 動作確認

### Step 1: 開発サーバーの再起動

環境変数を変更したので、開発サーバーを再起動する必要があります。

1. ターミナルで`Ctrl+C`を押して現在のサーバーを停止

2. 再度サーバーを起動
   ```bash
   cd blog-writer-app
   npm run dev
   ```

### Step 2: アプリケーションの動作確認

1. ブラウザで`http://localhost:3000`にアクセス

2. **テーマ入力ページ**でテーマを入力
   - 例：「React.jsの基礎」

3. **見出し選択ページ**が表示される
   - ✅ AIが自動で複数の見出し候補を生成
   - ⏳ 生成に5-10秒かかる場合があります

4. **目次編集ページ**で目次を確認
   - ✅ AIが自動で詳細な目次を生成

5. **執筆ページ**で本文を確認
   - ✅ 各セクションの本文が自動生成される
   - ⏳ セクションごとに5-10秒かかる場合があります

### Step 3: コンソールの確認

ブラウザの開発者ツールで以下のログが表示されることを確認：

```
Generating section content with AI: {sectionTitle: "...", theme: "...", ...}
AI content generated successfully
```

---

## トラブルシューティング

### ❌ エラー: "API key not valid"

**原因**: APIキーが正しく設定されていない

**解決方法**:
1. `.env.local`ファイルのAPIキーを確認
2. APIキーに余計なスペースや改行がないか確認
3. Google AI Studioで新しいAPIキーを生成して設定

### ❌ エラー: "Quota exceeded"

**原因**: APIの無料枠を使い切った

**解決方法**:
1. Google Cloud Consoleで課金を有効化
2. または、翌日まで待つ（無料枠は1日ごとにリセット）

### ❌ AIコンテンツが生成されない

**原因1**: 環境変数が正しく読み込まれていない

**解決方法**:
1. 開発サーバーを再起動
2. `.env.local`ファイルが`blog-writer-app`フォルダに存在することを確認

**原因2**: APIキーの権限が不足

**解決方法**:
1. Google Cloud Consoleで「Generative Language API」が有効になっているか確認
2. APIキーに適切な権限が設定されているか確認

### ⚠️ フォールバックモード

APIキーが設定されていない、またはAPI呼び出しに失敗した場合、アプリは**フォールバックモード**で動作します：

- 見出し、目次、本文には**テンプレートテキスト**が表示されます
- ユーザーは手動でこれらを編集できます
- アプリの基本機能（保存、編集など）は正常に動作します

---

## 📝 補足情報

### 無料枠について

Google Gemini APIには無料枠があります：

- **無料枠**: 1日あたり60リクエスト
- **レート制限**: 1分あたり60リクエスト

詳細は公式ドキュメントを参照：
https://ai.google.dev/pricing

### セキュリティ注意事項

⚠️ **APIキーの取り扱いに注意**

- APIキーは**絶対に公開しない**
- Gitにコミットしない（`.env.local`は`.gitignore`に含まれています）
- 他人と共有しない

### API使用のベストプラクティス

1. **リクエスト数を最小限に**
   - 不要な再生成を避ける
   - 生成結果をローカルに保存

2. **エラーハンドリング**
   - API呼び出し失敗時のフォールバック処理
   - ユーザーへの適切なエラーメッセージ表示

3. **パフォーマンス**
   - 生成中はローディング表示
   - タイムアウト設定

---

## ✅ チェックリスト

設定完了後、以下をチェックしてください：

- [ ] Google AI StudioでAPIキーを取得した
- [ ] `.env.local`ファイルを作成した
- [ ] Gemini APIキーを正しく設定した
- [ ] 開発サーバーを再起動した
- [ ] テーマ入力→見出し選択→目次編集→執筆の流れを確認した
- [ ] AIが実際にコンテンツを生成することを確認した
- [ ] ブラウザのコンソールにエラーがないことを確認した

---

## 🎉 完了

これで、Blog WriterアプリでGemini APIを使った完全なAI自動生成機能が使用できるようになりました！

**次のステップ**:
- 実際に記事を書いてみる
- 生成されたコンテンツを編集・改善する
- 複数の記事を作成して、アプリの機能を試す

---

## 📚 参考リンク

- [Google AI Studio](https://makersuite.google.com/app/apikey)
- [Gemini API公式ドキュメント](https://ai.google.dev/docs)
- [Gemini API料金](https://ai.google.dev/pricing)
- [Google Cloud Console](https://console.cloud.google.com/)

