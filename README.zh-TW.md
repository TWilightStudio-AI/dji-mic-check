[English](README.md) | 繁體中文

# DJI 麥克風工具（純本機）

## 推廣重點 ／ Why & Highlights

> **開錄之前，先確認無線麥真的有聲音進來。**<br>
> **Know whether your wireless mic is really delivering audio before you record.**

無線沒連上，在電腦端看起來只像音量小；插上後播放裝置還可能被搶走。<br>
A dead wireless link looks like low volume on the PC, and Windows may hijack playback.

- **列裝置、試錄並量 max_volume**<br>List devices and measure max_volume from a test take
- **把接收器只設成錄音裝置**<br>Set the receiver as input only
- **全本機，不需 pip 套件**<br>Fully local, no pip packages

## 快速上手

```powershell
git clone https://github.com/TWilightStudio-AI/dji-mic-check.git
cd dji-mic-check
python .\voice_input.py devices
.\Test-DJI-Mic.ps1
```

僅限 Windows。實測過的是 3.5 mm 類比接法。

---

## 完整說明

把 DJI 無線領夾麥克風的接收端接到電腦，當成一般 Windows 錄音裝置來用。這裡的工具負責**查裝置、測訊號、設定輸入來源**——全部只呼叫本機的 ffmpeg，**不連任何外部服務、不需要任何 API key、不花錢**。

**轉文字不在這裡。** 語音轉文字請自行搭配本地的離線聽寫工具（例如 faster-whisper）。

> 變更紀錄：本工具早期的轉寫功能會把錄音上傳到雲端 API，需要付費金鑰，已整段移除（`once` / `loop` 兩個子命令與對應的啟動腳本）。現在只保留純本機的 `devices` / `record`。

## 硬體接法

**採用的接法＝3.5mm 耳機線轉接**（實測確認可行）：

1. **先確認發射端和接收端已配對**——接收端螢幕要看得到發射端，對著發射端講話時音量條要跳動。**這一步不成立，後面接什麼線都不會有聲音。**
2. 發射端拿在手上或夾在衣領，確認沒有被靜音（發射端有靜音鍵）。
3. 接收端的 3.5mm 輸出孔，用耳機線接到電腦的**麥克風孔**（不是耳機孔）。
4. 插上後 Windows 錄音裝置清單會多出主機板音效卡的麥克風端點（常顯示為 `麥克風 (High Definition Audio Device)` 之類的名稱）。
5. Windows 設定 > 系統 > 音效 > 輸入，選到它。

**關於 USB Type-C 接法**：理論上 DJI 接收端可當 USB 音訊裝置（某次測試中確實偵測到名為 `Wireless Microphone RX` 的裝置），但在另一台機器上實際試過**不能用**，才改走耳機線轉接。當時「不能用」的具體症狀沒有查清楚（沒出現裝置？出現但沒聲音？），所以 USB 路線的可行性〔未驗證〕，不要拿它當建議接法。

## 列出錄音裝置

```powershell
cd <這個 repo 的資料夾>
.\List-Devices.ps1
```

沒插接收端的話，清單裡不會出現 DJI。插上後再跑一次。

## 測試收音訊號

```powershell
.\Test-DJI-Mic.ps1
```

PowerShell 擋住 `.ps1` 的話改跑 `.\Test-DJI-Mic.cmd`。

看輸出的 `max_volume`：

| 數值 | 判讀 |
|---|---|
| −6 ~ −20 dB | 正常，可以用 |
| 低於 −35 dB | 太小聲，辨識會很差，要調高 DJI 或 Windows 的輸入增益 |
| 接近 0 dB | 太大聲，會爆音 |

**判斷有沒有真的收到聲音，要比較「講話時」和「沒講話時」的數值。**兩者只差幾 dB 就代表訊號沒進來，不是音量小的問題。

## 把 DJI 設成只當輸入裝置

插上 DJI 後如果電腦的聲音被搶去 DJI 的耳機孔，跑這支把它設成只當錄音裝置：

```powershell
.\Set-DJI-InputOnly.ps1
```

## 常用指令

```powershell
python .\voice_input.py devices                                  # 列裝置
python .\voice_input.py record --device DJI --seconds 5 --output test.wav   # 錄 5 秒
python .\voice_input.py record --device 2 --seconds 5 --output test.wav     # 用編號指定
```

`--device` 支援完整名稱、部分名稱（不分大小寫）或編號。名稱含中文時建議改用編號或純 ASCII 的片段，避免命令列編碼問題。

