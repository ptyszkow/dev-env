# sd-cli

Local image generation with [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp). One Podman Compose service starts the CUDA `sd-cli` image on the NVIDIA GPU. `generate` holds the full command, including the prompt. Weights live in `./models`. Pictures live in `./output`. The setup that is in the script now is Qwen Image 2.1 Turbo at 1024×1024.

Podman Compose uses `ghcr.io/leejet/stable-diffusion.cpp:master-cuda`. `./models` is mounted at `/models`. `./output` is mounted at `/output` and is the working directory, so `-o out.png` is `./output/out.png`. Weight flags use a `/models/` path.

## Run the current model

`./generate` runs the current model. `-p` and `-o` are optional:

```sh
./generate
./generate -p 'a red ship'
./generate -p 'a red ship' -o ship.png
```

With no `-p`, the prompt is `create flying ship`. With no `-o`, the image is `./output/YYYYMMDDhhmmss.png`. `-o FILE` writes `./output/FILE`. The three weight files are in `./models`.

## Several prompts, several variations

Edit `n` and the `prompts` array in `variations`, then run it. Each prompt is generated `n` times in one run. The seed starts at random and increases by one for each variation, so the pictures differ.

```sh
./variations
```

Files land in `./output`. For two prompts and `n=4`, a run at `20261128120000` writes `20261128120000-1_1.png` through `20261128120000-1_4.png`, then `20261128120000-2_1.png` through `20261128120000-2_4.png`.

## Download a model

Save every weight file into `./models`. In the command, pass it as `/models/FILE_NAME`. `-o`, `-r`, and `-i` stay as file names in `./output`, because that folder is the working directory.

A Hugging Face file URL looks like this:

```text
https://huggingface.co/<user>/<repo>/resolve/main/<path-inside-the-repo>
```

Open the repo in a browser, click the file, and copy the download link. Then:

```sh
cd /home/master/Projects/sd-cli/models
curl -L --fail --retry 5 --retry-all-errors -C - -o FILE_NAME "URL"
```

`-C -` resumes a partial file. `-o` is the name `sd-cli` will open. It can differ from the name on Hugging Face.

The current Qwen Image 2.1 Turbo weights:

```sh
cd /home/master/Projects/sd-cli/models

curl -L --fail --retry 5 --retry-all-errors -C - \
  -o Qwen-Image-2.1-Turbo-AD-Q4_K.gguf \
  "https://huggingface.co/AtomicChat/Qwen-Image-2.1-Turbo-GGUF/resolve/main/Qwen-Image-2.1-Turbo-AD-Q4_K.gguf"

curl -L --fail --retry 5 --retry-all-errors -C - \
  -o Qwen-Image-2.1-Turbo-Abliterated-Uncensored-Q8_0.gguf \
  "https://huggingface.co/AtomicChat/Qwen-Image-2.1-Turbo-Uncensored-GGUF/resolve/main/Qwen-Image-2.1-Turbo-Uncensored-Q8_0.gguf"

curl -L --fail --retry 5 --retry-all-errors -C - \
  -o qwen_image_2.1_vae_bf16.safetensors \
  "https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors"
```

The language-model file on Hugging Face is `Qwen-Image-2.1-Turbo-Uncensored-Q8_0.gguf`. `generate` asks for `Qwen-Image-2.1-Turbo-Abliterated-Uncensored-Q8_0.gguf`, so the `-o` name above is the one that matches the script. Sizes: denoiser 4201694944 bytes, language model 8709520096 bytes, VAE 675509688 bytes.

Each model family needs its own set of files. The matching guide is in the upstream [model docs](https://github.com/leejet/stable-diffusion.cpp/tree/master/docs/models). Pick files from the same variant. A VAE from another family will not load.

## Call another model

From this directory, anything after `sd` is an `sd-cli` argument:

```sh
cd /home/master/Projects/sd-cli
podman-compose run --rm sd --help
```

To keep a command, put it in `generate` in place of the current `podman-compose run` lines and run `./generate`. A one-off command is the same `podman-compose run --rm sd ...` line typed in the shell.

| File | Flag |
| --- | --- |
| Single checkpoint (SD 1.x, SD 2.x, SDXL) | `-m` |
| Diffusion / transformer GGUF or safetensors (Flux, Qwen, …) | `--diffusion-model` |
| VAE | `--vae` |
| Qwen / LLM text encoder | `--llm` |
| Qwen vision tower, for image edit | `--llm_vision` |
| Flux CLIP-L | `--clip_l` |
| Flux T5-XXL | `--t5xxl` |
| Prompt | `-p` |
| Output image | `-o` |
| Width and height | `-W` `-H` |
| Reference image for Qwen edit | `-r` |
| Init image for img2img | `-i` |

### Stable Diffusion 1.5, one checkpoint

```sh
cd /home/master/Projects/sd-cli/models
curl -L --fail --retry 5 --retry-all-errors -C - \
  -o v1-5-pruned-emaonly.safetensors \
  "https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5/resolve/main/v1-5-pruned-emaonly.safetensors"

cd /home/master/Projects/sd-cli
podman-compose run --rm sd \
  -m /models/v1-5-pruned-emaonly.safetensors \
  -p 'a lovely cat' \
  -o cat.png
```

SDXL uses the same `-m` flag, plus `--vae` when the checkpoint needs the fp16-fix VAE, and `-W 1024 -H 1024`. See the [SD guide](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/sd.md).

### FLUX.1

Download the diffusion GGUF, `ae.safetensors` (or `ae.sft`), `clip_l.safetensors`, and a T5-XXL file into `./models`. Preconverted GGUFs are on [leejet/FLUX.1-dev-gguf](https://huggingface.co/leejet/FLUX.1-dev-gguf) and [leejet/FLUX.1-schnell-gguf](https://huggingface.co/leejet/FLUX.1-schnell-gguf). The text encoders are on [comfyanonymous/flux_text_encoders](https://huggingface.co/comfyanonymous/flux_text_encoders).

```sh
cd /home/master/Projects/sd-cli
podman-compose run --rm sd \
  --diffusion-model /models/flux1-dev-q8_0.gguf \
  --vae /models/ae.safetensors \
  --clip_l /models/clip_l.safetensors \
  --t5xxl /models/t5xxl_fp16.safetensors \
  -p 'a lovely cat' \
  --cfg-scale 1.0 --sampling-method euler \
  -o flux.png
```

Schnell uses the same flags with `--steps 4`. Full file list: [FLUX.1 guide](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/flux.md).

### Qwen Image 2.1 Turbo

Turbo needs the Turbo diffusion weights, the Qwen Image 2.1 VAE, a Qwen3-VL text encoder, 8 steps, CFG 1.0, Euler, and the Turbo sigma list. `--sigmas qwen-image-2.1-turbo` is that list. `generate` already passes the numbers:

```text
--steps 8 --cfg-scale 1.0 --sampling-method euler \
--sigmas 1.0,0.978453,0.95418,0.926626,0.89508,0.845148,0.704534,0.414568,0.0
```

A non-Turbo Qwen Image 2.1 checkpoint drops that sigma list and uses its own step count and CFG (the upstream example uses `--cfg-scale 6.0`). Image edit adds `--llm_vision` and one or more `-r` images. Guide: [Qwen Image 2.1](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/qwen_image_2.1.md).

## If it runs out of memory

This GPU has 8 GB. A larger quant can fail while loading. Add `--offload-to-cpu` to that command and run it again. `sd-cli --help` lists the rest of the sampling and model flags.
