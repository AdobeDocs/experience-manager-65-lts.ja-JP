---
title: Adobe Experience Manager Forms 6.5 LTSのホットフィックス
description: AEM Forms 6.5 LTSのホットフィックスをダウンロードしてインストールする方法について説明します。 AEM 6.5 （LTS以外）については、AEM 6.5 Forms ホットフィックスの記事を参照してください。
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
exl-id: e485100f-3e16-4fd4-a8ce-af771d765dd1
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 3c24f3a201b510aadb216accab6307a3fcefeb2b
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 10%
---
# Adobe Experience Manager Forms 6.5 LTSのホットフィックス{#aem-form-hotfix}

この記事では、既知の問題に対処し、システムの安定性を向上させ、AEM Forms 6.5 LTSの全体的なパフォーマンスを向上させるために実装された重要な修正を紹介します。


この記事は、AEM Forms 6.5 LTSに適用されます。 AEM 6.5 （LTS以外）のデプロイメントについては、[Adobe Experience Manager Forms ホットフィックス &#x200B;](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/release-notes/aem-forms-hotfix)を参照してください。

>[!NOTE]
>
> 次の累積ホットフィックスガイダンスは、AEM Forms 6.5 LTS サービスパック 2 JEE ホットフィックスに適用されます。
>
> ホットフィックスは累積的に設計されており、以前のすべての修正が含まれます。 最新のホットフィックスをリリースに適用すると、最新の問題に対処するだけでなく、以前のすべてのバグ修正と機能強化も組み込まれます。

## AEM Forms 6.5 LTSのホットフィックス {#hotfix-for-aem-forms}

<table>
  <tbody>
  <tr>
    <td><strong>日付</strong></td>
    <td><strong>ホットフィックスのダウンロードリンク（AEM ソフトウェア配布リンク）</strong></td>
    <td><strong>修正された問題</strong></td>
  </tr>
  <tr>
    <td>
      <strong>2026年11月26日</strong><br>
      <em>適用先：</em> AEM Forms 6.5 LTS Service Pack 3 JEE デプロイメント<br>
    </td>
    <td>
      <ul>
        <li><a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp3-hotfix-forms-jee/WebSphere/Linux/ADOBE-AEM-FORMS-JEE-HOTFIX-6.5.LTS.3-LINUX-WEBSPHERE.TAR.GZ">Linux for WebSphere JEE サーバー上のAEM Forms 6.5 LTS SP3のホットフィックス</a></li>
        <li><a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp3-hotfix-forms-jee/WebSphere/Win/ADOBE-AEM-FORMS-JEE-HOTFIX-6.5.LTS.3-WIN-WEBSPHERE.ZIP">Windows for WebSphere JEE サーバー上のAEM Forms 6.5 LTS SP3のホットフィックス</a></li>
        <li><a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp3-hotfix-forms-jee/JBoss/Linux/ADOBE-AEM-FORMS-JEE-HOTFIX-6.5.LTS.3-LINUX-JBOSS.TAR.GZ">JBoss JEE サーバー用Linux上のAEM Forms 6.5 LTS SP3のホットフィックス</a></li>
        <li><a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp3-hotfix-forms-jee/JBoss/Win/ADOBE-AEM-FORMS-JEE-HOTFIX-6.5.LTS.3-WIN-JBOSS.ZIP">Windows for JBoss JEE サーバー上のAEM Forms 6.5 LTS SP3のホットフィックス</a></li>
      </ul>
      <p>SP3 JEE ホットフィックスの前提条件とインストール手順は、エンジニアリングの確認後に追加されます。</p>
    </td>
    <td>
      <ul>
        <li><strong>FORMS-30060:</strong>このホットフィックスは、ネイティブ変換プロセスでクラッシュが発生したことにより、PostScript （.ps）、.eps、および.prn ファイルをPDFに変換する際のPDF Generator エラーを解決します。</li>
        <li><strong>FORMS-25674:</strong>このホットフィックスは、エージェント UIでインタラクティブ通信を開くと、レターの内容ではなく空白ページが表示される問題を解決します。</li>
        <li><strong>FORMS-25563:</strong>このホットフィックスは、インタラクティブ通信の下書き文字が読み込み中にスタックしたままになったり、印刷プレビューを保存または開いた後にスペースが見つからず、不要な「x」文字が表示されたりする問題を解決します。</li>
      </ul>
      <p>この修正プログラムは、複数のセキュリティ脆弱性を修正します。 修正の詳細については、Adobe セキュリティ情報を参照してください。</p>
      <p>該当するAdobe セキュリティ情報へのリンクが使用可能な場合は追加されます。</p>
    </td>
  </tr>
  <tr>
    <td>
      <strong>2026年9月21日</strong><br>
      <em>適用先：</em> AEM Forms 6.5 LTS Service Pack 2 JEE デプロイメント （JBoss、WebLogic、WebSphere）<br>
    </td>
    <td>
    <p><strong>この修正プログラムをインストールするには、次の手順を実行します。</strong></p>
    <p><strong>手順1：パッチのインストール</strong></p>
    <ul>
    <strong>JBoss:</strong>
    <li>Windows - <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/jboss/adobe-aem-forms-jee-hotfix-6.5.LTS.2-win-jboss.zip">Windows for JBoss JEE サーバー上のAEM Forms 6.5 LTS SP2のホットフィックス </a></li>
    <li>Linux - <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/jboss/adobe-aem-forms-jee-hotfix-6.5.LTS.2-linux-jboss.tar.gz">JBoss JEE サーバー向けLinux上のAEM Forms 6.5 LTS SP2のホットフィックス </a></li>
    <strong>WebLogic:</strong>
    <li>Windows - <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/weblogic/adobe-aem-forms-jee-hotfix-6.5.LTS.2-win-weblogic.zip">Weblogic JEE サーバー用Windows上のAEM Forms 6.5 LTS SP2のホットフィックス </a></li>
    <li>Linux - <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/weblogic/adobe-aem-forms-jee-hotfix-6.5.LTS.2-linux-weblogic.tar.gz">Weblogic JEE サーバー向けLinux上のAEM Forms 6.5 LTS SP2のホットフィックス </a></li>
    <strong>WebSphere:</strong>
    <li>Windows - <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/websphere/adobe-aem-forms-jee-hotfix-6.5.LTS.2-win-websphere.zip">Websphere JEE サーバー用Windows上のAEM Forms 6.5 LTS SP2のホットフィックス </a></li>
    <li>Linux - <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/websphere/adobe-aem-forms-jee-hotfix-6.5.LTS.2-linux-websphere.tar.gz">Websphere JEE サーバー向けLinux上のAEM Forms 6.5 LTS SP2のホットフィックス </a></li>
    </ul>
    <p>標準のAEM Forms on JEE パッチインストール手順を使用して、パッチをインストールします。 <!-- TODO: link to the 6.5 LTS JEE patch installation instructions once available --></p>
    <p><strong>手順2：脆弱性修正バンドルのインストール</strong></p>
    <ul>
    <li><a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/hotfix/aem-6-5-lts-sp2-hotfix/SP2LTSBundles_VULN-36670.zip">AEM Forms 6.5 LTS SP2の脆弱性の修正バンドル</a></li>
    </ul>
    <ol>
    <li><code>http://&lt;host&gt;:&lt;port&gt;/lc/system/console/bundles</code>でOSGi コンソールを開きます。</li>
    <li>「<strong> インストール/アップデート </strong>」をクリックします。</li>
    <li><strong>開始バンドル </strong>と<strong> パッケージを更新</strong> チェックボックスをSelectします。</li>
    <li>「<strong> ファイルを選択</strong>」をクリックし、ダウンロードしたバンドルをアップロードします。</li>
    <li>ログが解決し、バンドルが<strong> アクティブ </strong>と表示されるまで待ちます。</li>
    </ol>
    <p><strong>手順3:AEM Forms Workbench インストーラーの更新</strong></p>
    <p>最新のAEM Forms Workbench インストーラーに更新する必要があります。 <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?package=/content/software-distribution/en/details.html/content/dam/aem/public/adobe/packages/cq650/fd/workbench/6-5-0-20260902-1-45/Workbench_DVD.zip">AEM Forms Workbench インストーラー</a>からダウンロードします。</p>
    <p><strong>手順4：クライアントライブラリファイルの更新（開発者）</strong></p>
    <p>このパッチには、SDK クライアントライブラリ <code>adobe-livecycle-client.jar</code>のメジャーアップデートが含まれています（<a href="/help/forms/developing/invoking-aem-forms-using-java.md#including-aem-forms-java-library-files">AEM Forms Java ライブラリファイルを含む</a>を参照）。 プロジェクトでこのJAR ファイルを使用している場合は、ホットフィックスをインストールした後、プロジェクトのクラスパスで<code>adobe-livecycle-client.jar</code>を更新します。 最新バージョンは<code>&lt;AEM_Forms_Installation_dir&gt;\sdk\client-libs\common\adobe-livecycle-client.jar</code>で入手できます。</p>
    <p>このホットフィックスは累積的であるため、最初にService Pack 2をインストールしなくても、AEM Forms 6.5 LTS Service Pack 2以前のService Packに適用できます。</p>
    </td>
    <td>
    <ul>
    <li><b>FORMS-26818</b> Apache Shiroをバージョン 2.1.0に更新した後、JEE上のAEM Formsは、Shiro セキュリティマネージャーの<code>NoClassDefFoundError</code>でブートストラップに失敗します。 このホットフィックスは、正常なブートストラップを復元します。</li>
    <li>JEE上の<b>FORMS-26819</b> AEM Formsが<code>org.owasp.esapi.reference.JavaLogFactory</code>の「クラスが見つかりません」エラーで失敗します。 このホットフィックスは、見つからないクラスを解決します。</li>
    <li><b>FORMS-26584, FORMS-26589</b> AEM Forms 6.5 LTSにアップグレードすると、TaskManager エンドポイントが削除されます。 このホットフィックスは、TaskManager エンドポイントを復元します。</li>
    <li><b>FORMS-26569</b> JEEでは、セキュアなXML ビルダーが原因で、Configuration Manager MergeEars ステップがDOCTYPE宣言エラー（<code>ALC-LCM-010-200</code>）で失敗します。 このホットフィックスを使用すると、MergeEars ステップを完了できます。</li>
    <li><b>FORMS-25063</b> アプリケーションレベルのログがIBM WebSphere Libertyのデプロイメントにありません。 このホットフィックスは、アプリケーションレベルのログ記録を復元します。</li>
    <li><b>FORMS-24892</b> JBossでは、メールが「IMAPProvider not a subtype」で失敗します。 このホットフィックスは、JBossのメール機能を復元します。</li>
    <li><b>FORMS-24692</b> WebSphere Liberty Profile （WLP）で、メールが「SocketをTLSに変換できませんでした」で失敗します。 このホットフィックスは、WLP上のTLS経由でメールを復元します。</li>
    <li><b>FORMS-26688</b> Gibson ライブラリをバージョン 6.0.29665850に更新します。</li>
    <li><b>FORMS-25222</b>は、SAML アサーション検証の機能強化をバックポートします。</li>
    <li><b>FORMS-26733, FORMS-26734</b> Apache Log4jをバージョン 2.25.5に更新しました。</li>
    <li>このホットフィックスには、セキュリティの修正も含まれています。</li>
    </ul>
    <p><strong> ビルド：</strong> AEMForms-6.6.0-0008</p>
    </td>
  </tr>
  <tr>
    <td>
      <strong>2025年9月9日</strong><br>
    <td>
    <ul>
    <li>Windows- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?pack[...]1-hotfix-on-add-on/adobe-aemfd-win-pkg-6.1.176-RHF-002.zip">Windows</a>でのAEM Service Pack 6.5 LTSのホットフィックス 2</li>
    <li>Linux- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?pack[...]hotfix-on-add-on/adobe-aemfd-linux-pkg-6.1.176-RHF-002.zip">Linux上のAEM Service Pack 6.5 LTS用ホットフィックス 2</a></li>
     <li>MacOS- <a href="https://experience.adobe.com/#/downloads/content/software-distribution/en/aem.html?pack[...]1-hotfix-on-add-on/adobe-aemfd-osx-pkg-6.1.176-RHF-002.zip">MacOSのAEM Service Pack 6.5 LTS用ホットフィックス 2</a></li>
    <td>
    <ul>
    <li>サーバーサイド検証（SSV）が有効になっている場合に送信が失敗する可能性がある問題に対処することで、フォーム送信の信頼性を向上させます。問題が発生した場合は、[Adobe Experience Manager Forms サポート ] （https://business.adobe.com/in/support/main.html）にお問い合わせください。
    </li>
    </ul>
    </td>    
  </tr>
    </ul>
    </td>    
  </tr>
  <tbody>
</table>

## OSGi ホットフィックスのダウンロードとインストール {#download-install-hotfix}

この手順は、OSGi ホットフィックスに適用されます。 上記のSP3 JEE ホットフィックスのインストール手順ではありません。

ホットフィックスをダウンロードしてインストールするには、次の手順を実行します。

1. ソフトウェア配布リンクから[ホットフィックス](#hotfix-for-aem-forms)をダウンロードします。
1. ホットフィックスアーカイブファイルを抽出して、Experience Manager パッケージ（.zip）とバンドル（.jar）ファイルを取得できるようにします。
1. [パッケージマネージャー](https://experienceleague.adobe.com/docs/experience-manager-65/content/sites/administering/contentmanagement/package-manager.html?lang=ja#accessing)を通じてパッケージ（.zip）をアップロードしてインストールします。
1. 設定マネージャーのバンドル `https://server:host/system/console/bundles` を開き、バンドル（.jar）をアップロードしてインストールします。 ホットフィックスがインストールされます。
