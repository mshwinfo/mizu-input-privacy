# AI 選字 NPU 測試模型第二版（實驗）

謎之輸入法鴻蒙版測試用千問小模型，格式是 MindSpore Lite 的 `.ms`，給 NPU（NNRt）跑。

第一版（`npu-test-1/`）原封不動轉出來的模型裡有 NPU 不支援的運算，整個編譯失敗。這一版把模型改寫成 NPU 支援的寫法
（自己算 softmax、因果遮罩和旋轉位置編碼寫成常數、GQA 的 k/v 展開成 14 個頭、SiLU 寫成 x/(1+exp(-x))……），
數學上跟原版一樣（電腦上比對最大誤差約 3.5e-5）。

- 來源：[Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B)（Apache-2.0，© Alibaba Cloud）。權重沒有重新訓練。
- 輸入：`x [1,1,32,896]`＝32 個 token 的嵌入（不足補 151643）、`t [1,1,31,896]`＝下一個 token 的嵌入。嵌入向量 App 從手機上已有的 GGUF 字表讀。
- 輸出：`lp [1,1,31,1]`，每個位置預測下一個 token 的 log 機率。
- `q2_fp16.ms`：fp16 權重，約 1.05GB，切成 90MB 的 `.partNN`，依序接起來就是原檔。整檔和每一塊的 SHA-256 都寫在 `manifest.json`。

授權：Apache License 2.0（https://www.apache.org/licenses/LICENSE-2.0）。
