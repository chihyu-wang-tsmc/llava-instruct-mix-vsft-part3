# llava-instruct-mix-vsft-part3（LLaVA-Instruct-Mix，第 3／3 個）

這個 repo 放：`train-00014-of-00020.parquet` part00～part10、`train-00015-of-00020.parquet` part00～part10、`train-00016-of-00020.parquet` part00～part10、`train-00017-of-00020.parquet` part00～part10、`train-00018-of-00020.parquet` part00～part10、`train-00019-of-00020.parquet` part00～part10。

LLaVA-Instruct-Mix 整份 11.41 GB，分成 3 個 repo，每個約 4 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 一般圖片問答，含 OCR 和圖表 |
| 訓練步驟 | ⑤ SFT |
| 規模 | 272,795 筆 |
| 用到的訓練框架 | Axolotl、TRL、Unsloth |
| 授權 | 頁面沒標示；原始版 theblackcat102/llava-instruct-mix 是 CC BY-NC 4.0，非商用 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `llava-instruct-mix-vsft/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[HuggingFaceH4/llava-instruct-mix-vsft](https://huggingface.co/datasets/HuggingFaceH4/llava-instruct-mix-vsft)，revision `4c04c8302cb25a9c7ee48d2dfda99308d432f87c`，2026-12-18 下載，收錄 23 個檔案、11,407,076,521 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`llava-instruct-mix-vsft/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 868 | part1 |
| `data/test-00000-of-00002.parquet` | 285,271,745 | part1:00-05 |
| `data/test-00001-of-00002.parquet` | 284,386,969 | part1:00-05 |
| `data/train-00000-of-00020.parquet` | 539,306,802 | part1:00-10 |
| `data/train-00001-of-00020.parquet` | 546,956,815 | part1:00-10 |
| `data/train-00002-of-00020.parquet` | 539,597,996 | part1:00-10 |
| `data/train-00003-of-00020.parquet` | 542,092,919 | part1:00-10 |
| `data/train-00004-of-00020.parquet` | 540,660,660 | part1:00-10 |
| `data/train-00005-of-00020.parquet` | 541,438,401 | part1:00-10 |
| `data/train-00006-of-00020.parquet` | 538,590,421 | part1:00-04,part2:05-10 |
| `data/train-00007-of-00020.parquet` | 539,844,396 | part2:00-10 |
| `data/train-00008-of-00020.parquet` | 540,195,713 | part2:00-10 |
| `data/train-00009-of-00020.parquet` | 536,902,014 | part2:00-10 |
| `data/train-00010-of-00020.parquet` | 536,602,796 | part2:00-10 |
| `data/train-00011-of-00020.parquet` | 543,587,908 | part2:00-10 |
| `data/train-00012-of-00020.parquet` | 548,935,252 | part2:00-10 |
| `data/train-00013-of-00020.parquet` | 543,414,410 | part2:00-10 |
| `data/train-00014-of-00020.parquet` | 543,101,646 | part3:00-10 |
| `data/train-00015-of-00020.parquet` | 546,908,751 | part3:00-10 |
| `data/train-00016-of-00020.parquet` | 541,153,809 | part3:00-10 |
| `data/train-00017-of-00020.parquet` | 540,619,509 | part3:00-10 |
| `data/train-00018-of-00020.parquet` | 547,247,002 | part3:00-10 |
| `data/train-00019-of-00020.parquet` | 540,259,719 | part3:00-10 |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。每個 repo 另外都有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。`stored_as` 的 `part2:007-016` 表示 part2 放 `.part007`–`.part016`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/llava-instruct-mix-vsft-part1) | 10 個檔案（`README.md`～`train-00006-of-00020.parquet` part00～part04） | 4.08 GB |
| [part2](https://github.com/chihyu-wang-tsmc/llava-instruct-mix-vsft-part2) | 8 個檔案（`train-00006-of-00020.parquet` part05～part10～`train-00013-of-00020.parquet` part00～part10） | 4.07 GB |
| [part3](https://github.com/chihyu-wang-tsmc/llava-instruct-mix-vsft-part3) | `train-00014-of-00020.parquet` part00～part10、`train-00015-of-00020.parquet` part00～part10、`train-00016-of-00020.parquet` part00～part10、`train-00017-of-00020.parquet` part00～part10、`train-00018-of-00020.parquet` part00～part10、`train-00019-of-00020.parquet` part00～part10 | 3.26 GB |

## 還原

全部 3 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 3); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/llava-instruct-mix-vsft-part$i.git; done
mkdir -p llava-instruct-mix-vsft-full
for i in $(seq 1 3); do cp -r llava-instruct-mix-vsft-part$i/llava-instruct-mix-vsft llava-instruct-mix-vsft-full/; done
cp llava-instruct-mix-vsft-part1/{MANIFEST.tsv,SHA256SUMS} llava-instruct-mix-vsft-full/
cd llava-instruct-mix-vsft-full
for p in $(find llava-instruct-mix-vsft -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `llava-instruct-mix-vsft/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./llava-instruct-mix-vsft")` 讀，或直接讀裡面的檔案。
