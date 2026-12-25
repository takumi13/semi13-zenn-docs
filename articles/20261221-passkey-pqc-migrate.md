---
title: "WebAuthのPQC移行手段をExplainerも含めて整理する"
emoji: "🗝"
type: "idea" # tech: 技術記事 / idea: アイデア
topics: ["passkey", "webauthn", "pqc"]
published: true
---

この記事はDigital Identity技術勉強会 #iddance Advent Calendar 2026の12/21分の記事です。  
https://qiita.com/advent-calendar/2026/iddance

本記事では、PQC対応済パスキーへの移行方式について、現在提案されている2つの方式と、2026年12月現在でも利用可能な方式について、それぞれ私の理解を整理します。

## 1. パスキーのPQC移行が必要な背景

2026年12月5日に、OpenAIとAnthropicがPQC（Post-Quantum Cryptography／耐量子計算機暗号）への早期の移行を呼びかける共同声明を発表しました。

> 暗号技術の最近の進展に関する OpenAI と Anthropic の共同声明  
> https://openai.com/ja-JP/index/joint-statement-recent-advances-cryptography/

これにより、各界隈でもPQC移行への温度感が急速に上がっているのを感じています。

## 2. パスキーのPQC移行方式超概要

### 2-1. 2026年12月時点で利用可能なパスキーのPQC移行方式

:::message
2026/12/21より`Passkey Refresh`という名称でリリースされました
https://passkeys.dev/docs/advanced/alg-migration/#passkey-refresh
:::

一応できますが、UXに課題ありです。

現在のwebAuthnの仕様の範囲でES256方式等で登録済のパスキーをPQC(ML-DSA-xx)対応済のパスキーに移行するためには、RP側の実装を工夫して、Assertion後にML-DSAのAttestationを促すような導線を作る必要があります。具体的には、`navigator.credentials.create()`時に`pubKeyCredParams`パラメータをつけることで、RPが受け入れ可能な公開鍵暗号アルゴリズムを優先順位付きでAuthenticatorへ伝達することができるので、Assertion後の画面に`navigator.credentials.get()`で特定済のCSOEアルゴリズムがPQC未対応の場合に、`create()`の実行を促すボタンを配置するようなイメージです。

Assertion直後にAttestationする必要があり、エンドユーザ目線ではよくわからないまま2回パスキーを呼ばれるように感じるのではないかなと思います。

画面遷移イメージ  
![](/images/passkey-pqc-migrate/webauthn_pqc_migration.png)

### 2-2. 現在提案されている検討中の2方式（Explainer）

時系列としては共同声明よりも前ですが、WebAuthnについても2026年4月22日にMicrosoftが既存のパスキーをPQC（ML-DSA等）へ移行する方法を議論するissueを起票しています。

> [PQ] Post Quantum Crypto and WebAuthn Transition for RP# 2417  
> https://github.com/w3c/webauthn/issues/2417

このissueの中では2つのExplainerが提案されています。

