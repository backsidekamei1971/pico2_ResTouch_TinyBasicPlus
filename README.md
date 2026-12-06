<img width="1052" height="617" alt="IMG_9453" src="https://github.com/user-attachments/assets/3e7240ea-1992-4768-8879-96977a1bca1f" />
【まず最初に】【Pico2】でないと動かない<br>
まずBootボタンを【押しながらUSB差し込む】<br>
【Pico2】が新品の場合はuf2接続でプログラム書込み<br>
新品でない場合も【Bootボタンを押しながらUSB差し込む】その後にプログラム書込み<br>

オリジナルのKodera2t TinyBasicPlus これ↓から10行くらい変更する<br>
https://github.com/kodera2t/tinyBASIC_OLED/blob/master/ATMega328P%2BColorLCD/Ada_ATMega328_LCD.ino　<br>
前準備<br>
まず先に【TFT_eSPI by Bodmer】と言うライブラリをインストールする<br>
<img width="2027" height="1266" alt="IMG_9450" src="https://github.com/user-attachments/assets/f236e3c0-5fc9-48d6-b2cb-3b55e02518c0" />
その後に【部分的に書き換える勇気】大抵の人はここでつまづく
<img width="1998" height="1318" alt="IMG_9408" src="https://github.com/user-attachments/assets/e4af10cc-9ee6-49b1-a00b-6440d18bb0e1" />
# pico2_ResTouch_TinyBasicPlus
