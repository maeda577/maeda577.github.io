---
layout: post
title: Surface Pro Xの時計ズレ(RTC)はUEFI Shellから直せる
date: 2026-12-14 23:58 +0900
---
Surface Pro Xを起動するたびに時計がずれてましたが何とかなりました

## 環境

* 端末: Surface Pro X
    * CPUはMicrosoft SQ2なのでいわゆるArmモデル
* OS: Windows11 Home

## 事象

* PCを起動するたび、時刻が現在の4日後ぐらいになる
    * 100%起きるわけではなく、シャットダウンして翌日に起動するとよく起きる。再起動だと起きない
* NTP同期すれば一時的に正しい時刻になるが、シャットダウンでまたずれる。起動するたびにNTP同期するのがとても面倒
* UEFI設定画面で時計を直せばいい気がするが、Surface Pro XのUEFI設定画面には時計を直す機能が無い
* 他にも起きている人がいそう
    * [Surface Pro X every reboot incorrect time (system clock) : r/Surface](https://www.reddit.com/r/Surface/comments/1detkxl/surface_pro_x_every_reboot_incorrect_time_system/)
    * [Surface Pro X の日付と時間 - Microsoft Q&A](https://learn.microsoft.com/ja-jp/answers/questions/2317190/surface-pro-x)

という内容をAIに打ち込んでいたら「UEFI Shellから直せ」と言われた。知見だ

## RTC修正手順

意外とハマりポイントがある

1. UEFI ShellのUSBメモリを作る
1. UEFIの設定を変える
1. 電源長押しでシャットダウンしてからUEFI Shellを起動し、日時を設定する

### UEFI ShellのUSBメモリを作る

Surface Pro XにはUEFI Shellが内蔵されていないため、別途USBメモリで準備する必要がある。Rufusで作れるので楽

1. [Rufus](https://rufus.ie/) をダウンロードする
1. **USBメモリ・USBストレージをすべて外し、** 消してもいいUSBメモリだけ接続する
    * かつて指定をミスってデータを吹き飛ばしかけたため(戒め)
1. Rufusの「ブートの種類」の右の「選択」ボタンのドロップダウンを開き「ダウンロード」に切り替えてから押す。ダイアログは以下の通り
    * バージョン: UEFI Shell 2.2
    * リリース: 26H2 (たぶんなんでもいい)
    * エディション: Release
    * 言語: English
    * アーキテクチャ: デフォルトで全部入りになっているのでそのまま
1. ISOがダウンロードされるため、それをUSBメモリに書き込む
    * [実際はここからダウンロードしているだけのよう](https://github.com/pbatard/UEFI-Shell/releases)
    * pbatardはRufusの開発者

### UEFIの設定を変える

* [Surface UEFI の使用方法 \| Microsoft Support](https://support.microsoft.com/ja-jp/surface/drivers-firmware/how-to-use-surface-uefi)
    * ここに載っているスクショだと時刻設定がある。これがあるならUEFI Shellは不要なはず

1. 一旦シャットダウンする
1. 本体の「音量を上げる」ボタンを押しながら電源を入れる。音量ボタンはUEFI画面が出るまで押し続ける
    * [Security]->[Secure Boot]を無効化
    * [Boot configuration]->[Configure boot device order]で[USB Storage]を有効化
    * [Boot configuration]->[Advanced options]->[Enable Boot from USB devices]を有効化

### UEFI Shellを起動し、日時を設定する

* [USB デバイスから Surface を起動する \| Microsoft Support](https://support.microsoft.com/ja-jp/surface/drivers-firmware/boot-surface-from-a-usb-device)
* [UEFI Shell Specification](https://uefi.org/sites/default/files/resources/UEFI_Shell_2_2.pdf)

1. Rufusで作ったUSBメモリをつなぐ
1. 再度UEFI設定画面を開き、電源ボタン長押しで電源を切る
    * 公式ドキュメント  には書いてないが、普通にシャットダウンや再起動しただけではUSBメモリからのブートに失敗した
    * とはいえ、おまじない程度ではある
1. 本体の「音量を下げる」ボタンを押しながら電源を入れる。音量ボタンはUEFI Shellが出るまで押し続ける
1. 以下の通り操作する
    ``` shell
    # 日付の設定はdateコマンド。一旦ヘルプを出してみる
    date -?
    # オプション無しだと現在の日付が出る
    date
    # mm/dd/yyyyのフォーマットで日付を設定する
    date 12/13/2026
    # 時刻はtimeコマンド。操作は同じ感じ
    # タイムゾーンも設定できるようだが、デフォルトのUTCのまま日本時間で設定する
    time -?
    time
    time 18:10:00
    ```
1. 一度シャットダウンした後、もう一回UEFI Shellを起動し現在時刻を取得してみる
    * dateコマンド、timeコマンドを叩いてみるだけ

### 後片付け

1. UEFI設定画面で[Secure Boot]を有効に戻す
