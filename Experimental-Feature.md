M<sup>3</sup>disp では、いくつかの実験的な機能が利用可能です。
これらの機能は予告なく仕様変更・削除される場合があります。

## URLを開く（Open URL...メニュー）
プレイリストのメニューの「Open URL...」から、音楽データのURLを指定して演奏することができます。以下のURLに対応しています。

#### MSXplay.com の共有URL
- URLの例: https://f.msxplay.com/NEQazYgOc0nz

#### Google Drive の共有URL
- 公開URL（リンクを知っている人全員が開けるURL）である必要があります。
- 単一の音楽データまたは、ZIPファイルの共有リンクに対応しています。フォルダへのリンクには対応していません。
- URLの例: https://drive.google.com/file/d/175W_QCnz-YSRICB4KHKKQsPZtBgVRv-I/view?usp=sharing

#### Dropbox の共有URL（リンクを知っている人全員が開けるURL）
- 公開URL（リンクを知っている人全員が開けるURL）である必要があります。
- 単一の音楽データまたは、ZIPファイルの共有リンクに対応しています。フォルダへのリンクには対応していません。 
- URLの例: https://www.dropbox.com/scl/fi/5lx1qyf1rp2qfbo91j5iw/bwv816.zip?rlkey=lhwb4vnf5dztxismoaladi0wj&st=wkkocw8q&dl=0

#### GitHubリポジトリ上のファイルのURL 
- 単一の音楽データまたは、M3UファイルのURLに対応しています。
- 詳しくは「GitHubリポジトリ上のファイルを開く」節を参照してください。

上記以外でもM<sup>3</sup>dispのドメイン(m3.ym2413.com)に対して[CORSアクセスを許可しているサイト](https://developer.mozilla.org/ja/docs/Web/HTTP/CORS)のURLであれば読み込み可能です。しかし、最近はCORSアクセスを禁止しているサイトが多いので、利用可能なサイトはかなり限られます。

#### 注意事項
M<sup>3</sup>dispへの対応は、各社クラウドサービスが動作保証しているものではありません。
各社クラウドサービス側のアップデートやポリシー変更により読み込めなくなる可能性があります。

## GitHubリポジトリ上のファイルを開く
M<sup>3</sup>dispはGitHubリポジトリ上のファイルのURLを開くことが可能です。次の形式のURLに対応しています。

- `https://github.com/{username}/{repo_name}/blob/{branch}/{file}`
- `https://raw.githubusercontent.com/{username}/{repo_name}/{branch}/{file}`

URLのリンク先がM3Uファイルだった場合は、そのM3Uが存在するGitHubリポジトリのディレクトリを検索し、
M3U中に記述されたファイルをすべて読み込みます。

- URLの例) https://github.com/mmlbox/bwv816/blob/main/index.m3u

## 起動時にURLを開く
M<sup>3</sup>disp のURLの後に `?open={URL}` クエリを追加すると、M<sup>3</sup>dispを起動した直後に指定した`{URL}`を開きます。

```
https://m3.ym2413.com?open={URL}
```
指定できるURLは、前述の「URLを開く」機能で開けるものと同じです。

具体例としては、
```
https://m3.ym2413.com?open=https://github.com/mmlbox/bwv816/blob/main/bwv816_1.mgs
```
のようになります。

#### 注意事項
- もし「Open URL...」メニューからは開けるが、`?open={URL}` 指定ではうまく開かない場合、URLを[パーセントエンコーディング](https://ja.wikipedia.org/wiki/%E3%83%91%E3%83%BC%E3%82%BB%E3%83%B3%E3%83%88%E3%82%A8%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0)してください。
- URLへの[データURI](https://developer.mozilla.org/ja/docs/Web/URI/Schemes/data)を指定した場合の動作保証はありません。

## ZIPファイル対応
M<sup>3</sup>dispでZIPファイルを開いた場合、ZIPファイルを解凍してその中のデータを演奏します。
- ZIPファイルの中に、PLSファイルやM3Uファイルがあった場合はそれを参照して曲順が決まります。
- [NEZplugのExtended Playlist形式](https://nezplug.sourceforge.net/in_nez.txt)のPLSファイルの読み込みにも対応しています。


