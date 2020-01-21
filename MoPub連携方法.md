# 基本情報
MoPub経由でGunosy Ad Networkを配信する手順です。
MoPubのアカウントを取得している必要があります。

# 対応フォーマット
Nativeに対応しています。

# 組み込み手順

1. MoPubの管理画面にて設定を行います。
1. GunosyAdsSDKのライブラリを組み込みます
1. MoPubのライブラリを導入します
1. MoPubの広告表示実装を行います。

## 管理画面設定

MoPubの管理画面の設定を行います。
1. Appsタブからアプリの設定を行い、広告枠ごとにAd Unitを生成してください。
1. NetworkタブからNew Networkを選択し、Custom SDK networkを作成してください。
1. NetworkのCustomEventClassは`com.mopub.nativeads.GunosyNative`を設定し、CustomEventClassDataには`{"media_id":"","frame_id":""}`を設定してください。
　具体的な`media_id`と`frame_id`は弊社にお問い合せください。
1. Segmentsタブから設定したAdUnitをEnableにしたら設定完了です。

## Gradleでの導入手順
build.gradleに以下を追加してください。
```gradle
repositories {
    maven { url "https://gunosy.github.io/GunosyAdNetworkSDK-Android/maven" }
}
dependencies {
    implementation ('com.gunosy.android.ad.sdk:gunosy-ads-sdk:x.x.x' )
    api  ('com.gunosy.android.ad.sdk:gunosy-ads-sdk-adapter:x.x.x' )
}
```

## 手動で組み込む手順

1. libs ディレクトリを作成します。
1. gunosy-ads-sdk-x.x.x.aar をプロジェクトの libs ディレクトリに追加します。
1. gunosy-ads-sdk-adapter-x.x.x.aar をプロジェクトの libs ディレクトリに追加します。
1. プロジェクトのアプリケーションモジュール(app)にあるbuild.gradleのdependenciesに下記を追加します。
```gradle
implementation fileTree(include: ['gunosy-ads-sdk-x.x.x.aar'], dir: 'libs')
api fileTree(include: ['gunosy-ads-sdk-adapter-x.x.x.aar'], dir: 'libs')
```

## MoPubライブラリの組み込み
1. [Getting Started](https://developers.mopub.com/docs/android/getting-started/)を参考にMoPubライブラリを導入してください。
1. [Initialize the MoPub SDK for Android](https://developers.mopub.com/publishers/android/initialize/)を参考にMoPubライブラリの初期化を実装してください。
1. [Native Ads Integration](https://developers.mopub.com/docs/android/native/)を参考にMoPubの広告を表示する実装してください。  
その際、localExtraの `MEDIA_USER_ID` をキーにした「メディアにおけるユーザー識別子」をセットしてAdの描画をするようにお願いします。
```java
MoPubNative moPubNative = new MoPubNative(this, MY_AD_UNIT_ID, listener);
Map<String, Object> extras = new HashMap<>();
extras.put(GunosyNative.MEDIA_USER_ID,"メディアにおけるユーザー識別子");
moPubNative.setLocalExtras(extras);
```

### example

InitializeにおけるGunosyのみを導入する際のexampleは以下です。
```java
SdkConfiguration sdkConfiguration = new SdkConfiguration.Builder(MY_AD_UNIT_ID)
                .withAdditionalNetwork(GunosyAdapterConfiguration.class.getName())
                .withLogLevel(MoPubLog.LogLevel.INFO)
                .build();
MoPub.initializeSdk(this, sdkConfiguration, new SdkInitializationListener() {
        @Override
        public void onInitializationFinished() {}
});
```

# 導通確認について
テスト時は必ず弊社へ連絡し、テスト対象のメディア識別子(media ID)およびフレーム識別子(frame ID)をお伝え下さい。
その後、以下の手順を行い、実施時刻と結果を弊社にご連絡お願いします。

1. 対象アプリを起動
2. 各枠の広告を表示する
3. 広告をタップする
4. 対象アプリを終了し、バックグラウンドからも停止します
5. その後、アプリを再度起動する
