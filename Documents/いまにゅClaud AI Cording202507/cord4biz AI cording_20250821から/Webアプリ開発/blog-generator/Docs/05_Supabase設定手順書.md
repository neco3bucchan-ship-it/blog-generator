# 🗄️ Supabase設定手順書

## 📋 概要

このドキュメントでは、Blog WriterアプリケーションのSupabase設定手順を非エンジニア向けに詳細に説明します。

## 🎯 設定目標

### 設定後の環境
- ✅ **Supabaseプロジェクト**: データベース・認証サービス
- ✅ **データベーステーブル**: 記事管理用テーブル
- ✅ **認証設定**: ユーザー認証機能
- ✅ **RLS設定**: セキュリティ設定
- ✅ **API接続**: アプリケーションとの連携

## 🚀 Supabase設定手順

### Step 1: Supabaseアカウントの作成（5分）

#### 1.1 アカウント作成
1. [Supabase公式サイト](https://supabase.com/) にアクセス
2. 「Start your project」をクリック
3. GitHubアカウントでサインアップ
4. メール認証を完了

#### 1.2 組織の作成
1. ダッシュボードにアクセス
2. 「Create a new organization」をクリック
3. 組織名を入力（例：My Organization）
4. 組織を作成

### Step 2: プロジェクトの作成（10分）

#### 2.1 新しいプロジェクトの作成
1. 「New project」をクリック
2. プロジェクト情報を入力

**プロジェクト設定:**
- **Name**: blog-writer-app
- **Database Password**: 強力なパスワードを設定（例：MySecurePassword123!）
- **Region**: 最寄りのリージョンを選択（例：Asia Northeast (Tokyo)）

#### 2.2 プロジェクトの初期化
1. 「Create new project」をクリック
2. プロジェクトの作成完了を待つ（約2-3分）
3. プロジェクトダッシュボードにアクセス

### Step 3: データベーステーブルの作成（15分）

#### 3.1 SQL Editorの開く
1. 左サイドバーの「SQL Editor」をクリック
2. 「New query」をクリック

#### 3.2 プロファイルテーブルの作成
```sql
-- プロファイルテーブル
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  email TEXT,
  display_name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

**実行手順:**
1. 上記のSQLをコピー
2. SQL Editorに貼り付け
3. 「Run」ボタンをクリック
4. 成功メッセージを確認

#### 3.3 記事テーブルの作成
```sql
-- 記事テーブル
CREATE TABLE articles (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  theme TEXT NOT NULL,
  target_audience TEXT NOT NULL CHECK (target_audience IN ('beginner', 'intermediate', 'advanced')),
  heading TEXT NOT NULL,
  status TEXT DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'archived')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 3.4 記事セクションテーブルの作成
```sql
-- 記事セクションテーブル
CREATE TABLE article_sections (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  article_id UUID REFERENCES articles(id) ON DELETE CASCADE,
  section_number INTEGER NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  content TEXT,
  word_count INTEGER DEFAULT 0,
  is_completed BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Step 4: RLS（Row Level Security）の設定（10分）

#### 4.1 プロファイルテーブルのRLS設定
```sql
-- プロファイルのRLS
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- ユーザーは自分のプロファイルのみ閲覧可能
CREATE POLICY "Users can view own profile" ON profiles FOR SELECT USING (auth.uid() = id);

-- ユーザーは自分のプロファイルのみ更新可能
CREATE POLICY "Users can update own profile" ON profiles FOR UPDATE USING (auth.uid() = id);
```

#### 4.2 記事テーブルのRLS設定
```sql
-- 記事のRLS
ALTER TABLE articles ENABLE ROW LEVEL SECURITY;

-- ユーザーは自分の記事のみ閲覧可能
CREATE POLICY "Users can view own articles" ON articles FOR SELECT USING (auth.uid() = user_id);

-- ユーザーは自分の記事のみ作成可能
CREATE POLICY "Users can insert own articles" ON articles FOR INSERT WITH CHECK (auth.uid() = user_id);

-- ユーザーは自分の記事のみ更新可能
CREATE POLICY "Users can update own articles" ON articles FOR UPDATE USING (auth.uid() = user_id);

-- ユーザーは自分の記事のみ削除可能
CREATE POLICY "Users can delete own articles" ON articles FOR DELETE USING (auth.uid() = user_id);
```

#### 4.3 記事セクションテーブルのRLS設定
```sql
-- 記事セクションのRLS
ALTER TABLE article_sections ENABLE ROW LEVEL SECURITY;

-- ユーザーは自分の記事のセクションのみ閲覧可能
CREATE POLICY "Users can view own article sections" ON article_sections FOR SELECT USING (
  EXISTS (SELECT 1 FROM articles WHERE id = article_sections.article_id AND user_id = auth.uid())
);

-- ユーザーは自分の記事のセクションのみ作成可能
CREATE POLICY "Users can insert own article sections" ON article_sections FOR INSERT WITH CHECK (
  EXISTS (SELECT 1 FROM articles WHERE id = article_sections.article_id AND user_id = auth.uid())
);

-- ユーザーは自分の記事のセクションのみ更新可能
CREATE POLICY "Users can update own article sections" ON article_sections FOR UPDATE USING (
  EXISTS (SELECT 1 FROM articles WHERE id = article_sections.article_id AND user_id = auth.uid())
);

-- ユーザーは自分の記事のセクションのみ削除可能
CREATE POLICY "Users can delete own article sections" ON article_sections FOR DELETE USING (
  EXISTS (SELECT 1 FROM articles WHERE id = article_sections.article_id AND user_id = auth.uid())
);
```

### Step 5: 認証設定（10分）

#### 5.1 認証設定の確認
1. 左サイドバーの「Authentication」をクリック
2. 「Settings」をクリック
3. 認証設定を確認

#### 5.2 Email認証の設定
**設定項目:**
- **Enable email confirmations**: 有効
- **Enable email change confirmations**: 有効
- **Enable phone confirmations**: 無効（必要に応じて）

#### 5.3 認証プロバイダーの設定
**設定項目:**
- **Email**: 有効
- **Google**: 無効（必要に応じて）
- **GitHub**: 無効（必要に応じて）

### Step 6: API設定の確認（5分）

#### 6.1 API設定の確認
1. 左サイドバーの「Settings」をクリック
2. 「API」をクリック
3. API設定を確認

#### 6.2 必要な情報の取得
**取得する情報:**
- **Project URL**: `https://your-project-id.supabase.co`
- **anon public key**: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`

#### 6.3 環境変数の設定
```env
# .env.localファイルに追加
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Step 7: 動作確認（10分）

#### 7.1 データベースの確認
1. 左サイドバーの「Table Editor」をクリック
2. 作成したテーブルが表示されることを確認
3. テーブル構造が正しいことを確認

#### 7.2 認証の確認
1. 左サイドバーの「Authentication」をクリック
2. 「Users」をクリック
3. ユーザー一覧が表示されることを確認

#### 7.3 API接続の確認
1. アプリケーションを起動
2. ブラウザで `http://localhost:3000` にアクセス
3. エラーが発生していないことを確認

## 🔧 トラブルシューティング

### よくある問題と解決方法

#### 1. プロジェクトが作成できない
**原因**: 組織が作成されていない
**解決方法**:
1. 組織を作成
2. 組織内でプロジェクトを作成
3. 適切な権限を確認

#### 2. データベーステーブルが作成できない
**原因**: SQLの構文エラー
**解決方法**:
1. SQLの構文を確認
2. エラーメッセージを確認
3. 段階的に実行

#### 3. RLS設定が動作しない
**原因**: ポリシーの設定ミス
**解決方法**:
1. ポリシーの構文を確認
2. テーブル名が正しいか確認
3. 権限設定を確認

#### 4. 認証が動作しない
**原因**: 認証設定の問題
**解決方法**:
1. 認証設定を確認
2. Email認証が有効になっているか確認
3. 環境変数が正しく設定されているか確認

#### 5. API接続エラー
**原因**: 環境変数の設定ミス
**解決方法**:
1. 環境変数が正しく設定されているか確認
2. プロジェクトURLとAPIキーが正しいか確認
3. 開発サーバーを再起動

## 📊 設定確認チェックリスト

### プロジェクト設定
- [ ] Supabaseアカウントが作成されている
- [ ] プロジェクトが作成されている
- [ ] データベースパスワードが設定されている
- [ ] リージョンが適切に選択されている

### データベース設定
- [ ] プロファイルテーブルが作成されている
- [ ] 記事テーブルが作成されている
- [ ] 記事セクションテーブルが作成されている
- [ ] テーブル構造が正しい

### セキュリティ設定
- [ ] RLSが有効になっている
- [ ] プロファイルテーブルのポリシーが設定されている
- [ ] 記事テーブルのポリシーが設定されている
- [ ] 記事セクションテーブルのポリシーが設定されている

### 認証設定
- [ ] Email認証が有効になっている
- [ ] 認証プロバイダーが適切に設定されている
- [ ] 認証設定が保存されている

### API設定
- [ ] プロジェクトURLが取得されている
- [ ] APIキーが取得されている
- [ ] 環境変数が正しく設定されている
- [ ] API接続が正常に動作する

## 🎯 次のステップ

Supabase設定が完了したら、以下のステップに進むことができます：

1. **アプリケーションの開発**
   - 認証機能の実装
   - 記事管理機能の実装
   - UI/UXの改善

2. **テスト・検証**
   - 認証機能のテスト
   - 記事管理機能のテスト
   - セキュリティの確認

3. **本番環境へのデプロイ**
   - 本番用Supabaseプロジェクトの作成
   - 本番環境の設定
   - ドメイン設定

---

**作成日**: 2025年1月27日  
**バージョン**: 1.0  
**対象**: 非エンジニア向け  
**所要時間**: 約1時間
