<!--Copyright 2024 The HuggingFace Team. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with
the License. You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on
an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the
specific language governing permissions and limitations under the License.

⚠️ Note that this file is in Markdown but contain specific syntax for our doc-builder (similar to MDX) that may not be
rendered properly in your Markdown viewer.

-->

# GGUF

[GGUF](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md) is a file format used to store models for inference with [GGML](https://github.com/ggerganov/ggml), a fast and lightweight inference framework written in C and C++. GGUF is a single-file format containing the model metadata and tensors.

<div class="flex justify-center">
    <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/hub/gguf-spec.png"/>
</div>

The GGUF format also supports many quantized data types (refer to [quantization type table](https://hf.co/docs/hub/en/gguf#quantization-types) for a complete list of supported quantization types) which saves a significant amount of memory, making inference with large models like Whisper and Llama feasible on local and edge devices.

Transformers supports loading models stored in the GGUF format for further training or finetuning. The GGUF checkpoint is **dequantized to fp32** where the full model weights are available and compatible with PyTorch.

The list below shows models that support GGUF. Open a GitHub issue or pull request to add support for a model.

<details>
<summary>Show supported models</summary>

* [BLOOM](./model_doc/bloom)
* DeciLM
* [Falcon](./model_doc/falcon)
* [Gemma2](./model_doc/gemma2), [Gemma 3](./model_doc/gemma3), and [Gemma4](./model_doc/gemma4)
* [GPT-2](./model_doc/gpt2) and [GptOss](./model_doc/gpt_oss)
* [LFM2](./model_doc/lfm2)
* [Llama](./model_doc/llama)
* [Mamba](./model_doc/mamba)
* [MiniMax-M2](./model_doc/minimax_m2)
* [Mistral](./model_doc/mistral)
* [Nemotron](./model_doc/nemotron)
* [Phi-3](./model_doc/phi3)
* [Qwen2](./model_doc/qwen2), [Qwen2MoE](./model_doc/qwen2_moe), [Qwen3](./model_doc/qwen3), and [Qwen3MoE](./model_doc/qwen3_moe)
* [StableLM](./model_doc/stablelm)
* [Starcoder2](./model_doc/starcoder2)
* [T5](./model_doc/t5) and [UMT5](./model_doc/umt5)

</details>

Add the `gguf_file` parameter to [`~PreTrainedModel.from_pretrained`] to specify the GGUF file to load.

```py
# pip install gguf
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM

model_id = "TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF"
filename = "tinyllama-1.1b-chat-v1.0.Q6_K.gguf"

dtype = torch.float32 # could be torch.float16 or torch.bfloat16 too
tokenizer = AutoTokenizer.from_pretrained(model_id, gguf_file=filename)
model = AutoModelForCausalLM.from_pretrained(model_id, gguf_file=filename, dtype=dtype)
```

Once you're done tinkering with the model, save and convert it back to the GGUF format with the [convert-hf-to-gguf.py](https://github.com/ggerganov/llama.cpp/blob/master/convert_hf_to_gguf.py) script.

```py
tokenizer.save_pretrained("directory")
model.save_pretrained("directory")

!python ${path_to_llama_cpp}/convert-hf-to-gguf.py ${directory}
```
