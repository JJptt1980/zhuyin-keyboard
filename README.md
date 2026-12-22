# 注音鍵盤

安卓手機的注音鍵盤。注音、數字、標點都在同一頁；不想打字就用講的，中文夾英文也聽得懂。

免費、沒有廣告、不用註冊，你打的字只留在自己的手機。

- 介紹頁：https://jjptt1980.github.io/zhuyin-keyboard/landing/
- 下載：[最新版](https://github.com/JJptt1980/zhuyin-keyboard/releases/latest)（64 位元安卓手機，安裝檔約 30 MB，不在 Play 商店）
- [隱私說明](PRIVACY.md)・[授權與來源](授權.md)

## 怎麼裝

1. 下載安裝檔並安裝，手機問能不能安裝時選允許。
2. 打開 App，照畫面啟用「注音鍵盤」，再選成目前的鍵盤。
3. 到任何輸入框就能打字。

## 更新

App 首頁點「檢查更新」，有新版就按「更新」，設定、記住的詞和語音包都會留著。想自動檢查可以打開「自動檢查更新」，預設關閉。1.0.0 還沒有這個按鈕，要下載一次新版蓋過去裝。

## 中英文語音

App 首頁點「中英文語音」就會下載語音包（1.6 GB，用 Wi-Fi）。下載後聲音只在手機上辨識，不用連網。建議記憶體 8 GB 以上，講完一句大約等幾秒。沒下載時，麥克風會改用手機內建的語音輸入。

語音模型是聯發科公開的 [Breeze ASR 25](https://huggingface.co/MediaTek-Research/Breeze-ASR-25)（Apache-2.0），用 [whisper.cpp](https://github.com/ggml-org/whisper.cpp) 執行。

## 目前狀況

只在 vivo 手機上長期用過。其他品牌裝不起來或哪裡不順手，請開 [Issue](https://github.com/JJptt1980/zhuyin-keyboard/issues)。iPhone 目前沒有。

## 自己編譯

需要 JDK 21、Android SDK 和 NDK。

```bash
git clone --recursive https://github.com/JJptt1980/zhuyin-keyboard.git
cd zhuyin-keyboard
git apply --directory=app/src/main/jni/librime-lua-deps patches/lua.patch
BUILD_ABI=arm64-v8a ./gradlew :app:assembleZhuyin
```

## 來源

改自 [同文輸入法 Trime](https://github.com/osfans/trime)，以 GPL-3.0-or-later 公開。這不是同文或 Rime 的官方版本，問題請回報到這裡。原作者名單見 [AUTHORS](AUTHORS)。
