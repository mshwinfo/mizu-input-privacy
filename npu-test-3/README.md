# AI 選字 NPU 測試模型第三版（實驗，分段）

謎之輸入法鴻蒙版測試用千問小模型（MindSpore Lite），給 NPU（NNRt）跑。

第二版（`npu-test-2/`）運算都是 NPU 支援的，但麒麟 9020 實機測出兩個限制：一個模型最多 4 層（6 層以上編譯失敗），
字表 151936 那一維太長（拆 16 塊就可以）。所以這一版把 24 層切成 6 段、各 4 層，最後一段是字表（拆 16 塊算），
打包成一個檔 `q3_fp16.bin`；App 依序跑每一段，前一段的輸出接給下一段。電腦上跟第二版分數差不到 0.0003。

- 來源：[Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B)（Apache-2.0，© Alibaba Cloud）。權重沒有重新訓練。
- 打包格式：開頭 `MIZUSEG1`、段數，接著每段的位移與大小（little-endian uint64），每段 4096 對齊，每段是一個 `.ms`。細節見 `manifest.json`。
- 約 1.05GB，切成 90MB 的 `.partNN`，依序接起來就是原檔。整檔和每一塊的 SHA-256 都寫在 `manifest.json`。

授權：Apache License 2.0（https://www.apache.org/licenses/LICENSE-2.0）。
