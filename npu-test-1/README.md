# AI 選字 NPU 測試模型（實驗）

謎之輸入法鴻蒙版測試用千問小模型，格式是 MindSpore Lite 的 `.ms`，用來試 NPU 加速。

- 來源：[Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B)（Apache-2.0，© Alibaba Cloud）。只轉換格式，沒有重新訓練。
- 格式：輸入固定 32 個 token（`input_ids [1,32]`，不足的補 151643）；輸出 `lp [1,31]`，是每個位置預測下一個 token 的 log 機率。
- `q32_fp16.ms`：fp16 權重，約 1.26GB。
- `q32_w8.ms`：int8 權重，約 650MB。
- 每個檔切成 90MB 的 `.partNN`，依序接起來就是原檔。整檔和每一塊的 SHA-256 都寫在 `manifest.json`。

授權：Apache License 2.0（https://www.apache.org/licenses/LICENSE-2.0）。
