# Nginx + FastAPI 独立プロジェクト環境構築ガイド（最終版）

## 目次
1. [環境準備](#1-環境準備)
2. [Nginxのインストールと設定](#2-nginxのインストールと設定)
3. [メニューサイトの作成](#3-メニューサイトの作成)
4. [既存プロジェクト（pdf_marge）の設定](#4-既存プロジェクトpdf_margeの設定)
5. [新規プロジェクトの追加方法](#5-新規プロジェクトの追加方法)
6. [自動起動設定](#6-自動起動設定)
7. [動作確認](#7-動作確認)
8. [AWS移行の準備](#8-aws移行の準備)

---

## 1. 環境準備

### 現在の構成確認

```bash
# 現在のディレクトリ構成
ls -la /Users/k-simo/PycharmProjects/

# Apacheが起動している場合は停止
brew services stop httpd
```

### ディレクトリ構造（完成形）

```
/Users/k-simo/PycharmProjects/
├── menu_site/              # メニュー用静的サイト（軽量）
│   ├── index.html
│   └── static/
│       ├── css/
│       └── js/
│
├── pdf_marge/              # PyCharmプロジェクト1（独立）
│   ├── .idea/
│   ├── .venv312/
│   ├── app.py
│   ├── src/
│   ├── templates/
│   ├── static/
│   ├── logs/
│   └── requirements.txt
│
├── image_processor/        # PyCharmプロジェクト2（独立）
│   └── ...
│
└── data_analyzer/          # PyCharmプロジェクト3（独立）
    └── ...
```

---

## 2. Nginxのインストールと設定

### インストール

```bash
# Nginxをインストール
brew install nginx

# バージョン確認
nginx -v

# 起動してテスト
brew services start nginx

# ブラウザで確認: http://localhost:8080/
# "Welcome to nginx!" が表示されればOK
```

### Nginx設定ファイルの配置

```bash
# 既存設定をバックアップ
cp /opt/homebrew/etc/nginx/nginx.conf /opt/homebrew/etc/nginx/nginx.conf.backup

# 新しい設定をコピー
cp ~/Downloads/nginx_independent_projects.conf /opt/homebrew/etc/nginx/nginx.conf

# 設定ファイルの構文チェック
nginx -t

# エラーがなければ再起動
brew services restart nginx
```

---

## 3. メニューサイトの作成

### ディレクトリ作成

```bash
# メニュー用ディレクトリを作成
mkdir -p /Users/k-simo/PycharmProjects/menu_site/static/css
mkdir -p /Users/k-simo/PycharmProjects/menu_site/static/js
```

### メニューページの配置

```bash
# ダウンロードしたHTMLファイルをコピー
cp ~/Downloads/menu_index.html /Users/k-simo/PycharmProjects/menu_site/index.html
```

### 確認

```bash
# Nginxを再起動
brew services restart nginx

# ブラウザで確認
# http://localhost:8080/
# メニューページが表示されればOK
```

---

## 4. 既存プロジェクト（pdf_marge）の設定

### 4-1. app.pyの修正

```bash
cd /Users/k-simo/PycharmProjects/pdf_marge
```

`app.py` を開いて、FastAPIの初期化部分を以下のように修正:

```python
# 変更前
app = FastAPI(title="PDF結合ツール")

# 変更後
app = FastAPI(
    title="PDF結合ツール",
    root_path="/pdf_marge"  # ← この行を追加
)
```

### 4-2. ログディレクトリの作成

```bash
mkdir -p /Users/k-simo/PycharmProjects/pdf_marge/logs
```

### 4-3. 手動起動でテスト

```bash
cd /Users/k-simo/PycharmProjects/pdf_marge
source .venv312/bin/activate
uvicorn app:app --reload --host 127.0.0.1 --port 8001
```

別のターミナルで:

```bash
# 直接アクセステスト
curl http://localhost:8001/health

# Nginx経由のアクセステスト
curl http://localhost:8080/pdf_marge/health
```

両方で `{"status":"healthy"}` が返ればOK！

---

## 5. 新規プロジェクトの追加方法

将来、新しいプロジェクトを追加する手順です。

### 5-1. PyCharmで新規プロジェクト作成

```
File > New Project
Location: /Users/k-simo/PycharmProjects/image_processor
Interpreter: New virtualenv using Python 3.12
```

### 5-2. FastAPIアプリの作成

```bash
cd /Users/k-simo/PycharmProjects/image_processor

# 仮想環境作成（PyCharmで作成した場合は不要）
python3.12 -m venv .venv312
source .venv312/bin/activate

# パッケージインストール
pip install fastapi uvicorn python-multipart

# ログディレクトリ作成
mkdir logs
```

`app.py` を作成:

```python
from fastapi import FastAPI

app = FastAPI(
    title="画像処理ツール",
    root_path="/image_processor"  # ← サブパスを指定
)

@app.get("/")
async def root():
    return {"message": "画像処理ツールへようこそ"}

@app.get("/health")
async def health():
    return {"status": "healthy"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="127.0.0.1", port=8002, reload=True)
```

### 5-3. Nginx設定に追加

```bash
# Nginx設定ファイルを編集
nano /opt/homebrew/etc/nginx/nginx.conf
```

以下のセクションのコメントを外して編集:

```nginx
# 画像処理ツール（独立プロジェクト2）
location /image_processor/ {
    proxy_pass http://127.0.0.1:8002/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 300;
}
```

```bash
# 設定チェック
nginx -t

# Nginx再起動
brew services restart nginx
```

### 5-4. テスト

```bash
# アプリを起動
cd /Users/k-simo/PycharmProjects/image_processor
source .venv312/bin/activate
uvicorn app:app --reload --host 127.0.0.1 --port 8002

# 別ターミナルで確認
curl http://localhost:8080/image_processor/health
```

### 5-5. メニューに追加

```bash
nano /Users/k-simo/PycharmProjects/menu_site/index.html
```

カードを追加:

```html
<a href="/image_processor/" class="app-card">
    <span class="app-icon">🖼️</span>
    <div class="app-title">画像処理ツール</div>
    <div class="app-description">
        画像のリサイズや形式変換を行います
    </div>
    <span class="status">利用可能</span>
</a>
```

---

## 6. 自動起動設定

Mac起動時に自動でFastAPIアプリを起動する設定です。

### 6-1. pdf_marge用のplist作成

```bash
cat > ~/Library/LaunchAgents/com.user.pdf-marge.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.user.pdf-marge</string>
    
    <key>ProgramArguments</key>
    <array>
        <string>/Users/k-simo/PycharmProjects/pdf_marge/.venv312/bin/uvicorn</string>
        <string>app:app</string>
        <string>--host</string>
        <string>127.0.0.1</string>
        <string>--port</string>
        <string>8001</string>
    </array>
    
    <key>WorkingDirectory</key>
    <string>/Users/k-simo/PycharmProjects/pdf_marge</string>
    
    <key>RunAtLoad</key>
    <true/>
    
    <key>KeepAlive</key>
    <true/>
    
    <key>StandardOutPath</key>
    <string>/Users/k-simo/PycharmProjects/pdf_marge/logs/stdout.log</string>
    
    <key>StandardErrorPath</key>
    <string>/Users/k-simo/PycharmProjects/pdf_marge/logs/stderr.log</string>
    
    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/Users/k-simo/PycharmProjects/pdf_marge/.venv312/bin:/usr/local/bin:/usr/bin:/bin</string>
    </dict>
</dict>
</plist>
EOF

# サービス登録
launchctl load ~/Library/LaunchAgents/com.user.pdf-marge.plist

# 確認
launchctl list | grep pdf-marge
lsof -i :8001
```

### 6-2. 開発時の注意

開発中は自動起動を停止して、PyCharmから手動起動を推奨:

```bash
# 自動起動を停止
launchctl unload ~/Library/LaunchAgents/com.user.pdf-marge.plist

# 開発終了後、本番運用時に再度有効化
launchctl load ~/Library/LaunchAgents/com.user.pdf-marge.plist
```

---

## 7. 動作確認

### 7-1. 全体の動作確認

```bash
# Nginxが起動しているか
brew services list | grep nginx

# FastAPIアプリが起動しているか
lsof -i :8001  # pdf_marge
lsof -i :8002  # image_processor（追加した場合）

# ログ確認
tail -f /Users/k-simo/PycharmProjects/pdf_marge/logs/stderr.log
```

### 7-2. ブラウザでアクセス

- **メニュー**: http://localhost:8080/
- **PDF結合**: http://localhost:8080/pdf_marge/
- **画像処理**: http://localhost:8080/image_processor/

### 7-3. 社内他PCからのアクセス

```bash
# 自分のIPアドレスを確認
ifconfig | grep "inet " | grep -v 127.0.0.1

# 例: 192.168.1.100 の場合
# 他のPCから http://192.168.1.100:8080/ でアクセス
```

---

## 8. AWS移行の準備

将来AWSに移行する際の参考情報です。

### 8-1. 現在の構成とAWSサービスの対応

| 現在（Mac） | AWS移行先 | 説明 |
|-----------|----------|------|
| Nginx | EC2 + Nginx / ALB | Application Load Balancer推奨 |
| FastAPIアプリ | EC2 / ECS / Lambda | ECS（Docker）推奨 |
| launchd | systemd / ECS Task | サービス管理 |
| ローカルファイル | S3 | PDFなどの一時ファイル |
| logs/ | CloudWatch Logs | ログ管理 |

### 8-2. Dockerコンテナ化（AWS移行前の準備）

各プロジェクトをDockerコンテナ化しておくと、AWS移行が容易です。

**Dockerfileの例（pdf_marge）:**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8001

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8001"]
```

**docker-compose.yml（ローカルテスト用）:**

```yaml
version: '3.8'

services:
  nginx:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./menu_site:/usr/share/nginx/html
    depends_on:
      - pdf_marge
      - image_processor

  pdf_marge:
    build: ./pdf_marge
    ports:
      - "8001:8001"
    volumes:
      - ./pdf_marge:/app

  image_processor:
    build: ./image_processor
    ports:
      - "8002:8002"
    volumes:
      - ./image_processor:/app
```

### 8-3. AWS移行時の手順概要

1. **EC2インスタンス作成** または **ECS/Fargateクラスター作成**
2. **Dockerイメージをビルドしてプッシュ**（ECR）
3. **ALB（Application Load Balancer）設定**
4. **ドメイン設定**（Route 53）
5. **SSL証明書設定**（ACM）
6. **CloudWatch Logsでログ管理**
7. **S3でファイルストレージ**

詳細は移行時に別途ガイドを作成可能です。

---

## トラブルシューティング

### Nginxが起動しない

```bash
# エラーログ確認
tail -f /opt/homebrew/var/log/nginx/error.log

# 設定ファイルの構文チェック
nginx -t

# ポート8080が使用中か確認
lsof -i :8080

# 強制終了して再起動
sudo pkill nginx
brew services restart nginx
```

### FastAPIアプリにアクセスできない

```bash
# アプリが起動しているか確認
lsof -i :8001

# ログ確認
tail -f /Users/k-simo/PycharmProjects/pdf_marge/logs/stderr.log

# 直接アクセスできるか確認
curl http://localhost:8001/health

# Nginx経由でアクセスできるか確認
curl http://localhost:8080/pdf_marge/health
```

### PyCharmでの開発中に変更が反映されない

```bash
# launchdサービスを停止
launchctl unload ~/Library/LaunchAgents/com.user.pdf-marge.plist

# PyCharmまたはターミナルで --reload オプション付きで起動
uvicorn app:app --reload --host 127.0.0.1 --port 8001
```

---

## まとめ

この構成により:

✅ **各プロジェクトは完全に独立**
   - PyCharmで個別に開発可能
   - プロジェクトサイズを小さく保てる

✅ **Nginxで統合管理**
   - 1つのメニューから全プロジェクトにアクセス
   - シンプルな設定

✅ **AWS移行が容易**
   - Nginx設定ファイルはほぼそのまま使える
   - Dockerコンテナ化で簡単に移行可能

✅ **開発と本番の切り替えが簡単**
   - 開発: PyCharmから直接起動
   - 本番: launchdで自動起動

---

## 次のステップ

1. このガイドに従ってセットアップ
2. pdf_margeで動作確認
3. 新しいプロジェクトを追加してみる
4. AWS移行を検討する場合はDockerコンテナ化

ご質問があればいつでもどうぞ！
