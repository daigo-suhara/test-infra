# Prow Deployment and Operations Guide

このドキュメントでは、`daigo-suhara/homelab` クラスタ上に Prow CI 環境を構築・運用するための手順をまとめます（`metal3-io/project-infra/prow` と同じ構成方針に基づいています）。

## Architecture

- **Control Plane (`prow` namespace)**: `hook`, `prow-controller-manager`, `deck` (Spyglass), `crier`, `tide`, `horologium`, `sinker`, `statusreconciler`, `ghproxy`
- **Job Execution (`test-pods` namespace)**: ProwJob の Pod を隔離実行
- **GitOps (`Argo CD`)**: `daigo-suhara/homelab` の `argocd/workloads/platform/prow.yaml` が本リポジトリの `prow/` を監視し、マニフェストおよび `config` / `plugins` / `job-config` ConfigMap を自動同期します
- **Ingress (`Gateway API`)**: `public` Gateway (`prow.pochizo.com`) の HTTPS リスナーから `/hook` → `hook:8888`、`/` → `deck:80` へルーティングします
- **Storage (`Rook-Ceph RGW`)**: `ObjectBucketClaim` (`prow-logs`) を自動作成し、クラスタ内の `prow-obc-store` 経由で Prow 用の S3 認証 JSON (`s3-credentials`) を `prow` / `test-pods` 両 Namespace に自動生成します

## Prerequisites

- `daigo-suhara/homelab` ワークロードクラスタが稼働し、以下が同期済みであること
  - Cilium Gateway API (`public` Gateway) + cert-manager
  - Rook-Ceph (`rook-ceph-delete-bucket` StorageClass / RGW)
  - External Secrets Operator（`prow-logs` OBC の認証情報をクラスタ内で S3 JSON に変換するために使用）
- DNS に `prow.pochizo.com` のレコードが設定され、`public` Gateway へ到達できること
- `kubectl` でワークロードクラスタへ接続できること

## Step 1: GitHub App の作成とインストール

GitHub の **Settings → Developer settings → GitHub Apps → New GitHub App** から Prow 用の App を作成します。

- **GitHub App name**: 任意（例: `homelab-prow`）
- **Homepage URL**: `https://prow.pochizo.com`
- **Webhook**: Active にチェック
  - **Webhook URL**: `https://prow.pochizo.com/hook`
  - **Webhook secret**: 以下のコマンドで生成した文字列を設定
    ```bash
    openssl rand -hex 20
    ```
- **Repository permissions**:
  - Administration: Read & write（`branchprotector` で Branch Protection を自動管理するため）
  - Checks: Read & write
  - Commit statuses: Read & write
  - Contents: Read & write
  - Issues: Read & write
  - Metadata: Read-only
  - Pull requests: Read & write
- **Subscribe to events**:
  - Issue comment
  - Issues
  - Label
  - Pull request
  - Pull request review
  - Pull request review comment
  - Push
  - Status

作成後、以下を実施します：

1. 画面上部の **App ID** を控える
2. **Private keys → Generate a private key** から `.pem` ファイルをダウンロードする
3. **Install App** から `daigo-suhara/homelab` と `daigo-suhara/test-infra` の両リポジトリにインストールする

## Step 2: Kubernetes Secret の作成

`prow` Namespace に Webhook 検証用の `hmac-token` と GitHub App 認証用の `github-token` を作成します。

```bash
kubectl create namespace prow --dry-run=client -o yaml | kubectl apply -f -

kubectl -n prow create secret generic hmac-token \
  --from-literal=hmac='<WEBHOOK_SECRET>'

kubectl -n prow create secret generic github-token \
  --from-literal=appid='<GITHUB_APP_ID>' \
  --from-file=cert=/path/to/private-key.pem
```

## Step 3: リポジトリのプッシュと同期

1. 本リポジトリ (`daigo-suhara/test-infra`) を GitHub へプッシュする：
   ```bash
   git remote add origin https://github.com/daigo-suhara/test-infra.git
   git add .
   git commit -m "Initialize Prow CI infrastructure"
   git push -u origin main
   ```
2. `daigo-suhara/homelab` の変更をコミット・プッシュする（Argo CD が `prow-crd` → `prow` の順に同期します）

## Step 4: 動作確認

### 1. ストレージおよび Secret の確認

```bash
kubectl get obc -n prow
kubectl get secret -n prow hmac-token github-token s3-credentials
kubectl get secret -n test-pods s3-credentials
```

### 2. Prow コンポーネントの稼働確認

```bash
kubectl get pods -n prow
kubectl get httproute -n prow
```

すべての Pod が `Running` / `Ready` になったら、ブラウザで `https://prow.pochizo.com` を開いて Deck UI が表示されることを確認します。

### 3. ジョブ実行と Spyglass ログの確認

- 定期ジョブ (`periodic-homelab-kustomize-build`) の実行確認：
  ```bash
  kubectl get prowjobs -n prow
  kubectl get pods -n test-pods
  ```
- PR テストの確認：`daigo-suhara/homelab` または `daigo-suhara/test-infra` で PR を作成し、`pull-*-kustomize-build` や `pull-test-infra-checkconfig` が自動起動してコメント・ステータスが返ること、Deck UI から Spyglass ログが閲覧できることを確認します。

## Operations

### ジョブやプラグインの追加・変更

1. `prow/config/config.yaml`、`prow/config/plugins.yaml`、または `prow/config/jobs/*.yaml` を編集して PR を作成します
   - 新しいジョブファイルを追加した場合は `prow/kustomization.yaml` の `job-config` `configMapGenerator` にも追記します
2. PR 上で `pull-test-infra-checkconfig` と `pull-test-infra-kustomize-build` が自動実行されます
3. マージ後、Argo CD が ConfigMap を更新し、各 Prow コンポーネントが設定を自動リロードします

### Prow コンポーネントのバージョン更新

`prow/manifests/*.yaml`、`prow/config/config.yaml`（`utility_images`）、`prow/config/jobs/test-infra.yaml`（`checkconfig`）のイメージタグ（例: `v20261130-d4b241491`）をまとめて更新します。

### ローカルでの事前検証

```bash
kustomize build prow > /dev/null
```
