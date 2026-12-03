# AI 選字 NPU 測試模型第四版（實驗，分 10 段）

謎之輸入法鴻蒙版測試用千問小模型（MindSpore Lite），給 NPU（NNRt）跑。

第三版（`npu-test-3/`）24 層切成 6 段、各 4 層，在麒麟 9020 的 NPU 上都編譯成功；只有最後的字表段（272MB）失敗。
這一版把字表段再拆成 4 小段（每段 68MB、8 塊字表），每小段輸出各塊的 max、Σexp 和目標 token 的 logit，App 合併成 log 機率。
電腦上跟第二版分數最多差 0.0003。

- 來源：[Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B)（Apache-2.0，© Alibaba Cloud）。權重沒有重新訓練。
- 打包格式見 `manifest.json`（開頭 `MIZUSEG1`、段數、各段位移與大小）。
- 約 1.05GB，切成 90MB 的 `.partNN`，依序接起來就是原檔；整檔與每一塊的 SHA-256 都在 `manifest.json`。

授權：Apache License 2.0（https://www.apache.org/licenses/LICENSE-2.0）。
