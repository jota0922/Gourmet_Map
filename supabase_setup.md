# グルメマップ — Supabase セットアップ手順

個人用グルメマップアプリ（Blazor WASM + PWA + Supabase）のバックエンド初期構築メモ。
認証は「メール+パスワード（自分1アカウントのみ）」。RLSで自分のデータだけ読み書き可。

---

## 全体の順番

1. Supabase で新規プロジェクトを作成
2. **ステップ1** … テーブル + RLS を作る（SQL Editor）
3. **ステップ2** … 写真用 Storage バケット + ポリシーを作る
4. **ステップ3** … 自分のログインアカウントを1つ登録

---

## 0. 新規プロジェクト作成

- [supabase.com](https://supabase.com) でグルメマップ用プロジェクトを1つ作成。
- 無料枠はプロジェクト2つまで（DeviceStatsで1つ使用中なので残り1枠で収まる）。
- 無料枠の要点：DB 500MB / Storage 1GB / 転送5GB。**1週間アクセスが無いと自動停止**するので注意。
- 写真はアップロード前に長辺1280px・JPEG品質80%程度へ圧縮する運用（1GBを長持ちさせる）。

---

## ステップ1：テーブル + RLS（SQL Editor で実行）

```sql
-- テーブル本体（user_id を追加。ログインユーザーに紐づく）
create table places (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid not null default auth.uid()
                references auth.users(id) on delete cascade,
  status        text not null default 'want'
                check (status in ('want','visited')),   -- 行きたい / 行った
  name          text not null,                          -- 店名
  address       text,                                   -- 住所
  lat           double precision,                       -- 緯度（登録時にジオコーディングして保存）
  lng           double precision,                       -- 経度
  url           text,                                   -- 公式サイト
  x_url         text,                                   -- X
  instagram_url text,                                   -- Instagram
  comment       text,                                   -- 感想
  visited_on    date,                                   -- 訪問日（行きたい段階はNULL）
  tags          text[] not null default '{}',           -- タグ（複数可）
  photo1_path   text,                                   -- Storageのパス（1枚目）
  photo2_path   text,                                   -- Storageのパス（2枚目、最大2枚）
  created_at    timestamptz not null default now(),
  updated_at    timestamptz not null default now()
);

create index idx_places_name    on places (name);
create index idx_places_address on places (address);
create index idx_places_tags    on places using gin (tags);
create index idx_places_user    on places (user_id);

-- RLSを有効化（これで一旦"全ブロック"）
alter table places enable row level security;

-- 自分のデータだけ 読み/追加/更新/削除 できるポリシー
create policy "own places - select" on places
  for select using (auth.uid() = user_id);
create policy "own places - insert" on places
  for insert with check (auth.uid() = user_id);
create policy "own places - update" on places
  for update using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "own places - delete" on places
  for delete using (auth.uid() = user_id);
```

**ポイント**
- `user_id` は `default auth.uid()` なので、登録時に自動で「今ログインしてる自分」が入る（アプリ側で毎回セット不要）。
- RLSポリシーで全操作に `auth.uid() = user_id` をかけているので、他人はもちろん未ログインでは一切触れない。

---

## ステップ2：写真用の Storage バケット

1. ダッシュボードの **Storage → New bucket**
   - 名前：`place-photos`
   - **Public：オフ（非公開）**
2. 作成後、下のポリシーを SQL Editor で実行。
   - 写真の保存パス運用：`place-photos/{自分のuser_id}/ファイル名`

```sql
-- 写真ファイルもアップロード者本人しか読めない
create policy "own photos - all" on storage.objects
  for all
  using (
    bucket_id = 'place-photos'
    and (storage.foldername(name))[1] = auth.uid()::text
  )
  with check (
    bucket_id = 'place-photos'
    and (storage.foldername(name))[1] = auth.uid()::text
  );
```

---

## ステップ3：自分のログインアカウントを1つ作る

- **Authentication → Users → Add user** で、自分のメール+パスワードを1件登録。
- これが唯一のログインアカウント。
- 「Confirm email」がオンだと確認メールが必要。面倒ならユーザー作成時に確認済みにするか、設定で切る。

---

## アプリ側の要注意メモ（実装フェーズ用）

- Blazor WASM は anon key がブラウザに露出する → **RLS必須**（上で対応済み）。
- **セッション永続化を実装すること**：ログイン成功時にトークンを localStorage へ保存、起動時に復元。
  これを入れないとページを閉じるたびにログインが飛ぶ。入れれば「初回だけログイン」で済む。
- **DeviceStats（`Uejo_BlazorServer_Test\Test_uejo`。フォルダ名に反して中身は Blazor WASM）から流用できるもの：**
  `AuthService.cs` / `SupabaseClientProvider.cs` / `Login.razor` / `SignUp.razor` / `SupabaseConfig`＋DI構成。
  → これらはそのままコピーで使える。
- **ただし DeviceStats にはセッション永続化が未実装**（`SupabaseOptions` に `AutoRefreshToken=true` はあるが
  `SessionHandler` が無い＝トークンをlocalStorageに保存していない）。
  → グルメマップでは `IGotrueSessionPersistence` を実装した `SessionHandler` を1個追加し、
  `SupabaseOptions.SessionHandler` にセットすること。これで初めて「初回だけログイン」になる。
  （DeviceStats側にも同じものを入れれば、あちらも再ログイン不要にできる）
- Supabase はデフォルトでセッション強制切れ・無操作タイムアウトともにオフ＝実質ログインしっぱなしにできる。
- ジオコーディング（住所→緯度経度）は Nominatim（無料）を登録時に一度だけ叩き、lat/lng をDBへ保存。地図表示は保存済み座標を読むだけ。
- 地図は Leaflet.js + OpenStreetMap を JS Interop で表示（APIキー不要）。
