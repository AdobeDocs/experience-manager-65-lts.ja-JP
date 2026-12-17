---
title: コンテンツの HTTP/2 配信
description: HTTP/2 によりブラウザーとサーバーの通信がどのように改善され、必要な処理能力を抑えながら情報をより高速に転送できるのかを説明します。
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
role: User, Admin
feature: Publishing,Configuration
solution: Experience Manager, Experience Manager Assets
exl-id: 7576e0e3-b05a-483b-9d38-316ddf0d5816
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
  - id: f59890ff-de81-47d5-9ef8-7ab2dd10c6c3
    internal-label: Authoring and publishing content
subfeature_v2:
  - id: f901afa4-5613-4581-add5-219fa5f03fb5
    internal-label: Publishing
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: d74a0ca06e91959f1df22afe233214d51dd18eb0
workflow-type: tm+mt
source-wordcount: '758'
ht-degree: 53%
---
# コンテンツの HTTP/2 配信 {#http-delivery-of-content}

アドビは、パフォーマンスの向上という全体的な利点をもたらすコンテンツの HTTP/2 配信に対応しました。

>[!NOTE]
>
>この機能を使用するには、Adobe Experience Manager Dynamic Mediaにバンドルされている標準のCDNを使用する必要があります。 この機能では、その他のカスタム CDN はサポートされません。

## HTTP/2 とは {#what-is-http}

HTTP/2は、ブラウザーとサーバーが通信する方法を改善します。 これにより、必要な処理能力を削減しながら、情報の転送を高速化できます。

HTTP/2 とその利点については、次の web サイトで簡潔に説明されています。

[HTTP/2について知っておくべきこと](https://www.engadget.com/2015-02-24-what-you-need-to-know-about-http-2.html)

## コンテンツ配信を HTTP/2 に移行する主なメリット {#what-are-the-key-benefits-of-moving-to-http-for-content-delivery}

パフォーマンスの向上の度合いは大きく異なる場合があります。 web サイトのコード、Dynamic Mediaの使用状況、消費者のデバイス、画面、場所などの要因にもとづいて作成されます。

アドビ独自のテストでは、以下の結果が出ています。

* 画像の場合、応答時間はデバイスとブラウザーに応じて7%～28%改善されました。 最もパフォーマンスが向上したのは iOS デバイスでした。
* 視聴者の場合、読み込み時間のパフォーマンスが最大15%向上しました。

[HTTP/2](https://techdocs.akamai.com/tutorials/docs/introducing-http-2)の概要も参照してください

## HTTP/2 に切り替えるには {#am-i-eligible-to-switch-over-to-http}

HTTP/2 を使用するには、以下の要件を満たしている必要があります。

* リッチメディアリクエストにセキュア HTTPS を使用している。
* アドビ製品にバンドルされたコンテンツ配信ネットワーク（CDN）を Dynamic Media ライセンスの一部として使用します。
* 専用ドメイン（company-h.assetsadobe#.com以外）を使用します。

  既に専用ドメインをお持ちの場合は、Adobe カスタマーサポートを通じてこの機能のライセンス認証をリクエストできます。

  専用ドメインがない場合、アドビは 2018年に HTTP/2 への移行を予定しています。

## Dynamic Media アカウントに対して HTTP/2 を有効にする方法 {#what-is-the-process-for-enabling-http-for-my-dynamic-media-account}

HTTP/2を有効にするためにリクエストを開始します。これは自動的には実行されません。

1. HTTP/2を有効にするには、Adobe カスタマーサポート リクエストを開始します。 詳しくは、[サポートチケットを開く](https://experienceleague.adobe.com/ja?support-solution=General&lang=ja&support-tab=home#support)を参照してください。

   1. サポートリクエストには、以下の情報を記入してください。

      1. 主要連絡先の氏名、メールアドレス、電話番号。
      1. すべてのドメインをHTTP/2に移行します。
      1. リッチメディアリクエストについて、セキュリティで保護された HTTPS を使用していることを確認します。
      1. Adobeを介してCDNを使用していること、およびCDN プロバイダーと直接の関係がないことを確認します。
      1. 専用ドメインを使用していることを確認します。 Dynamic Mediaを使用する場合は、専用ドメインを使用する必要があります。

   1. カスタマーサポートは、リクエストを受信した注文で、HTTP/2顧客待ちリストにあなたを追加します。
   1. アドビでリクエストを処理する準備が整うと、移行についての調整や完了予定日の設定のため、カスタマーサポートから連絡が入ります。
   1. 完了後に通知され、HTTP/2への移行が成功したことを確認できます。

      ブラウザーはこの情報を提供しないので、拡張機能をダウンロードする必要があります。

      Firefox および Chrome では、「HTTP/2 および SPDY インディケーター」という拡張機能があります。 ブラウザーはHTTP/2のみを安全にサポートするため、確認するにはhttpsでURLを呼び出す必要があります。 HTTP/2がサポートされている場合、拡張機能は青いFlash シンボルとヘッダー「X-Firefox-Spdy」:「h2」で示されます。

## HTTP/2への移行はいつ期待できますか？ {#when-can-i-expect-to-be-transitioned-over-to-http}

リクエストは、カスタマーサポートが受け取る順序で処理されます。

>[!NOTE]
>
>HTTP/2への移行にはキャッシュのクリアが含まれるため、大幅な遅延が発生する可能性があります。 そのため、一度に処理できる顧客の移行は数件のみとなります。

## HTTP/2 への切り替えに伴うリスク {#what-are-the-risks-with-moving-to-http}

HTTP/2への移行は、新しいCDN設定への移行を伴うため、CDNのキャッシュをクリアします。

キャッシュが再作成されるまで、キャッシュされていないコンテンツはアドビの元のサーバーに直接アクセスして取得されます。 このため、元のサーバーからリクエストをプルするときに許容できるパフォーマンスが維持されるように、アドビでは一度に少数の顧客の移行を処理するよう計画します。

## URL または Web サイトが HTTP/2 でアクティベートされていることを確認する方法 {#how-can-you-verify-whether-a-url-or-website-is-activated-with-http}

ブラウザーにはこのことが表示されないので、拡張機能をダウンロードする必要があります。

Firefox および Chrome では、「HTTP/2 および SPDY インディケーター」という拡張機能があります。 ブラウザーは HTTP/2 をセキュア接続でのみサポートするので、確認するには https の付いた URL を呼び出す必要があります。 http/2がサポートされている場合、拡張機能は青いFlash シンボルとヘッダー`X-Firefox-Spdy`: `h2`で示されます。