## 建議設定

- DJI 接收端輸出先設 `Mono`，單人語音比較穩。
- 輸入增益不要太高，講話大聲時不要爆音。
- 電腦風扇聲大時開 DJI 的降噪或低切；但咬字被吃掉就把降噪調弱。

## 疑難排解

**排查順序固定：先確認無線鏈路，再查電腦端。**上游斷了的時候，在電腦端怎麼量都只會量到雜訊，而且數字看起來像「音量太小」，會把人帶去調錯的東西。

| 症狀 | 處理 |
|---|---|
| **講話與不講話的音量沒差**（差幾 dB 而已） | **先看接收端螢幕**：有沒有顯示發射端、講話時音量條跳不跳。不跳＝無線鏈路斷了，去配對／解除靜音／充電，**不要在電腦端調任何東西**。實測踩過的坑就是這一項 |
| 接收端有跳、電腦收不到 | 才輪到查電腦端：耳機線是否插在麥克風孔（不是耳機孔）、Windows 輸入音量與靜音、線材是否接觸不良 |
| 音量偏小但收得到 | 調高接收端輸出增益或 Windows 輸入音量，目標把 `max_volume` 拉到 −6 ~ −20 dB |
| 想要轉成文字 | 用本地的離線聽寫工具，不要回頭找雲端 API |

## 檔案

| 檔案 | 用途 |
|---|---|
| `voice_input.py` | 主程式（只剩 `devices` / `record` 兩個純本機命令） |
| `List-Devices.ps1` / `.cmd` | 列出錄音裝置 |
| `Test-DJI-Mic.ps1` / `.cmd` | 錄 5 秒並量音量 |
| `Set-DJI-InputOnly.ps1` / `.cmd` | 把 DJI 設成只當輸入裝置 |

（原始資料夾裡的實測錄音檔沒有收進這個 repo。）

## 環境需求

- Windows（DirectShow 擷取後端與音訊端點 COM 介面僅 Windows 有）
- Python 3.9 以上，只用標準函式庫
- `PATH` 上的 `ffmpeg`（`ffmpeg -version` 要能執行）
- `.ps1` 腳本需要 PowerShell 5.1 以上
- 已和發射端配對的 DJI 無線麥克風接收端

## 安裝

```powershell
git clone https://github.com/TWilightStudio-AI/dji-mic-check.git
cd dji-mic-check
ffmpeg -version
```

沒有環境變數或設定檔，行為完全由命令列參數控制。

## `record` 參數

| 參數 | 預設 | 意思 |
|---|---|---|
| `--device` | （自動） | 裝置全名、不分大小寫的部分字串，或 `devices` 顯示的編號。省略時依序退到 `--prefer`、`dji`／`mic`／`usb` 關鍵字、第一個裝置。 |
| `--prefer` | `DJI` | 沒給 `--device` 時優先挑的字串。 |
| `--require-prefer` | 關 | 沒有符合 `--prefer` 時直接報錯，不退而求其次。 |
| `--seconds` | `5.0` | 錄音秒數。 |
| `--output` | `test_recording.wav` | 輸出 WAV 路徑（16 kHz 單聲道），上層目錄會自動建立。 |
| `--audio-filter` | `highpass=f=80,lowpass=f=7800,dynaudnorm=f=150:g=8:p=0.90,alimiter=limit=0.95` | 錄音時套用的 ffmpeg 濾鏡鏈，預設加強並拉平人聲。 |
| `--raw-audio` | 關 | 停用濾鏡，錄原始音訊。 |

`Set-DJI-InputOnly.ps1` 只有一個參數 `-Match`（預設 `"Wireless Microphone RX"`），用來找目標錄音裝置。它切換前會印出目前的播放與錄音預設及所有作用中的錄音裝置。

## 已知限制

- **僅限 Windows。** `Set-DJI-InputOnly.ps1` 呼叫未公開的 `IPolicyConfig` COM 介面；微軟不支援它，未來版本可能失效。
- **不做轉寫**，這是刻意的。
- **裝置名稱以部分字串比對**，符合多個時會要求給全名或編號；含非 ASCII 字元的名稱在命令列較麻煩。
- **實際驗證過的是 3.5 mm 類比路徑。** USB Type-C 路線視為未驗證。
- **沒有測試、沒有打包**，是手動執行的單一用途腳本。

## 授權

MIT，見 [LICENSE](LICENSE)。

English version: [README.md](README.md)
