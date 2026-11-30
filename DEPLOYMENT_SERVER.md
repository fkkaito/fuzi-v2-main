# 常時稼働サーバー移行

Windows、Linux、またはNAS上にNode.jsが不要なDockerホストを用意します。

## 起動

```sh
docker compose up -d --build
```

ブラウザで `http://サーバーIP:3000` を開きます。

## Ollamaの外部公開

Docker構成ではOllamaはコンテナ内ネットワークから利用されます。LANの職員PCへOllamaを直接公開する必要はありません。

最初の起動では`gemma4:12b`を約7.6GBダウンロードします。

## 再起動

`restart: unless-stopped`により、コンテナ停止やサーバー再起動後にアプリとOllamaを自動再起動します。

サーバー再起動後もDocker自動起動を有効にしてください。

```sh
docker update --restart unless-stopped fuzi-v2-main-ollama-1
docker update --restart unless-stopped fuzi-v2-main-app-1
```

## GPUを使う場合

NVIDIA Docker環境では`ollama`サービスに以下を追加します。

```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: all
          capabilities: [gpu]
```
