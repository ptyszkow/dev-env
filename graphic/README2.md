# Find a GGUF and switch to it

`generate` loads one weight set. The choice is the `model=` line at the top of that file. `./variations` calls `./generate`, so it uses the same line.

This GPU has 8 GB. A Q4 diffusion file (about 4 GB) plus an 8-bit text encoder (about 8 GB) matches the set that already runs. A Q8 diffusion file is about 7 GB and is too large to sit next to that encoder. If a load fails, add `--offload-to-cpu` to the `set --` line in `generate` and run it again.

## Switch the model

Open `generate`. The top looks like this:

```sh
model=atomic
# model=sakura
```

Leave exactly one `model=` line without a `#`. Sampling stays 8 steps, CFG 1.0, Euler, the Turbo sigma list, and 1024×1024 for both names below.

| `model=` | Diffusion file | Text encoder | VAE |
| --- | --- | --- | --- |
| `atomic` | `Qwen-Image-2.1-Turbo-AD-Q4_K.gguf` | `Qwen-Image-2.1-Turbo-Abliterated-Uncensored-Q8_0.gguf` | `qwen_image_2.1_vae_bf16.safetensors` |
| `sakura` | `Sakura-Image-2.1-Turbo-Q4_K_M-3.77GiB.gguf` | `Sakura-TextEncoder-Qwen3VL-8B-Uncensored-8bit-8.11GiB.gguf` | the same VAE file |

`atomic` is already in `./models`. `sakura` needs the two downloads in the last section. The script stops with `missing models/...` when a file is absent, and with `unknown model` when the name has no `case` arm.

## Find a GGUF on Hugging Face

1. Open [huggingface.co/models](https://huggingface.co/models).
2. Search for the family plus `gguf`. For this setup: `qwen image 2.1 turbo gguf`. A direct filter is [library=gguf and that search](https://huggingface.co/models?library=gguf&search=qwen+image+2.1+turbo).
3. Open a repo whose card names `stable-diffusion.cpp` and shows an `sd-cli` example. Tags such as `gguf` and `qwen-image` are the ones that match this script.
4. Open **Files and versions**. The weights are the `.gguf` rows. Read the size next to each name.

A Qwen Image 2.1 Turbo repo has three roles. The card's run example names the flags.

| Role | Flag in `generate` | What the file name looks like |
| --- | --- | --- |
| Diffusion / image model | `--diffusion-model` | The DiT quant: `Q4_K`, `Q4_K_M`, `Q5_K_M`, or `Q8_0` |
| Text encoder | `--llm` | A Qwen3-VL `.gguf` |
| VAE | `--vae` | Often `qwen_image_2.1_vae_bf16.safetensors` |

Take the GGUF text encoder for this script. A `.safetensors` text encoder in the same repo is the ComfyUI file. Reuse `./models/qwen_image_2.1_vae_bf16.safetensors` when the card says the VAE is the official Qwen Image 2.1 file. A VAE from another family will not load.

Turbo cards use 8 steps, CFG 1.0, Euler, and this sigma list:

```text
1.0,0.978453,0.95418,0.926626,0.89508,0.845148,0.704534,0.414568,0.0
```

`generate` already passes that list. A non-Turbo checkpoint uses its own step count and CFG. Put that command in its own `case` arm, with those sampling flags, when you add one.

Smaller quant labels are Q4, then Q5, then Q8. Q4 is the one that fits this GPU. Q5 is the next step up (the Sakura Q5 file is 4.60 GiB). Q8 is the closest to the full weights and the heaviest.

## Download

A file URL is:

```text
https://huggingface.co/<user>/<repo>/resolve/main/<path-inside-the-repo>
```

`<path-inside-the-repo>` is the name from **Files and versions**, including a folder when the file sits in one. `vae/qwen_image_2.1_vae_bf16.safetensors` is a path. The button on a file page copies the same URL.

```sh
cd /home/master/Projects/sd-cli/models
curl -L --fail --retry 5 --retry-all-errors -C - -o FILE_NAME "URL"
```

`-L` follows the redirect to the CDN. `--fail` refuses an error page. `-C -` resumes a partial file. `-o` is the name on disk. The `case` arm in `generate` must use that exact name after `/models/`.

A repo marked not-for-all-audiences still downloads with this command. A gated repo asks for a login on the site first. After a download, `ls -lh` should show the size from the file list. A file of a few hundred bytes is an error page.

## Add another model to the switch

1. Download the diffusion GGUF and the text-encoder GGUF into `./models`.
2. In `generate`, add a commented `# model=name` line under the other `model=` lines.
3. Add a `name)` arm in the `case` that sets `diffusion`, `llm`, and `vae` to `/models/FILE`.
4. Comment the old `model=` line and remove the `#` from the new one.

Keep the Turbo sampling lines as they are when the card uses those same steps, CFG, sampler, and sigmas.

## Sakura Q4

[webmp3/Sakura-Qwen-Image-2.1-Turbo-Uncensored-GGUF](https://huggingface.co/webmp3/Sakura-Qwen-Image-2.1-Turbo-Uncensored-GGUF) is Qwen Image 2.1 Turbo for `stable-diffusion.cpp`. The image file is a quant of the official Turbo weights. The abliterated part is the text encoder. The license is the Qwen research license: non-commercial use.

The Q4 image file and the 8-bit encoder are the pair wired to `model=sakura`. The VAE is already in `./models`.

```sh
cd /home/master/Projects/sd-cli/models

curl -L --fail --retry 5 --retry-all-errors -C - \
  -o Sakura-Image-2.1-Turbo-Q4_K_M-3.77GiB.gguf \
  "https://huggingface.co/webmp3/Sakura-Qwen-Image-2.1-Turbo-Uncensored-GGUF/resolve/main/Sakura-Image-2.1-Turbo-Q4_K_M-3.77GiB.gguf"

curl -L --fail --retry 5 --retry-all-errors -C - \
  -o Sakura-TextEncoder-Qwen3VL-8B-Uncensored-8bit-8.11GiB.gguf \
  "https://huggingface.co/webmp3/Sakura-Qwen-Image-2.1-Turbo-Uncensored-GGUF/resolve/main/Sakura-TextEncoder-Qwen3VL-8B-Uncensored-8bit-8.11GiB.gguf"
```

Then in `generate` comment `model=atomic` and uncomment `model=sakura`.

The same repo also has `Sakura-Image-2.1-Turbo-Q5_K_M-4.60GiB.gguf` (4.60 GiB), `Sakura-Image-2.1-Turbo-Q8_0-7.07GiB.gguf` (7.07 GiB), and `Sakura-TextEncoder-Qwen3VL-8B-Uncensored-4bit-4.68GiB.gguf` (4.68 GiB). To use one of those, download it and point the `sakura` arm at that file name. The publisher's image comparison says the 8-bit encoder stays closer to the official encoder than the 4-bit one does.
