Welcome to the arduino wiki!

# arduino - 作業記録

## esp32セットアップ

### 開発環境のインストール

#### os
  * windows10 64bitにて実施

#### 参考url
  * https://www.mgo-tec.com/arduino-core-esp32-install

#### 下記のサイトよりarduino ideのインストールを実施
  * https://www.arduino.cc/en/Main/Software

#### esp32 - urat(usb経由)のドライバをインストールする
  * 下記のサイトよりドライバをダウンロードする
    * https://jp.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
  * PCとesp32ボードを接続し、ドライバをインストールする
    * デバイスマネージャー上で、COMとして認識していること

#### Arduino IDEを起動し、以下を設定する
  * メニューバー - ファイル - 環境設定 - 設定 - 追加のボードマネージャーのURLに以下を追加
    * https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
    * ↑は、esp用のgithub - https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.mdに記載
  * メニューバー - ツール - ボード:*** - ボードマネージャーを起動
    * ボードマネジャー上で、"esp32"と検索、インストールを実施
  * メニューバー - ツール - ポートを設定する
    * デバイスドライバで認識したポートを指定する

#### サンプルを実行する
  * ![esp32_000_sample](https://user-images.githubusercontent.com/13715724/69001488-aa5d4a00-0922-11ea-87a1-3c1886324e52.png)
  * マイコンに書き込むを実施
    * 書き込み実施後、ターゲットボードのリセットを押す
  * 通信モニタにて、115200bpsを設定し、確認する
    * ![esp32_001_sample](https://user-images.githubusercontent.com/13715724/69001503-fdcf9800-0922-11ea-8578-197b5cfac650.png)


## esp32 - FreeRTOS関連

### サンプルを動かす - 1

* 下記を選択し、実施
  * ![esp32_002_sample](https://user-images.githubusercontent.com/13715724/69002813-9ec94d80-0939-11ea-8acc-b025b4577484.png) 
  * コードメモ
    * タスク２つ（gpioのHIGH/LOWとアナログのread）
    * setup()で、タスクのcreate。loop()は空。
      * スケジューラの実行はsetup()を抜けたときに実施されるようだ（コード上で明示されてない）
    * FreeRTOS 10.xのソース初めて見た。8/9と違和感なし
    * タスク生成は、xTaskCreatePinnedToCore
      * この引数にcoreを指定できる(マルチコア対応)

### FreeRTOSのソースコード

* 配置場所
  * C:\Users\[user name]\Documents\Arduino\libraries\FreeRTOS
* コードメモ
  * FreeRTOSConfig.h
    * configMAX_PRIORITIES => 4, 低め
  * variantHooks.cpp
    * コードのエントリポイント - void initVariant(void) __attribute__ ((OS_main));
    * ここで、setup()とvTaskStartScheduler()がコールされる
 

## esp32 - micro python関連

### 環境を整える(hello worldまで)

* esp32の接続を確認する
  * デバイスマネージャー経由で、接続（COM?）を確認する
  * 以下は、COM4に接続を例に記載する

* esp用 - micropythonファームをダウンロードする
  * https://micropython.org/download#esp32
  * ↑よりダウンロードする
  * はまりどころ
    *  statble版ではつながらなかった
    * 正確には、rloginで確認すると、エラーっぽいメッセージ（リブート繰り返す）が起こっていた
    * 今回は、esp32-idf3-20191117-v1.11-580-g973f68780.binをダウンロードした

* ホストのセットアップ 
  * 参考サイト:https://wak-tech.com/archives/1008
  * win10を使用
  * anaconda - python3.6で環境をつくる
  * pip経由で、esptoolをインストールする
    * >pip install esptool
  * いったん書かれているファームをeraceする
    * >esptool --port COM4 erase_flash
  * ファームを書き込む
    * >esptool --chip esp32 --port COM4 write_flash -z 0x1000 esp32-idf3-20191117-v1.11-580-g973f68780.bin

* rloginでつなぎ、hello world
  * 以下の接続設定をつくる
    * プロトコル : COM
    * 設定：115200bps(それ以外はデフォルト)
    * TCPポート : COM4
  * 上記の設定で接続
    * >>> print('hello world')
    * hello world






