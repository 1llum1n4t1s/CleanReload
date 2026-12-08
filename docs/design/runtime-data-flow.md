# 実行時のデータフローとブラウザ差

## データフロー

### 単一タブのクリーンリロード

1. Actionクリックで対象タブを受け取り、操作開始を示すバッジを1.5秒表示する。削除成功の表示ではない。
2. URLを解析し、内部・危険プロトコルを除外する。
3. 通常のoriginでは `clearCacheData()` にoriginとhostnameを渡す。`file:`とopaque originではキャッシュ削除を省略する。`file:`はoriginの表現がブラウザで異なるため、protocolでも判定する。
4. Service Worker 登録の削除処理が成功または失敗で確定した後（Chrome では CacheStorage も同じAPI呼び出しで削除）、HTTPキャッシュ削除を開始し、完了を待たずにキャッシュバイパスで再読み込みする。削除失敗は警告へ記録して再読み込みを継続する。

### 全タブのクリーンリロード

1. 右クリックメニューから全タブを列挙する。
2. URLを解析できる許可プロトコルのタブを再読み込み対象にし、通常originとhostnameを重複排除する。
3. 重複排除した対象群を単一タブと同じ `clearCacheData()` に渡し、その処理が戻ったら各タブをHTTPキャッシュバイパスで再読み込みする。
4. `file:`タブはキャッシュ削除集合へ入れず、再読み込み対象には残す。

### DNSキャッシュ画面への移動

Chromium 系では Action の右クリックメニューから `chrome://net-internals/#dns` を新しいタブで開く。Brave / Edge でも各ブラウザの内部ページへ解決される。DNS キャッシュの削除は利用者が画面内の `Clear host cache` を押して行い、拡張機能から自動削除はしない。Firefox では内部ページを開く制限があるためメニューを表示しない。

### 全バックグラウンドタブの強制スリープ

1. 右クリックメニューから `active: false` かつ `discarded: false` のタブを列挙する。
2. IDを持つタブへ `tabs.discard()` を並行実行する。
3. タブはタブバーに残り、利用者が次に選択したとき再読み込みされる。個別失敗は警告へ記録し、他のタブを継続する。

各ウィンドウのアクティブタブはブラウザが破棄を許可しないため、この操作の対象外です。

## ブラウザ差の吸収

ランタイムAPIは `browser` があれば優先し、それ以外では `chrome` を使います。キャッシュ削除の差は `clearCacheData(origins, hostnames)` だけに集約します。

- Chromeは `origins` でService Worker、CacheStorage、HTTPキャッシュを対象originへ限定する。
- Firefoxは `origins` を使わず、Service Worker 登録を`hostnames`で限定する。失敗時はService Worker全体削除へフォールバックする。DOM Cache API は browsingData で削除できないため残る。
- Firefoxの `removeCache` は対象を限定できないため、HTTPキャッシュ全体を削除する。
