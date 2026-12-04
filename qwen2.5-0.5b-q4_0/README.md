# AI 選字模型（備援下載點）

謎之輸入法鴻蒙版「AI 選字」用的千問小模型。App 先從 HuggingFace 下載；連不上或下載失敗時，自動改從這裡分塊下載同一個檔案。

- 來源：[Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B)（Apache-2.0，© Alibaba Cloud）的 GGUF Q4_0，
  取自 [mradermacher/Qwen2.5-0.5B-GGUF](https://huggingface.co/mradermacher/Qwen2.5-0.5B-GGUF)（commit 87d75269），沒有修改。
- `qwen2.5-0.5b-q4_0.gguf`：352,154,976 bytes，SHA-256 `92bf6feb…f57e1`；切成 90MB 的 `.partNN`，依序接起來就是原檔。整檔與每一塊的 SHA-256 都在 `manifest.json`。
- 模型只在使用者手機上計算，打的字不會傳出去。

授權：Apache License 2.0（https://www.apache.org/licenses/LICENSE-2.0）。
