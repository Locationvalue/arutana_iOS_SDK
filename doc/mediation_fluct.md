# iOS SDK Fluct メディエーション

# はじめに

Arutana の広告がない広告枠では、Fluct の広告を代わりに表示できます（メディエーション）。
本項では、Fluct の広告を表示するためにアプリに追加するもの（Fluct アダプターと FluctSDK）と、その設定を示します。
本項の手順 2 以降には、Arutana SDK の導入手順に追加する作業だけを記載しています。Arutana SDK のほかの手順書で済んでいる場合がある作業には、その旨を書いています。

開発環境に Xcode を使用することを前提とします。

### 対応バージョン

Xcode 26.0.1 以降
iOS 13.0 以降
Arutana SDK 0.1.3 以降
Fluct アダプター 0.0.1
FluctSDK 6.45.1 以降（動作を確認した版: 6.45.1）

### Fluct の広告を表示する条件

次の条件をすべて満たす場合に、Fluct の広告を表示します。

- 広告枠に、Arutana の担当者が Fluct の設定をしている
- Arutana から配信する広告がない
- アプリに Fluct アダプターと FluctSDK が組み込まれている

広告 ID（IDFA）の利用とトラッキングの許可は、Fluct の広告を表示する条件ではありません（後述の「広告 ID と SKAdNetwork の設定（任意）」を御覧ください）。

次の場合は Fluct の広告を表示せず、これまでどおりの通知をします。

- 通信エラー・オフラインなど、Arutana の広告を取得できなかった場合
- 表示回数の上限（フリークエンシーキャップ）に達している場合

### 対応する広告

| 広告 | Fluct の広告 |
|---|---|
| バナー広告 | 320×100 のバナー |
| インタースティシャル広告 | 300×250 のバナーを、Arutana のインタースティシャル（モーダル）の中に表示 |
| 動画広告 | 対象外 |

### 導入の流れ

1\. Arutana SDK を導入します（導入済みの場合は不要）
<br>↓<br>
2\. Fluct アダプターを追加します
<br>↓<br>
3\. FluctSDK を追加します
<br>↓<br>
4\. ビルド設定と App Store の申告を確認します

必ず行う作業は、手順 1〜4 です。広告表示の実装（コード）の変更は不要です。

トラッキングの許可（IDFA）と SKAdNetwork の設定は任意です。アプリの方針に合わせて、後述の「広告 ID と SKAdNetwork の設定（任意）」で選んでください。IDFA を利用しないアプリは、トラッキングの許可を求めないだけでは IDFA の利用を止められない場合があるので、確認してください。

# 1. Arutana SDK を導入する

Fluct の広告は、Arutana のバナー広告・インタースティシャル広告の枠に表示します。Arutana SDK を導入していない場合は、先に次の手順で Arutana SDK を導入し、Arutana の広告を表示できるようにしてください。

