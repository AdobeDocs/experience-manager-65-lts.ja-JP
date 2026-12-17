---
title: Dynamic Mediaでのホットリンク保護の有効化
description: Dynamic Media でホットリンク保護を有効化する方法について説明します。
contentOwner: Rick Brough
topic-tags: dynamic-media
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
content-type: reference
role: User, Admin
feature: Configuration
solution: Experience Manager, Experience Manager Assets
exl-id: 56eb956e-c6a8-464b-980a-28e0dab0da7c
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: d74a0ca06e91959f1df22afe233214d51dd18eb0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 46%
---
# Dynamic Mediaでのホットリンク保護の設定 {#activating-hotlink-protection-in-dynamic-media}

ホットリンクとは、サードパーティのweb サイトでHTML コードを使用してweb サイトの画像を表示する場合です。 訪問者のブラウザーがサーバーから直接アクセスしているため、画像が要求されるたびに帯域幅が消費されます。 ホットリンク&#x200B;*保護*&#x200B;は、自社 web サイト上の画像、CSS、JavaScript などに他の web サイトが直接リンクできないようにするための方法です。 この設定は、Dynamic Media アカウントでの不要な帯域幅の使用を減らすのに役立ちます。

[Experience Manager カスタマーサポート](https://experienceleague.adobe.com/ja?support-solution=Experience+Manager&lang=ja#support)では、コンテンツ配信ネットワーク（CDN）レベルでリファラーフィルターを設定することができます。これにより、ドメインに許可された web サイトにのみ Dynamic Media コンテンツが提供されるようになります。

>[!NOTE]
>
>この機能を使用するには、Adobe Experience Manager Dynamic Mediaにバンドルされている標準のCDNを使用する必要があります。 この機能では、その他のカスタム CDN はサポートされません。 ホットリンク保護を有効にするには、管理者がAdobe カスタマーサポートチケットを送信して、Dynamic Media アカウントに設定の変更をリクエストする必要があります。 ホットリンク保護を有効にするための追加費用はありません。
