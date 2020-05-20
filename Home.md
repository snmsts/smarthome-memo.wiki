# 目的
多少コードは書く前提で日本国内からアクセスしやすそうなスマートホーム/ホームオートメーションあたりの情報をまとめる。
雑多なアイデアを書き下すので多分あんまりまとまらない。

# 機器間通信の方法
 
## WIFI
  2.4Ghzのみでチャンネルに制限が有る場合がある。ほぼv6には対応してない模様。
  それっぽくない製品にも偶に搭載されていることがある。
## zigbee
  スマホ等には搭載されて無いので、必ずブリッジ経由でアクセスする。他社の商品同士が稀に繋がることがある模様。あくまで稀なので、基本は製品を揃える。
  zigbee2mqtt(https://www.zigbee2mqtt.io/)を準備すればなんでもつながりそう。技適問題とプログラムレスで設定する方法があるかは今後リサーチ。NodeRed?
## dect
  ホームセキュリティ/電話周りでPanasonicが採用しているといっている通信方式。多分zigbeeより大容量で消費電力多めだと思われる。
## ble
  スマホから直接接続できる。電池駆動ではzigbeeよりは少々不利な印象。
## NAT超え
  よくは調べていないけどスマートスピーカから制御させるドキュメントを見るとインターネットに機器を制御するapiをさらさないといけないらしい。
  zigbeeやbluetoothの場合WANに直接つながらないので宅内にゲートウェイを置いてそこから機器提供会社のサーバと繋がることになる。
  ちょっと気持ち悪いけどその気持ち悪さを受け入れればメーカー製のrest apiで制御できる可能性はある。

# 日本で売っている商品調査
残念ながら一つのブランドで複雑なシナリオを完結できる商品ラインナップはなさそう。

## Ikea
 zigbee
 電球、赤外の人感センサー、ブラインド、zigbeeのリピータとかがある。日本においてhueよりは痒い所に手が届くラインナップな印象
 https://www.ikea.com/jp/ja/cat/smart-lighting-36812/

## tplink kasa
 wifi
 電球とプラグの制御。プラグは電気の使用は検出できない。
 https://www.tp-link.com/jp/home-networking/smart-bulb/
 https://www.tp-link.com/jp/home-networking/smart-plug/

 解析がそこかしこにあるのでソフトウェアからの制御は非常に簡単。kasaはインターネットと繋がなくてもなんとかなるのは良い。
 https://github.com/softScheck/tplink-smartplug/blob/master/tplink-smarthome-commands.txt

## Philipps Hue
 zigbee
 全般的に高い印象。ble版もある?
 https://www2.meethue.com/ja-jp

## switchbot
 bluetooth?
 https://www.switchbot.jp/
 ハブが赤外線リモコンになっている。(複数の部屋に赤外線デバイスがあるのでは？というきがするんだけれど)物理スイッチをハックするのに向いている。
 apiがあるものはある。ないものはない。
 https://chasuke.com/switchbot-raspi/#rtoc-2
## candy house sesame

## +style
 wifi?
 https://plusstyle.jp/shopping/?category=home_interior
 商品開発はしてなさそう。どこのoemだか調べた気がしたんだけど謎。
 e17のwifi電球とかブラインドエンジンは他社には無いかな。（電動ブラインドそのものはikeaにもあるがこれは既存のブラインドにとりつけ)

## kioxia
 wifi
 https://jp.toshiba-memory.com/endproduct/flashair/sdwe/index_j.htm
 flashairはカメラ、ドアホン等イベント発生時にsdに書き込みをする機器にトリガひかせるのに使える。luaでの制御がなかなか。

## candy house sesame
 bluetooth
 https://candyhouse.co/
 スマートロック。ブリッジを用意するとrest apiで開閉できる。qrioはそういう方向ではなさそう。良し悪しあるよね。