- [SDK インストール手順](https://github.com/Locationvalue/arutana_iOS_SDK/blob/main/doc/sdk_install.md)
- [バナー広告導入手順](https://github.com/Locationvalue/arutana_iOS_SDK/blob/main/doc/banner_ad.md)（バナー広告で Fluct を表示する場合）
- [モーダル広告導入手順](https://github.com/Locationvalue/arutana_iOS_SDK/blob/main/doc/modal_ad.md)（インタースティシャル広告で Fluct を表示する場合）

Arutana SDK を導入済みで、Arutana の広告を表示できている場合、この手順は不要です。

# 2. Fluct アダプターを追加する

### ダウンロードする

配布リポジトリの Frameworks から Arutana-fluct-adapter.xcframework.zip をダウンロードしてください。

### プロジェクトに追加する

ダウンロードした ZIP ファイルを解凍し、"Arutana-fluct-adapter.xcframework"をプロジェクトナビゲータの任意の場所にドラッグ&ドロップするか、右クリック > Add Files to ... を選択し、"Copy items if needed"にチェックがついていることを確認して、Finish を押します。

### Embed に Do Not Embed を選択する

Fluct アダプターは静的なライブラリです。Arutana.xcframework とは設定が異なりますので、ご注意ください。

1\. Xcode のプロジェクト設定画面を開いてください
2\. 該当のアプリのターゲットを選択してください
3\. General タブを選択し、Frameworks, Libraries, and Embedded Content までスクロールしてください
4\. Arutana-fluct-adapter.xcframework の Embed に Do Not Embed を選択してください

# 3. FluctSDK を追加する

FluctSDK は、Fluct アダプターには含まれていません。アプリに追加してください。

### CocoaPods を使用する

1\. 次の行をプロジェクトの Podfile に追加します。
pod 'FluctSDK', '>= 6.45.1'
2\. pod install を実行します。

### Swift Package Manager を使用する

1\. Xcode で File > Add Package Dependencies... を開きます。
2\. 次の URL を入力し、FluctSDK を追加します。Dependency Rule は 6.45.1 以降になるよう指定してください。
https://github.com/voyagegroup/FluctSDK-iOS-Swift-Package

Swift Package Manager の場合は、手順 4 の Other Linker Flags の設定が必要です。

詳しくは、Fluct のスタートガイドを御覧ください。
https://voyagegroup.github.io/FluctSDK-Doc/#/fluctsdk-ios/start

# 4. ビルド設定と App Store の申告を確認する

### Other Linker Flags に -ObjC を追加する

Target > Build Settings > Other Linker Flags に `-ObjC` を追加してください。
CocoaPods で FluctSDK を追加した場合は、自動で追加されます。

`-ObjC` がない場合、Arutana SDK が Fluct アダプターを見つけられず、Fluct の広告は表示されません。

### App-Bound Domains を設定しない

App-Bound Domains は設定しないでください（Fluct の指定です）。

### App Store のプライバシーに関する申告

FluctSDK には、プライバシーマニフェスト（PrivacyInfo.xcprivacy）が含まれています。FluctSDK が収集するデータ（端末の ID、広告データ、おおよその位置情報など）が記載されており、Xcode のプライバシーレポート（Organizer でアーカイブを選び、Generate Privacy Report）で確認できます。
App Store Connect のプライバシーに関する申告には、FluctSDK が収集するデータも含めてください。トラッキングの許可を求めるかどうかに関わらず必要です。

# 広告 ID と SKAdNetwork の設定（任意）

本項の設定は任意です。設定しなくても、Fluct の広告は表示されます。

### トラッキングの許可（IDFA）

FluctSDK は、トラッキングの許可を自分では求めません。iOS 14.5 以降では、アプリがトラッキングの許可を求め、ユーザーが許可した場合だけ、FluctSDK は広告 ID（IDFA）を取得できます。

IDFA を利用しない場合は、広告を読み込む前に（アプリの起動時など）次のメソッドを呼び、FluctSDK に IDFA を取得・送信させないようにしてください。

```swift
import FluctSDK

FSSPrivacySettings.setIdfaAllowed(false)
```

- トラッキングの許可を求めないだけでは、IDFA の利用を止められない場合があります。ATT のない iOS 14.4 以前の端末や、アプリがほかの目的でトラッキングの許可を得ている場合は、FluctSDK が IDFA を取得します。
- IDFA を利用しない場合は、ユーザーがトラッキングを許可していない場合と同じ扱いになります。Fluct の広告は表示されますが、配信される広告が減る場合があります。Info.plist の変更は不要です。

IDFA を利用する場合は、Info.plist に NSUserTrackingUsageDescription を設定し、アプリでトラッキングの許可を求めてください。[IDFA を利用した配信実施時の実装方法](https://github.com/Locationvalue/arutana_iOS_SDK/blob/main/doc/idfa.md) に沿って設定済みの場合は不要です。App Store Connect の申告でトラッキングに使うデータを申告し、必要に応じてアプリのプライバシーポリシーや利用者への説明も見直してください。

Fluct の説明は、次のページを御覧ください。
https://voyagegroup.github.io/FluctSDK-Doc/#/fluctsdk-ios/others/ios14

### SKAdNetwork

SKAdNetworkItems は、Apple の広告計測の仕組み（SKAdNetwork）で、広告経由のアプリのインストールを計測するための設定です。広告 ID（IDFA）は使わず、トラッキングの許可も不要です。

Fluct は、Info.plist に Fluct が指定する SKAdNetworkItems を追加することを推奨しています。追加しない場合も Fluct の広告は表示されますが、アプリのインストールを促す広告が配信されにくくなる場合があります。

SKAdNetworkItems の一覧は、Fluct の次のページを御覧ください。
https://voyagegroup.github.io/FluctSDK-Doc/#/fluctsdk-ios/others/skadnetwork

# 広告の表示について

### バナー広告

- Fluct の広告は、Arutana の広告と同じく、`addAdContainerView` で指定した View に収まる最大の大きさに、320:100 の比率を保って拡大・縮小し、上端中央に表示します。View の比率を 320:100 にすると余白なく表示されます。
- 広告の大きさは読み込み時に決まります。画面の回転などで View の大きさが変わった場合は、`loadRequest()` を呼び直してください。
- Fluct は、320×100 の枠にも 320×50 の広告を返すことがあります（Fluct の仕様）。その場合は、広告の領域の上下の中央に表示します。
- `addAdContainerView` で View を指定していない場合は、Fluct の広告を表示しません。
- Fluct SDK 側で広告のローテーションを行うことはありません。ただし、アドネットワークによっては、タグ側の仕様により一定時間ごとに広告が自動で切り替わる場合があります。
- 広告を更新する場合は、Arutana の広告と同じく `loadRequest()` を呼び直してください。

### インタースティシャル広告

- Fluct の 300×250 の広告を、Arutana のインタースティシャルの中に表示します。
- Fluct の広告を表示している間は、「詳細はこちら」ボタンと注意書きを表示しません。
- `rootViewController` の設定と `preload()` / `show()` の呼び出しは、これまでどおりです。

### Delegate の通知

Fluct の広告も、Arutana の広告と同じ Delegate メソッドで通知します。

| 状況 | バナー広告 | インタースティシャル広告 |
|---|---|---|
| Fluct の広告を受信した | arutanaBannerReceiveAd | arutanaInterstitialReceiveAd |
| Fluct の広告もなかった | arutanaBannerFailedToReceiveAd（.arutanaErrorCodeNoAd） | arutanaInterstitialFailedToReceiveAd（.arutanaErrorCodeNoAd） |
| Fluct の広告がタップされた | arutanaBannerDidTapAd | arutanaInterstitialDidTapAd |
| 受信した Fluct の広告が、後から表示できなくなった | arutanaBannerFailedToReceiveAd（.arutanaErrorCodeNoAd） | arutanaInterstitialFailedToReceiveAd（.arutanaErrorCodeNoAd）※ |

Fluct の広告の受信を 5 秒待っても完了しない場合は、Fluct の広告もなかったものとして通知します。

Fluct の広告は、受信を通知した後でも、Fluct 側のエラーで表示できなくなることがあります。その場合は、受信の通知の後に失敗を通知します。バナー広告では枠が空になるので、必要に応じて広告を取り直すか、枠を隠してください。

※ インタースティシャル広告では、まだ表示していない広告だけが対象です。この通知の後に `show()` を呼んでも、その広告は表示されません。表示中の広告で起きた場合は、空のモーダルを残さないようモーダルを閉じ、arutanaInterstitialClose を通知します。

### テストモードについて

Fluct のバナー広告にはテストモードがありません。`setEnableTestMode(true)` を指定しても、Fluct からは通常の広告が返ります。
テストモードを有効にすると、Fluct アダプターの詳細なログを出力します。

# うまく表示されない場合

まず、ログを出力して状況を確認してください。

```swift
// 確認が済んだら削除してください
ArutanaLogger.logLevel = .debug
banner.setEnableTestMode(true) // Fluct アダプターの詳細なログも出力します（インタースティシャル広告も同じメソッドです）
```

| ログ | 原因と対処 |
|---|---|
| `Mediation adapter is not available as banner.` / `Mediation adapter is not available as interstitial.` | Fluct アダプターが見つかりません。Arutana-fluct-adapter.xcframework の追加と、Other Linker Flags の `-ObjC` を確認してください |
| `Mediation failed.` | Fluct の広告を受信できませんでした。Fluct がエラーを返した場合は、直前の `didFailToStoreAd` のログに Fluct のエラー内容が出力されます |
| `Mediation start.` が出ない | Arutana の広告を受信したか、広告枠に Fluct の設定がありません。広告枠の設定は Arutana の担当者にお問い合わせください |
