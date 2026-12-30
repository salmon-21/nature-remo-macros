# nature-remo-macros

Nature Remo の「機器拡張マクロ」で使うマクロ集です。

## SwitchBot カーテン3（2台をまとめて動かす）

SwitchBot アプリで2台を1組（両開き）にしてあるときに、2台を同時に動かします。

| ファイル | 動作 | コマンド |
| --- | --- | --- |
| [open.xml](switchbot/curtain3-pair/open.xml) | 開ける | `570F450105FF00` |
| [close.xml](switchbot/curtain3-pair/close.xml) | 閉める | `570F450105FF64` |
| [open-slow.xml](switchbot/curtain3-pair/open-slow.xml) | ゆっくり開ける（カーテン3のみ・未検証） | `570F4501050100` |
| [close-slow.xml](switchbot/curtain3-pair/close-slow.xml) | ゆっくり閉める（カーテン3のみ・未検証） | `570F4501050164` |
| [stop.xml](switchbot/curtain3-pair/stop.xml) | 止める | `570F450100FF` |

## 参考

- 1台用マクロ: [handlename/nature-home-device-extension-macros](https://github.com/handlename/nature-home-device-extension-macros)
- 仕様: [SwitchBot Curtain 3 BLE API](https://github.com/OpenWonderLabs/SwitchBotAPI-BLE/blob/latest/devicetypes/curtain3.md)
- コマンドの値: [pySwitchbot](https://github.com/sblibs/pySwitchbot/blob/master/switchbot/devices/curtain.py)
