![](https://github.com/wealsoft/arhitecture/blob/main/authentication/mise_arch.drawio.png)

# 目的

- 社内での開発活動のため
- テックブログのUX向上のため

# 要件

## 機能要件

- 社員の向けのログイン機能

## 非機能要件

- コスト

# 調査結果

## memo

- [Keycloak](https://solution.kamome-e.com/blog/archive/blog-sso-idm-20201225/)
  - [実装](https://zenn.dev/cloud_ace/articles/7de5d77ffbf350)
  - [実装２](https://zenn.dev/light130/articles/fecd82788b8bdb)
- [Oktaコスト](https://www.hitachi-solutions.co.jp/okta/sp/price/)

## 各種技術のコスト関連情報

# ブレスト

- リポジトリの分割方針
- パイプラインのコスト
- 認証基盤をテックブログ自体に持たせる　OR MiSeにする
- 認証基盤をSaaSにする or keycloakを使用したオンプレにする
- バックエンドをサーバーレス or VM
- DBをオンプレ(VM直建て) OR マネージド
- セキュリティをどこまで担保するか
  - APIのアクセス制限（IP制限、クラウドサービス固有のキーによる識別など）
- フロント：GCS,S3 or VM or GithubPages
- バックエンドを付与する場合はパイプラインの起動自体が有料になること

## 認証MiSe化

| 認証アプリ | 認証基盤 | 認証DB | コスト | 備考 |
| -- | -- | -- | -- | -- |
| Okta | -- | -- | 1ユーザーあたり\300 | -- |
| Keycloak | CloudRun | CloudSQL |  | -- |
| Okta | -- | -- | 1ユーザーあたり\300 | -- |


![CloudRun](https://github.com/wealsoft/arhitecture/assets/58431595/8f0d900c-3e6c-4667-a785-20689a4fd697)
https://cloud.google.com/products/calculator#id=f144f1ef-c9bc-4bb6-a78d-a507e86d0e91
