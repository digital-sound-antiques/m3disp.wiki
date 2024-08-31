M<sup>3</sup>disp では、いくつかの実験的な機能が利用可能です。
これらの機能は予告なく削除される場合があります。

## URLを開く機能（Open URL...メニュー）
プレイリストのメニューの「Open URL...」から、音楽データのURLを指定して演奏することができます。
以下のURLに対応しています。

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

#### その他
上記以外でも m3.ym2413.com に対して[CORSアクセスを許可しているサイト](https://developer.mozilla.org/ja/docs/Web/HTTP/CORS)のURLであれば
読み込み可能です（ただし、最近はCORSアクセスを禁止しているサイトが多いです）。

なお、各社クラウドのURLは、各社クラウドサービスが動作保証しているものではありません。
各社クラウドサービス側のアップデートやポリシー変更により読み込めなくなる可能性があります。

## URLを直接開いてM<sup>3</sup>dispを起動する
M<sup>3</sup>disp のURLの直後に以下のように `?open={URL}` クエリを追加すると、M<sup>3</sup>dispの起動直後に指定した`{URL}`を開きます。
```
https://m3.ym2413.com?open={URL}
```
具体例としては、
```
https://m3.ym2413.com?open=https://github.com/mmlbox/bwv816/blob/main/bwv816_1.mgs
```
のようになります。

#### 注意事項
- `{URL}`部分に与えるURLが正しくM<sup>3</sup>dispで開けるかどうかは、前述のOpen URL...機能で確認してください。
- もしOpen URL...メニューからは開けるが、`?open=<URL>` だとうまく開かない場合、[パーセントエンコーディング](https://ja.wikipedia.org/wiki/%E3%83%91%E3%83%BC%E3%82%BB%E3%83%B3%E3%83%88%E3%82%A8%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0)したURLを指定すると解決する場合があります。

## ZIPファイル対応
M<sup>3</sup>dispでZIPファイルを開いた場合、ZIPファイルを解凍してその中のデータを演奏します。
- ZIPファイルの中に、PLSファイルやM3Uファイルがあった場合はそれを参照して曲順が決まります。
- [NEZplugのExtended Playlist形式](https://nezplug.sourceforge.net/in_nez.txt)のPLSファイルの読み込みにも対応しています。

## GitHubリポジトリ上のファイルを開く
M<sup>3</sup>dispはGitHubリポジトリ上のファイルのURLを開くことが可能です。次の形式のURLに対応しています。

- `https://github.com/{username}/{repo_name}/blob/{branch}/{file}`
- `https://raw.githubusercontent.com/{username}/{repo_name}/{branch}/{file}`

URLのリンク先がM3Uファイルだった場合は、そのM3Uが存在するGitHubリポジトリのディレクトリを検索し、
M3U中に記述されたファイルをすべて読み込みます。

- URLの例) https://github.com/mmlbox/bwv816/blob/main/index.m3u



