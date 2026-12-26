---
layout: default
title: Quantum Software Project - 第10回量子ソフトウェアハンズオン(産学協働ゼミ)
---

### 【2026年11月10日開催】
## 第10回量子ソフトウェアハンズオン(産学協働ゼミ)

### 開催趣旨

テーマ: 「Quapp.cloud」を用いた量子プログラミング演習（① シミュレータ編）

Quapp社は、Web上から利用できる量子・HPCハイブリッドプラットフォームQuapp.cloudを提供しています。
Quapp.cloudでは、現在、Rigetti、OQC、Qudora、Quandelaの量子コンピュータが利用可能です。
また、Quapp HPCは複数のGPUで構成されたクラスタシステムで、スーパーコンピュータとして利用できるほか、量子-古典ハイブリッドアルゴリズムを実行することもできます。
Quapp.cloudでは、さまざまな量子アルゴリズムのサンプルプログラムが用意されています。

近年、さまざまな量子コンピュータの実機がクラウドサービス上で提供され、一般のユーザーでも簡単に利用できるようになりました。
一方で、量子ハードウェアごとに使用するSDKが異なるため、同じ処理を行う場合でも異なるコードを書く必要があります。

全3回のハンズオンでは、Quapp.cloudを使って、量子半加算器を異なる量子ハードウェア上で実装し、各量子ハードウェアの特徴やプログラミングの違いを体験していただきます。

初回である今回の講義では、まず、量子コンピュータの誕生から現在までのあゆみを紹介します。
次に、Quapp HPC上で量子シミュレータ（Quappシミュレータ）を実行し、Quapp.cloudの基本的な使い方を学びます。
題材として、コンピュータの基本的な論理回路である半加算器を紹介します。その上で、この加算処理を可逆な量子ゲートで実現する量子半加算器について学び、量子シミュレータ上でその実装に取り組みます。

この量子半加算器を共通の題材として、第2回と第3回では、それぞれ異なる量子ハードウェアとSDKを用いて実装します。
第2回と第3回の実施予定日と概要は、以下のとおりです。詳細が決まり次第、Webページへのリンクを追加します。
* ② [AQT編](https://qsw.phys.s.u-tokyo.ac.jp/handson202702) (2027年2月1日)
* ③ Quandela編 (日程調整中)

それぞれの内容は独立しているため、任意の回にご参加いただけます。
初回を受講いただくことで、第2回以降の内容もよりスムーズにご理解いただけます。
初回に参加できない方にも事前にご参照いただけるよう、初回の講義資料を公開する予定です。


### 開催要項

* 日時: 2026年11月10日(火) 13:30-16:30

* 場所: [東京大学本郷キャンパス](https://www.u-tokyo.ac.jp/ja/about/campus-guide/map01_02.html) [理学部1号館](https://www.u-tokyo.ac.jp/campusmap/cam01_06_01_j.html) 3階 337A講義室
  * 対面のみの開催で、オンライン配信は致しません。
* 定員: 30名程度 (事前の参加申し込みが必要です)
* 対象: 量子コンピュータのコーディング方法に興味のある方
  * 東京大学の学部・大学院学生・博士研究員 / 量子ソフトウェア寄付講座の[協賛・協力企業](https://qsw.phys.s.u-tokyo.ac.jp/sponsor)を優先
  * 今回のハンズオンで実施する演習内容を開催一週間前を目途に公開する予定です。
* 参加費用: 無料
  * 演習は[Quapp.cloud](https://quapp.cloud/ja)上で行います。参加登録の際に、アカウントの申請をお願いいたします。（アカウント登録ページは[こちら](https://functions.quapp.cloud/sign-up)）

### 参加申込

* 参加申し込み締切: 2026年11月6日(金)

* [参加申込フォーム](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=--J4Pt7rWUSCgI2D3HOPeurcJidMxmpMoTx_N1wh46tUOVBMTlRZNFlMV0wwWE5ZUVRHOENJTks0UC4u)よりお申し込みください。


### 講師

* ファン・トゥアン・タイ（Quapp株式会社CEO）
* 木村　吉孝（Quapp株式会社事業開発）

### 講演者

**Mike Piech（Rigetti Computing）**

![Mike Piech氏の写真](https://media.licdn.com/dms/image/v2/D4D03AQH3lOwTpUqc1g/profile-displayphoto-shrink_200_200/profile-displayphoto-shrink_200_200/0/1667518653998?e=2147483647&v=beta&t=IFy7qmvUXZTpJgPbBFCRYhQuN01HrSk5NvuKbAehBu0)

Rigetti Computingの事業開発担当副社長。Red Hat、Oracle、BEAなどでエンタープライズ向けソフトウェアの製品開発チームを率いた経験を持つ。現在は、量子コンピュータの実用化と社会実装の推進に取り組んでいる。

### 講習資料

* [講習資料](https://github.com/utokyo-qsw/joint-seminar/blob/main/202611/README.md)

### プログラム

<table>
  <tbody>
    <tr>
      <td>13:30-13:40</td>
      <td>はじめに</td>
    </tr>
    <tr>
      <td>13:40-14:20</td>
      <td>
        講義：量子コンピューティングの基礎
        <ul>
          <li>量子ビットと重ね合わせの概念</li>
          <li>ブロッホ球の可視化</li>
          <li>エンタングルメントの生成</li>
          <li>Quapp操作紹介</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>14:20-14:30</td>
      <td>休憩</td>
    </tr>
    <tr>
      <td>14:30-15:00</td>
      <td>Rigetti Computing, Mike Piech氏による特別講演</td>
    </tr>
    <tr>
      <td>15:00-16:00</td>
      <td>
        実習：Quappを用いた量子プログラミング
        <ul>
          <li>Quappのファンクション作成機能およびジョブ作成機能の概要説明と操作練習</li>
          <li>古典回路から可逆量子ゲートへのマッピング</li>
          <li>Quapp 上での「01+01」（量子半加算器）のプログラミング実装と検証</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>16:00-16:20</td>
      <td>質疑応答<br>
      量子コンピュータのビジネス活用に関する情報共有</td>
    </tr>
    <tr>
      <td>16:20-16:30</td>
      <td>まとめ</td>
    </tr>
  </tbody>
</table>

### 主催

* [東京大学大学院理学系研究科「量子ソフトウェア」寄付講座](https://qsw.phys.s.u-tokyo.ac.jp)

### 共催

* [COI-NEXT「量子ソフトウェアとHPC・シミュレーション技術の共創によるサスティナブルAI研究拠点」](https://sqai.jp)

### 協力

* [東京大学大学院理学系研究科 知の物理学研究センター](https://www.phys.s.u-tokyo.ac.jp/lp/ipi/)

### お問い合わせ

* [ipi_admin@phys.s.u-tokyo.ac.jp](mailto:ipi_admin@phys.s.u-tokyo.ac.jp)