- [Algorithm Policy](https://github.com/w3c/webauthn/blob/main/explainers/alg-policy.md)
  - 同一のアカウント（rpId + userId）に対して、アルゴリズムごとに複数のクレデンシャルを保持できるようにする提案。
  - RPが受け入れるアルゴリズムを指定し、古い暗号方式を段階的に置き換えることを目指している。
  - `acceptedAlgs` / `algPolicy` などの新規パラメータ追加
- [Algorithm Upgrades](https://github.com/w3c/webauthn/blob/main/explainers/alg-upgrades.md)
  - Algorithm Policyのよりシンプルな代替案としての提案
  - Assertion Requestと同時に新しいクレデンシャル作成を要求する拡張により、既存のAssertionのUXをなるべく下げずにPQC移行を進める仕組み
  - `algUpgrade` などの新規パラメータ追加

いずれの方式も2026年12月時点では主要なブラウザ（Chrome, Edge, Safari等）での利用はできません。Chromeは`Algorithm Upgrades`を先に利用開始できるように、以下のissueを起点にChroniumの開発を進行中のようです。

> WebAuthn virtual authenticator: Post-quantum algorithm upgrade support  
> https://issues.chromium.org/issues/594824272

## 3. Explainerの現状理解

そもそもまだ実機で試せないので、実機検証可能になったときすぐ試せるように、現時点のExplainerについて自分なりに整理します。

### 3-1. Algorithm Policy

新しいwebAuthnの設計思想として、`(rpId, user.id)`ごとに複数の認証情報を持てるようにすることを提案しています。一方、このとき各認証情報はそれぞれ異なるCOSEアルゴリズムを使用しなければいけない制約をつけています。

したがって、一意の鍵を`(rpId, user.id)`ではなく`(rpId, user.id, alg)`とすることが本方式の前提事項です。

そこで、`navigator.credentials.get()`の引数として

* `preferredAlgs: []`
* `extensions.algPolicy: {createAlgs:[], createExtensions:{}, deleteCredentials}`

の2つを追加し、`get()`時にPQC対応のアルゴリズムを指定し、Assertion前にPQC対応パスキーを登録しなおすような移行処理を行います。

1. `preferredAlgs`で指定されたCOSEアルゴリズムの優先順位付きリストを確認
2. `algPolicy.createAlgs`で指定されたCOSEアルゴリズムの優先度順のリストのうち、アカウント内で保持していないサポート対象の最適なアルゴリズムを使ってAuthenticatorがパスキーを作成
3. 作成に成功すれば、`deleteCredentials`で指定したアルゴリズム（PQC未対応のものを指定しておく想定）のパスキーを削除

簡略化してますが、シーケンスイメージは以下の通りです。  
![](/images/passkey-pqc-migrate/webauthn_alg_policy.png)

### 3-2. Algorithm Upgrades

Algorithm Upgradesでは、普段のAssertionと同時にPQC対応パスキーを作成し、RP側で旧パスキーを置き換えます。

`navigator.credentials.get()`の引数として

* `extensions.algUpgrade: {pubKeyCredParams: []}`

を追加し、`create()`時と同じようにRPが受け入れ可能な公開鍵暗号アルゴリズムを優先順位付きで指定します。

例えば、ML-DSA-44（-48）、ES256（-7）の順に指定した場合、以下のような移行処理になります。なお、既に最優先の対応アルゴリズムを使用している場合は、通常通りAssertionを行います。

1. Authenticatorが`pubKeyCredParams`から自身が対応する最優先のアルゴリズムを選択
2. 認証に使用するパスキーがES256で、選択されたアルゴリズムがML-DSA-44の場合、新しいパスキーを作成し、旧パスキーも保持しておく
3. 新しいパスキーのCredential IDや公開鍵を含む`authenticatorData`を、旧パスキーで署名するAssertionの拡張出力（`algUpgrade.authData`）に含めて返却
4. FIDOサーバ側で旧パスキーによるAssertionと新しいパスキーの情報を検証し、成功すれば新しいパスキーの情報を登録して旧パスキーの情報を置き換える

簡略化してますが、シーケンスイメージは以下の通りです。  
![](/images/passkey-pqc-migrate/webauthn_alg_upgrades.png)

また、通信切断等で新しいパスキーの情報がFIDOサーバに届かなかった場合に備え、Authenticator側では旧パスキーを保持しておきます。次回の認証時に`allowCredentials`で旧Credential IDを指定すれば、旧パスキーに戻すことができます。ユーザー名なしで認証する場合も、`restoreCredentials`拡張で取得したCredential IDの一覧からRP側に登録済のCredential IDを探し、そのIDを`allowCredentials`で指定して再度`get()`を実行することで復旧できます。

復旧時のシーケンスイメージ  
![](/images/passkey-pqc-migrate/webauthn_alg_upgrades_recovery.png)

### 3-3. Explainerの2方式の違い（UXとRPの実装）

UXとしての違いはほぼなさそうです。どちらも通常の`get()`の中で新しいパスキーを作成するので、エンドユーザ目線ではいつも通りAsertionしたらいつの間にかPQC対応パスキーに移行していた、という見え方をすると思います。

Algorithm Policyでは複数のアルゴリズムのパスキーを併存させ、RP側で柔軟に制御できます。Algorithm Upgradesでは既存のパスキーを順次置き換える方式を採用することで、RPやAuthenticator側の実装をシンプルにしています。

## 4. おわりに

Algorithm Upgradesを検証できる日が楽しみです。

おそらく、ChromeでAlgorithm Upgradesのプレビュー版などがリリースされた瞬間 [py_webauthn
](https://github.com/duo-labs/py_webauthn/blob/master/CHANGELOG.md) のCHANGELOGが更新され、 https://webauthn.io などで検証可能な状態になっているのではないかなと思います。

間に合うならpy_webauthnにcommitされる前に手元で検証してみたいですが、さすがに間に合わないでしょうね..。

ではまた。

## 参考文献

[PQ] Post Quantum Crypto and WebAuthn Transition for RP# 2417  
https://github.com/w3c/webauthn/issues/2417

WebAuthn virtual authenticator: Post-quantum algorithm upgrade support  
https://issues.chromium.org/issues/594824272

Algorithm Policy  
https://github.com/w3c/webauthn/blob/main/explainers/alg-policy.md

Algorithm Upgrades  
https://github.com/w3c/webauthn/blob/main/explainers/alg-upgrades.md

Passkey Refresh  
https://passkeys.dev/docs/advanced/alg-migration/#passkey-refresh