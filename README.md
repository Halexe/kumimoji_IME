# 組文字 IME辞書

JIS X 0213 の組文字（㌀〜🈀）をIMEに一括登録するための辞書ファイルです。

読みを入力すると組文字が変換候補に出るようになります。
例: `あぱーと` → `㌀`

## ファイル一覧

| ファイル | 対象IME | エンコード |
| --- | --- | --- |
| `windows_ime_dict.txt` | Microsoft IME (Windows) | UTF-16 LE (BOM付き) |
| `google_ime_dict.txt` | Google日本語入力 (Win/Mac) | UTF-8 |
| `mac_ime_dict.plist` | macOS日本語IM (Kotoeri) | UTF-8 |

---

## インポート手順

### Microsoft IME (Windows)

1. タスクバーの「あ / A」を右クリック →「単語の追加」
2. ウィンドウ下部の「ユーザー辞書ツール」を開く
3. メニュー「ツール」→「テキストファイルからの登録」
4. `windows_ime_dict.txt` を選択して開く

### Google日本語入力 (Windows / Mac 共通)

1. システムトレイ / メニューバーの「あ」を右クリック →「辞書ツール」
2. メニュー「管理」→「テキストファイルからインポート」
3. `google_ime_dict.txt` を選択
4. インポート形式:「読み・単語・品詞」を選択してOK

### macOS 日本語IM (Kotoeri)

#### 方法A: システム設定から（推奨）

1. 「システム設定」→「キーボード」→「ユーザー辞書」
2. 既存エントリを全選択して削除（必要なら先にエクスポートしてバックアップ）
3. `mac_ime_dict.plist` の内容を手動でインポート

#### 方法B: ターミナルで既存辞書にマージ

```bash
# 既存のユーザー辞書をバックアップ
cp ~/Library/Dictionaries/DCIMUserDictionary.db ~/Desktop/DCIMUserDictionary.db.bak

# plistを所定の場所にコピー（既存データが上書きされるため要注意）
# この方法は既存の登録単語が消えるので、辞書が空の場合のみ推奨
cp mac_ime_dict.plist ~/Library/Dictionaries/
```

---

## エントリ数

95語（㋿、㌀〜㍗、㍻〜㍾、㍿、🈀）
