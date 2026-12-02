# Stick Player

<img src="images/stickplayer-icon.png" alt="Stick Player icon" width="160">

Fire TV（Fire OS）向けの動画プレーヤーです。
[VLC for Android](https://code.videolan.org/videolan/vlc-android) 3.7.2 をもとにした**非公式の改造版**です。

> **ご注意**
> Stick Player は VideoLAN とは関係がなく、VideoLAN が承認・支援しているものではありません。
> VLC、VLC media player、VideoLAN およびコーンのロゴは VideoLAN の商標です。
> 不具合や要望は VideoLAN ではなく、このリポジトリの [Issues](https://github.com/Posn973/StickPlayer/issues) にお願いします。

---

## ダウンロード

[Releases](https://github.com/Posn973/StickPlayer/releases) から、最新版の `StickPlayer-<版>-armeabi-v7a.apk` をダウンロードしてください。

- 1.0.2 以降は、アプリが起動時に最新版を確認してお知らせします（下の「自動更新」）。
- 1.0.1 以前を使っている場合は、1.0.2 を手動でインストールしてください。

---

## 主な機能（VLC for Android からの変更点）

### 再生
- **AV1 のハードウェア再生**：VLC 3 系では AV1 がソフトウェアデコードになり、Fire TV Stick ではカクつくことがありました。Android のハードウェアデコーダー（MediaCodec）で再生するようにしました。
- **先読みプール（通信速度に合わせた自動調整）**：ネットワーク（SMB など）の動画を、最大 128MB まで先に読んでおきます。通信速度と動画のビットレートを測りながら、先読みの量を自動で増やしたり減らしたりします（60 秒分以上）。走行中の車からのモバイル回線＋VPN でも、止まらずに再生できることを確かめています。
- **ハードウェアデコードでもネットワークキャッシュ値が効くように**：元の VLC では、ハードウェアデコードのときは 1.5 秒に固定されていました。
- **「プレイリストの解析をしない」設定**：ローカルのプレイリストを開いたとき、全項目の解析を待たずにすぐ再生を始められます。
  （設定 → インターフェース → ビデオ。初期値はオフ）

### フォルダー画面の並び替え
並び替えメニューを、向きごとに分けた項目にしました。今の並び替えには ✓ が付きます。

| 項目 |
|---|
| 名前（A→Z） / 名前（Z→A） |
| ファイルサイズ（大きい順） / ファイルサイズ（小さい順） |
| 更新日（新しい順） / 更新日（古い順） |
| ランダム |

- 数千件のフォルダーでも、並び替えはすぐに反映され、先頭の項目にフォーカスします。
- ランダムの並び順は、次に「ランダム」を押すまで変わりません（再生から戻っても同じ順番です）。
- 一覧の各ファイルに、サイズと更新日を表示します（例：`1.24 GB · 1:23:45 · 2026/11/03`）。
- **SMB（NAS）上のファイル**も、サイズと更新日で並べ替えられます。

### 自動更新（1.0.2 から）
- 起動して数秒後に、このリポジトリの最新リリースを確認します。最新版があれば「最新版があります（今すぐ更新／後で更新）」と表示します。
- 「今すぐ更新」を選ぶと、ダウンロードしてハッシュ（SHA-256）を確かめてから、Android のインストール画面を開きます。
- 手動で確認するときは、設定 → **Stick Player → 最新版の確認** を押します。
- 再生中は表示せず、一覧の画面に戻ったときに表示します。
- 初めて更新するときだけ、インストールの許可が必要です：
  Fire TV の **設定 → マイFire TV → 開発者オプション → 不明なアプリのインストール → Stick Player をオン**

### 診断ログ（1.0.2 から）
設定 → 詳細設定 → **先読みの診断ログを保存** をオンにすると、再生ごとに `Download/StickPlayer` フォルダにログファイルを作ります（新しい 20 件を残します）。
- `prefetch_…txt`：先読み（通信）の様子。5 秒ごとの貯まり・回線速度・動画のビットレート、停止の開始と再開
- `player_…txt`：再生の様子。5 秒ごとの表示コマ数・捨てたコマ数、映像だけ止まった時の記録

Download に書けない機種では、アプリ専用フォルダに保存されます。そのときは、詳細設定の **診断ログを Download に書き出す** でコピーできます。

### そのほか
- アプリ名・アイコン・パッケージ名を変更しました（VLC と共存できます）。
- フィードバック／クラッシュレポートの送信（VideoLAN 宛て）と、VideoLAN への寄付の案内を無効にしました。

---

## おすすめの設定

| 設定（設定 → 詳細設定） | おすすめ | 説明 |
|---|---|---|
| ネットワークキャッシュ値 | 0（初期値）または 2000 | 再生開始・早送りのときに待つ時間です。途切れへの備えは先読みプールが受け持つので、大きくする必要はありません。60000 のように大きくすると、再生開始と早送りのたびに長く待ちます |
| 先読みプールの上限（MB） | 128（初期値） | 0 にすると、元の VLC と同じ動きになります |
| 先読みの診断ログを保存 | オフ（初期値） | 調子を調べたいときだけオンにします |

---

## 対応機種

- Fire OS の Fire TV（例：Fire TV Stick 4K Max 第2世代）で動作を確認しています。
- Vega OS の端末（Fire TV Stick 4K Select、2026年の Fire TV Stick HD など）では動きません。

---

## このリポジトリの内容

```
patches/
  vlc/   VLC 本体（libvlcjni/vlc）に当てるパッチ
  app/   アプリ（vlc-android）に当てるパッチ
images/  アイコン画像
```

元のソースコードは含んでいません。VLC for Android 3.7.2 のソースに、ここのパッチを番号順に当てて使います。

### パッチの一覧

| VLC 本体 | 内容 |
|---|---|
| 01-av1-mediacodec | AV1 をハードウェアデコーダー（MediaCodec）で再生 |
| 02-smb-size-vlc | SMB のファイルサイズを取得 |
| 03-smb-mtime-vlc | SMB の更新日を取得 |
| 04-adaptive-prefetch-pool | 先読みプールの自動調整と、先読みの診断ログ（modules/stream_filter/prefetch.c） |

| アプリ | 内容 |
|---|---|
| 01〜04 | ランダム並び替えと、並び替え後のフォーカス |
| 05〜08 | ファイルサイズ・更新日での並び替えと表示（SMB 対応） |
| 09 | 「プレイリストの解析をしない」設定 |
| 10〜15 | Stick Player の名前・アイコン・リンク、VideoLAN 宛ての送信の無効化 |
| 16-hw-network-caching | ハードウェアデコードでもネットワークキャッシュ値を使う |
| 17-adaptive-prefetch-app | 先読みプールと診断ログの設定、再生ログ（映像のコマ数） |
| 18-release-local-libvlc | 公開用ビルド（release／signedRelease）でも、パッチを当てた VLC 本体を使う |
| 19-stickplayer-update | Stick Player の版番号と自動更新 |

> **18 について**：元の vlc-android は、release／signedRelease のビルドで VLC 本体に Maven の公式版（libvlc-all）を使います。そのままでは VLC 本体のパッチ（AV1 など）が apk に入らないため、18 で手元の libvlcjni を使うようにしています。

---

## ビルド方法

WSL2（Ubuntu）などの Linux 環境で行います。

### 1. 必要なもの
- JDK 17、Android SDK、Android NDK 21.4.7075529（32bit / armeabi-v7a 用）
- ビルド用ツール：
  ```
  sudo apt install -y automake ant autopoint cmake build-essential libtool-bin patch pkg-config \
    protobuf-compiler ragel subversion unzip git openjdk-17-jdk flex python3 python3-venv wget \
    gettext meson ninja-build nasm gperf bison zip xsltproc
  ```
- 環境変数 `ANDROID_SDK`（= `ANDROID_HOME`）と `ANDROID_NDK`
- `git config --global user.name` / `user.email`（ビルド中のパッチ適用に必要）

### 2. ソースの取得
```
git clone https://code.videolan.org/videolan/vlc-android.git
cd vlc-android
git checkout -b stickplayer 3.7.2
buildsystem/compile.sh -a armeabi-v7a     # 1回目：VLC 本体のソースが自動で取得されます
```

### 3. パッチを当てる
VLC 本体（`vlc-android/libvlcjni/vlc` で実行）：
```
for p in /path/to/patches/vlc/*.patch; do patch -p1 < "$p"; done
```

アプリ（`vlc-android` で実行）：
```
for p in /path/to/patches/app/*.patch; do git apply "$p"; done
```

### 4. ビルドとインストール
```
buildsystem/compile.sh -a armeabi-v7a --signrelease
adb connect <Fire TV の IP アドレス>:5555
adb install StickPlayer-<版>-armeabi-v7a.apk
```

- `--signrelease` のビルドには、署名用の鍵の設定（`gradle.properties` の `keyStoreFile`・`storealias`、環境変数 `PASSWORD_KEYSTORE`）が必要です。くわしくは `application/app/build.gradle` の `signingConfigs` を見てください。
- apk は `application/app/build/outputs/apk/` の下にできます。
- 自分で署名した apk は、このリポジトリの apk とは署名が違うため、上書きインストールや自動更新はできません。

---

## 更新履歴

- **1.0.2**（2026-12-02）：先読みプールの自動調整、診断ログ、自動更新、版番号。公開用ビルドに VLC 本体のパッチが入っていなかった問題を修正
- **1.0.1**：ハードウェアデコードでもネットワークキャッシュ値が効くように
- **1.0.0**：最初の公開

---

## ライセンス

- Stick Player は VLC for Android の改造版で、**GNU General Public License v2.0（またはそれ以降）** で配布します。
- 各パッチは、変更する元のファイルと同じライセンス（GPL または LGPL）に従います。
  VLC 本体（libVLC）は LGPL v2.1 以降です。
- 元のソフトウェアの著作権は VideoLAN と VLC の著作者にあります。

## 謝辞

[VideoLAN](https://www.videolan.org/) と VLC for Android の開発者のみなさんに感謝します。
