すばらしい先人の偉大な成果物を利用するだけ。
[https://github.com/walmis/blackmagic-espidf](https://github.com/walmis/blackmagic-espidf)
## 背景・目的
無線でデバッグできる手段が欲しかったねん
## 手段
設計して発注してミスして修正して成功
### コケたところ
* Python2.7でビルドしないといけない
* ESPのtoolchainは最新版でよい
* Python pipで必須関連ツールを引っ張ってくる(参考:あとで書く)
* flex bison gperfがmake menuconfigに必要
* ESP8266のIO15をプルダウンし忘れ
### 参考
* [Standard Setup of Toolchain for Linux](https://docs.espressif.com/projects/esp-idf/en/release-v3.0/get-started/linux-setup.html)