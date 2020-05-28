Welcome to the M3U8Creator wiki!

# 予備調査
Walkman A30で作成したプレイリストを含むmicroSDカードをWalkman A100に挿しなおしたところ、プレイリストの再生ができた。
プレイリストの形式は[Extended M3U](https://ja.wikipedia.org/wiki/M3U)で、MUSICディレクトリからの相対パスが書かれている。
この仕様のためか、A30では本体ストレージとmicro SDカードの曲を1つのプレイリストにすることができなかった。

Walkman A100では本体上でプレイリストを作成する機能が削除された。
プレイリストによく似たブックマークの作成機能は削除されていない。

Androidで外部SDカードを扱う方法がOSバージョンで異なり、追従が面倒と言われている。

# 想定
1. Walkman A100
1. D&D転送
1. micro SDカード

# 使用法
プレイリストの更新を反映するにはW.ミュージックアプリの設定画面でデータベース更新を押す。

# 結果
8000曲の検索は1秒以内に終了した。高負荷時にグルグルマークが出て3秒待たされることが稀にあった。

平均メモリ使用は20MBで、最大使用量は60MBだった。

# 今後の課題

1. 長押しタップ機能の表示
1. ファイルの存在確認
1. 非推奨要素の置き換え
1. 快速モードでの高速移動

# 出典

- RecyclerView https://qiita.com/YS-BETA/items/f54bed772d502c5c06f0

- MediaStore https://akira-watson.com/android/mediastore.html

- TabLayout https://qiita.com/PiyoMoasa/items/a0282483831b5993da02

- Intent https://developer.android.com/guide/topics/providers/document-provider?hl=ja

# 寿命

1. [DATA要素は将来廃止](https://developer.android.com/reference/android/provider/MediaStore.MediaColumns#DATA)される。 非推奨要素の置き換えは不可能かもしれない。
1. [プレイリストの将来を示唆する更新](https://www.sony.jp/walkman/info2/20200528.html)があった。
1. プレイリスト編集機能がW.ミュージックに追加されたら本アプリは役目を終える。

