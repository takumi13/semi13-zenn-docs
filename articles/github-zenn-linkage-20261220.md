---
title: "OpenID Connect Core 1.0が作りたかった世界"
emoji: "🔐"
type: "idea" # tech: 技術記事 / idea: アイデア
topics: [OIDC]
published: false
publication_name: "oidfj"
---

## 0. はじめに

こんにちは。@semi13 です。

先日、TG40WGメンバーの数人と崎村夏彦氏（Nat Sakimura / 以下、崎村氏(※)）とのWeb対談を行いました。崎村氏は米国OpenID Foundationの理事長であり、OpenID Connect Core 1.0やPKCE(RFC7636)、JWT(RFC7519)、FAPIなどの仕様策定に携わりました。

実務において毎日触れている技術仕様の生みの親ということもあり、筆者目線では直接お話を伺える機会を得られるだけで非常に光栄に思っています。

対談の目的は、OpenID Connect Core 1.0の仕様策定に携わった崎村氏本人が、仕様策定の背景や当時考えていたことなど、いわば崎村氏が認識している暗黙知を引き出し、記事というテキスト情報として世に発信することです。

本記事は対談記事の第1弾です。OpenID Connect Core 1.0が作りたかった世界について、崎村氏との対談の様子を深堀りしていきます。

(※)崎村氏の詳細については以下をご参照ください。  
https://www.sakimura.org/about-me/

## 1. 背景

### 1-1. 今では当たり前のOpenID Connectが存在しなかった時代を生き抜いた人たちがいるということ

そもそも論ですが、[RFC 6749: The OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749) が2012年10月にFinal化、その約1年半後の2014年2月に[OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0-final.html)はFinal化しました。

OAuth2.0/OpenID Connectの世界が始まってから記事執筆時点（2026年12月）までに、すでに十二支が一周するほどの時が流れています。

本記事の執筆者は、2022年4月に新社会人になり、同年からデジタルアイデンティティの世界にはじめて足を突っ込みました。もちろん、そのころにはOpenID ConnectはIDフェデレーションを実現する標準的な手段として日本国内で広く認知され、多くのWebアプリケーションに（そのクライアント機能が）実装されていました。

12年という月日は決して短くはありませんが、標準化されていなかった過去のID管理/認証認可のための実装の一つ一つが、「OpenID Connect」という一つの仕様に収束していった世界の流れを想像すると、それがデファクトスタンダードになるまでの普及スピードは非常に「速い（≠早い）」と感じます。

では、OpenID Connectが世に放たれる以前、

*つまり、この標準仕様を策定中の時代には、*

どのような問題/課題意識があったのでしょうか。

今回は、OpenID Connect Core 1.0の生みの親である崎村氏に、仕様策定当時の想いをお伺いしました。

## 2. 崎村氏の話から考えるOpenID Connect Core 1.0が作りたかった世界を深堀り

### 2-1. IdPの集約によるエンドユーザに対する恩恵

まずは「OpenID Connect Core 1.0の仕様策定時に抱いていた思い」をお伺いしたときに、崎村氏が話されていた内容を引用します。

---

> 崎村氏「エンドユーザにとって、IDフェデレーションの概念が生まれる前の時代は、各サイトで別々のID/PWを登録し管理することが大変でした。パスワードが多すぎたので、付箋に書いてPCに貼ったり、ノートやExcelに書いて管理していました(※1)。それゆえ、ID管理を一つのIdPに集約することは、パスワード管理負荷を下げられ、またワンクリックログインによりユーザ体験が向上するので、ユーザにとっては嬉しいことでした。」 \
(※1)余談ですが、崎村氏は当時から1Passwordを使っていたらしいです。

---

もちろんこれだけではありませんが、まずは

* サイトごとのパスワード管理の複雑さ解消
* ログイン操作のUX向上

を実現したい思いがあったことがわかりました。

ちなみに、OpenID Connect Core 1.0の[1. Introduction](https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#Introduction)には、以下のような仕様策定の背景が記載されています。

RFC6749で定義されたOAuth2.0 Authorization FrameworkにID Tokenの考え方を導入することで、（クライアントがユーザ認証をするのに必要な）アイデンティティ情報をクライアントへ提供できるようになるということです。

> OpenID Connect のベースとなる OAuth 2.0 Authorization Framework [RFC6749] と OAuth 2.0 Bearer Token Usage [RFC6750] は, 3rd-party アプリケーションが HTTP リソースへの制限付きアクセス権を取得および行使するための全般的フレームワークを提供している. これらはリソースアクセスのための Access Token を取得および行使する方法は定義するが, アイデンティティ情報を提供するための標準的手段は定義しない. とりわけ, OAuth 2.0 のプロファイリングを行わずに End-User の認証に必要な情報を提供することは不可能である. 本ドキュメント読者は上記2つの仕様を理解していることが期待される.
>
> OpenID Connect は OAuth 2.0 認可プロセスを拡張し, 認証目的で利用できるようにする. 本拡張を利用する場合, Client は openid scope を指定して Authorization Request を送信する. 認証結果は ID Token (Section 2 参照) と呼ばれる JSON Web Token (JWT) [JWT] として返される. OpenID Connect をサポートする OAuth 2.0 Authentication Server は, OpenID Provider (OP) とも呼ばれる. OpenID Connect を利用する OAuth 2.0 Client は Relying Party (RP) とも呼ばれる.

また、崎村氏の言う（OpenID Connectを使った）ワンクリックログインは、ritou氏のブログ「`OIDC(OpenID Connect)はSSO(Single Sign On)をどのように実現しているか`」が分かりやすく解説しているので、本記事では割愛します。

<https://ritou.hatenablog.com/entry/2025/05/12/023029>

### 2-2. クレーム単位の提供同意、利用規約、プライバシーポリシーの管理

また、崎村氏は「同意管理」の文脈で以下のような話をされていました。

---

> 崎村氏「エンドユーザはシステム（Webアプリケーション）とID連携を通じた対話をすることになるので、そのときに「自分はこういう人である」とシステムに認識してほしいケースがあります。自分のアイデンティティを相手に「投影する」と、相手はそれを見て反応をくれる。これを私は「ユーザセントリック」と呼んでいますが、クレームを選択的に細かく指定しながらシステムと対話できるようにしたいと当時は考えていました。」
>
> TG40WG「普段の実運用ではそこまで意識する機会は少ないかもしれませんが、OAuth 2.0やOpenID Connectのように「何を相手に共有するのか」を可視化でき、ユーザ自身が必要な情報を選んで渡せる点はメリットですね。」
>
> 崎村氏「そうですね。また、相手がどういう目的でデータを使うのかを明示するために、OpenID ConnectにはプライバシーポリシーのURL（`policy_uri`）が定義されています。クライアント登録時にそれを取得しておくことで、IdPが内容を記録し、後から勝手にポリシーが変更された際に気付けるようにしたい、という期待がありました。
>
> 皆さんも色々なところで「同意」していると思いますが、後から取り扱いに変更があっても分からないですし、わざわざPDFで保存している人なんていませんよね。かなり昔の統計ですが、「使っているサービスのポリシーを全部読むだけで30日ほどかかる」と言われていました。個人がそこまで管理するのは到底不可能です。
>
> そうした管理課題を解決するためにも、OpenID Connectでは利用規約を示す `tos_uri`（`Terms of Service URL`）と、プライバシーポリシーを示す `policy_uri` を設けています。日本では利用規約にポリシーを含めてしまうケースも多いですが、国際的には分けるべきとされているため、仕様上も分離しています。」
>
> TG40WG「言われてみると、アプリのストア等に表示される規約も利用規約とプライバシーポリシーはたしか独立していますね。」

---

崎村氏が話されていた`tos_uri`と`policy_uri`は、OpenID Connect Dynamic Client Registration 1.0の[2. Client Metadata](https://openid.net/specs/openid-connect-registration-1_0.html#ClientMetadata) に定義されています。

> * **policy_uri**
>   * OPTIONAL. URL that the Relying Party Client provides to the End-User to read about how the profile data will be used. The value of this field MUST point to a valid web page. The OpenID Provider SHOULD display this URL to the End-User if it is given. If desired, representation of this Claim in different languages and scripts is represented as described in Section 2.1.
> * **tos_uri**
>   * OPTIONAL. URL that the Relying Party Client provides to the End-User to read about the Relying Party's terms of service. The value of this field MUST point to a valid web page. The OpenID Provider SHOULD display this URL to the End-User if it is given. If desired, representation of this Claim in different languages and scripts is represented as described in Section 2.1.

なお、これは執筆者の経験不足ゆえのことですが、崎村氏の話を当時聞いていたときは「なぜいきなりDCRのパラメータの話に飛んだのだろうか？」と疑問に感じていました。その後、本記事を執筆するために仕様書を読み返していると、OpenID Connet Core 1.0の[1. Introduction](https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#Introduction)の最後に以下の記載があることに気づきました。

> Relying Party は OpenID Provider 利用に必要なクレデンシャルを取得し, OP 利用に必要な情報を登録しているものとする. これの処理は通常 OpenID Connect Dynamic Client Registration 1.0 [OpenID.Registration] にある Dynamic Registration を通じて行われるが, その他の手段で行われることもある.

つまり、OpenID Connect Core 1.0は、DCRによるクライアント登録（`Dynamic Registration`）をOPへクライアントを登録する基本的な方法という位置付けで記載しています。この背景が分かり、私もようやく(※2)崎村氏の発言内容に納得感を得ることができました。

(※2)執筆者は実務においてCIAMサービスの導入/開発に従事しており、当該サービスにおいてはOPの管理者向けサイトからOIDCクライアントを事前に手動登録するユースケースしか経験がなかったため、Dynamic Registrationによるクライアント登録自体が正直新鮮でした。

ちなみに、Core 1.0の[17.1. Personally Identifiable Information](https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#PII) にはさらっと以下の記載があります。

> **17.1.  Personally Identifiable Information**
>
> The UserInfo Response typically contains Personally Identifiable Information (PII). As such, End-User consent for the release of the information for the specified purpose should be obtained at or prior to the authorization time in accordance with relevant regulations. The purpose of use is typically registered in association with the redirect_uris.
>
> Only necessary UserInfo data should be stored at the Client and the Client SHOULD associate the received data with the purpose of use statement.

この記事の余白はPIIやconsentの詳細を書くには狭すぎるので割愛しますが、Core 1.0の`17. Privacy Considerations`は、ユーザ同意を認証時かそれ以前に取得する必要があると確かに明記していました。

### 2-3. OIDCを通じてとにかく実装を単純化したかった

このテーマの内容は、特にOpenID Connectが無かった時代の技術仕様に関する具体的な問題点に言及しており、私のような2020年代からアイデンティティの世界に足を踏み込んだ人間にとっては特に新鮮な話でした。

具体的には以下の通りです。

> TG40WG「OpenID Connecが登場する以前の課題として、先ほどパスワードの観点と同意管理の観点をお話しいただきました。ほかに技術面や実装面では具体的にどのような困難があったのでしょうか」
>
> 崎村氏「当時も`SAML`や`OpenID 2.0`は存在していました。しかし、最大の問題は実装上の相互接続性が極めて低く、セキュリティホールが出続けていた点です。これはアーキテクチャレベルで避けられない問題でした。」
>
> 崎村氏「たとえばSAMLでは、`Unicode`の正規化（`Canonicalization`）や`XML`正規化（`XML-C14N`）を行い、`XPath`で指定した箇所に署名する仕様でした。しかし、署名元システムや検証先システムのそれぞれのミドルウェアが、非ASCII文字を同じロジックで解釈してくれるとは限りません。もし異なれば、署名検証が通らなくなります。さらにXMLパーサーの実装自体が極めて複雑になり、実装の不備を突く脆弱性が次々と生まれ、根本的な収束が望めない状態でした。SAML実装でよく使われる`libxml2`(※3)なども、本来はAttack Surfaceが広すぎるためセキュリティ用途での使用が推奨されていないほどです」
>
> TG40WG「技術仕様としては実現可能でも、パーサーの複雑さや統一されていない文字の正規化方法などによって、安全かつ正しく実装することが難しかったわけですね」
>
> 崎村氏「その通りです。だからこそ、Core 1.0の策定時に定めた重要な方針が**徹底的な単純化**でした。具体的には、初期の設計決定として**正規化は行わないこと**、そして**ASCIIアーマリング（ASCII Armoring）を採用すること**を決めました」
>
> TG40WG「ASCIIアーマリングとは、署名対象のデータをすべてASCII文字の範囲内に収めてやり取りする手法ですね」
>
> 崎村氏「ええ。署名する前の元のデータをバイナリを含めて`Base64URLエンコード`することで、末端のアプリケーションが署名検証を完了するまで文字列を一切変換させないようにしています」
>
> TG40WG「JWT（JSON Web Token）でよく目にする、先頭が「eyJ」で始まる文字列の仕組みですね」
>
> 崎村氏「まさにそれです。JWSやJWEのコンパクト・シリアライゼーション（`Compact Serialization`）、そしてJWTが現在のようなアーキテクチャになっているのは、XML時代に苦しめられた正規化とパーサー起因の脆弱性を排除するためでした」

(※3)libxml2: <https://gitlab.gnome.org/GNOME/libxml2/-/wikis/home>

少なくとも対談中の私は「かのにかりぜーじょん？あすきーあーまりんぐ？りぶxml？本当に何の話をしているんだ？」状態でしたが、本記事の執筆を通じて、なんとなく崎村氏が話されていた内容を理解できました。

XMLの署名検証はW3CのXML-Signature Syntax and Processingにおける [3.2 Core Validation](https://www.w3.org/Signature/Drafts/WD-xmldsig-core-200003plc/Overview.html#sec-CoreValidation) にその方法が概説されています。

この中で特に重要な記載が、崎村氏が話されていたXML署名前の正規化処理に関する内容です。

> **3.2.2 Signature Validation**  
>
> 1. Canonicalize the `SignedInfo` element based on the `CanonicalizationMethod` , if any, in `SignedInfo` .

仕様としては、XML署名上に`SignedInfo`のタグがあれば、そこに記載された正規化方法（`CanonicalizationMethod`）に従って正規化することを定めていますが、実態として当時のシステムの実装では

* そもそも`SignedInfo`のタグが無い
* タグがあっても、署名元と検証先とで正規化を行うライブラリやミドルウェアの仕様差異により、変換/正規化処理が一致しない（改行・空白などに対する処理が微妙に違うとか？）

といったことが多発していたのだろうと想像しました。

これを回避するために、崎村氏はCore 1.0の仕様、特にID Tokenを（同じく崎村氏自身が策定した仕様である）[JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-json-web-token) の方式で定義することで

```
[JOSE Header].[JWS Payload].[JWS Signature]
```

のように`.`でつないだ各文字列をBase64URLエンコードした文字列（=[JSON Web Signature (JWS)](https://datatracker.ietf.org/doc/html/draft-ietf-jose-json-web-signature)）、すなわちASCII文字列で表現できるようにしました。

つまり、JWSの3.2章に記載の以下方式で表現できるようにしました。

> 3.1.  JWS Compact Serialization Overview \
> ... \
> In the JWS Compact Serialization, a JWS is represented as the concatenation:
>
> ```
> BASE64URL(UTF8(JWS Protected Header)) || '.' || \
> BASE64URL(JWS Payload) || '.' || \
> BASE64URL(JWS Signature)
> ```

実際、Core 1.0の[2. ID Token](https://openid.net/specs/openid-connect-core-1_0.html#IDToken) には以下の通り記載されています。

> ID Token は JSON Web Token (JWT) [JWT] である. \
> .. \
> ID Token は JWS [JWS] を使って署名されなければならない (MUST). また任意で JWS [JWS] によって署名し, JWE [JWE] によって暗号化することもできる. これにより, 認証, 完全性, 否認防止, および任意で機密性を提供する (Section 16.14 参照)

OpenID Connect Core 1.0は、エンドユーザにとってのパスワード管理が煩雑という「ユーザ体験」を損なう状況を改善するのと同時に、当時のシステムがミドルウェアレベルで抱えていた技術的課題（正規化処理等）を仕様として解決することを目的に、崎村氏が策定した仕様であることがわかりました。

（参考） \
本章をLuisGot氏の [show-meスキル（show-me/SKILL.md）](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md) を利用して要約しました。以下の通りです。

![](/images/20261220_sakimura-radio-00/01.OprnIDConnectCoreが作りたかった世界/oidc-simplification.png)

### 2-4. アカウントURIからOPを発見し、ダイナミック・レジストレーションするのが本来の姿

2-1章では、ID管理を一つのIdPに集約することで、エンドユーザのパスワード管理負荷を下げられるという話がありました。ただし、これは「IdP自体が少数の大規模な事業者に集約されること」を目指していた、という意味ではありません。

この違いについてお伺いしたときに、崎村氏は以下のように話されていました。

---

> TG40WG「IdPにユーザが集約されることはあっても、IdP自体が集約されるよりは、個人がIdPを持つような世界観の方が、思想的な理想には近いのでしょうか」
>
> 崎村氏「その通りです。OpenID Connectが『中央集権』と言われると『何言ってんじゃ』と思うわけですよね（笑）」
>
> TG40WG「Core 1.0にSelf-Issued OPが入っているにも関わらず、そう言われますからね（笑）」
>
> 崎村氏「それでも大規模なIdPに収束していくのは、そっちの方がコストが安いからですね。」

---

実際にCore 1.0の[7. Self-Issued OpenID Provider](https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#SelfIssued)では、Self-Issued OpenID Providerについて、以下のように説明されています。

> 私有の self-hosted な OpenID Provider であり, 自己署名つきの ID Token を発行するもの

個人がOPを持つという話は、仕様策定者の理想として語られているだけでなく、Core 1.0の中にも記載されているわけです。

また、RPがどのOPと連携するかについても、崎村氏が「本来の姿」として挙げられたのは、以下の流れでした。

> 崎村氏「本来は、アカウントURIを入力して、OpenIDプロバイダー（OP）をディスカバリしてメタデータを取得し、DCR（ダイナミックレジストレーション）する、という流れが本来のCore 1.0の姿だった。」

2-2章で触れたDCRの話が、ここでも出てきました。

普段よく目にするログイン画面では、あらかじめ用意されたIdPのボタンを選びます。一方、崎村氏の話からは、ユーザが入力したアカウントURIをもとに、RPが連携先のOPを発見し、そのOPを利用するための登録まで行う世界が想像されました。

この流れのうち、OPの発見については、[OpenID Connect Discovery 1.0の1. Introduction](https://openid.net/specs/openid-connect-discovery-1_0.html#Introduction)に以下の記載があります。

> In order for an OpenID Connect Relying Party to utilize OpenID Connect services for an End-User, the RP needs to know where the OpenID Provider is. OpenID Connect uses WebFinger [RFC7033] to locate the OpenID Provider for an End-User. This process is described in Section 2.

> Once the OpenID Provider has been identified, the configuration information for that OP is retrieved from a well-known location as a JSON [RFC8259] document, including its OAuth 2.0 endpoint locations. This process is described in Section 4.

RPはユーザのOPを見つけるために [RFC7033: WebFinger](https://datatracker.ietf.org/doc/html/rfc7033/) を使うことを想定していました（ここではWebFingerの説明は省きます）。

また、[OpenID Connect Dynamic Client Registration 1.0の1. Introduction](https://openid.net/specs/openid-connect-registration-1_0.html#Introduction)には、以下の記載があります。

> This specification describes how an RP can register with an OP, and how registration information for the RP can be retrieved.

RPがOPに登録する方法と、その登録情報を取得する方法を定義する仕様です。2-2章で触れた`policy_uri`や`tos_uri`も、この登録時にRPがOPへ伝える情報でした。

崎村氏の話と合わせて整理すると、以下の流れになります。

1. ユーザが入力した識別子をもとに、WebFingerでOPのIssuerを発見する
2. OPの構成情報を取得し、認証エンドポイント等のメタデータを確認する
3. DCRでRPの情報をOPに登録し、`client_id`等の利用に必要な情報を取得する

なお、これは通常のOPに対するDiscovery/DCRの流れです。先ほどのSelf-Issued OPについては、Core 1.0の[7.2. Self-Issued OpenID Provider Registration](https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#SelfIssuedRegistration)に、以下の記載があります。

> Self-Issued OP を使う際は登録は必要ない. Client は登録しなくても OP に登録したかのように振る舞い, 以下の Client Registration Response を得る.
>
> client_id: Client の redirect_uri 値.  
> client_secret_expires_at: 0

また、Core 1.0の[15.3. Discovery and Registration](https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#DiscoveryAndRegistration)では、事前登録のないRPとOPとのやりとりをサポートする場合について、DiscoveryとDCRの仕様を挙げた上で、以下のように記載しています。

> しかし, 事前登録のない Relying Party と OpenID Provider 間の予期しないやりとりをサポートすることを選択したならば, OpenID Discovery 1.0 [OpenID.Discovery] と OpenID Connect Dynamic Client Registration 1.0 [OpenID.Registration] の仕様で定義されているファシリティを実装するべきである (SHOULD).

崎村氏が目指していた「本来の姿」は、すべてのRP/OPにDiscoveryとDCRの利用が必須という意味ではありませんが、ユーザが指定したOPと、その場で連携するための方法まで仕様として用意されていたことはわかります。

では、なぜログイン画面では、アカウントURIの入力よりもIdPのボタンをよく見かけるのでしょうか。崎村氏は、特にモバイルでの入力の難しさを挙げられていました。

---

> 崎村氏「特にスマートフォンの利用が主流になると、人々はアカウントURIを入力しづらくなる。そのためIdPのアカウント登録ボタンが普及した。また、ボタンを3つ以上置くとUXが落ちるので、IdPのトップ3に集中してしまう、ということだと思います。」
>
> TG40WG「メールアドレスですら、手打ちができるかというと怪しいケースはありますからね。」

---

たしかに、スマートフォンで文字列を入力するよりは、見慣れたボタンを押す方が楽です。ただ、そのボタンをRPが用意することになると、ユーザが選べるOPも、そこに並んでいるものに限られてしまいます。

2-1で挙げた「ログインのUX向上」が、ここではOPの選択肢を狭める事情にもなっている、というのは考えさせられる話でした。大規模なIdPを利用するコスト面の利点もあれば、個人が自分のIdPを持ちたいという考え方もある。そのバランスをどう考えるか、という崎村氏の話には、OpenID Connectの仕様だけを読んでいても気付きにくい、実際の使われ方の難しさがありました。

## 3. まとめ

本テーマ「OpenID Connect Core 1.0が作りたかった世界」は、OpenID Connectがすでに当たり前に使われている時代からアイデンティティの世界に足を踏み込んだ執筆者が、仕様策定当時にどのような問題/課題意識があったのかを知りたい、という思いから生まれました。

崎村氏との対話において最も印象に残ったのは、普段の実務で利用している仕様の一つ一つに、当時の課題を解決したいという具体的な思いがあったことです。今回の対話と仕様書の読み返しを通じて

* ID管理の集約によるパスワード管理負荷の軽減とログインのUX向上
* ユーザ自身が提供するクレームを選び、情報の利用目的や同意内容を管理すること
* 正規化等に起因する実装上の問題を避けるための徹底的な単純化
* ユーザが使いたいOPを指定し、Discovery/DCRを通じてRPと連携すること

の4点について、仕様策定の背景と合わせて考えることができました。

特に、普段はOPの管理画面から手動で行っていたクライアント登録が、崎村氏の話ではユーザが指定したOPと動的に連携するための仕組みとして登場したことは、私にとって新鮮でした。同じ仕様でも、実務で経験してきた使い方だけでは、その仕様が目指していたことまでは分からないのだと感じています。

私と同じように、OpenID Connectが普及した後からこの分野に関わり始めた読者にとって、普段使っている仕様を読み返すきっかけに少しでもなると嬉しいです。