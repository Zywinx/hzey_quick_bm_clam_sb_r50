Offline Hugging Face / timm cache package
Model: resnet50.tv_in1k

Package contents:
- clam_hf_home/
  - hub/models--timm--resnet50.tv_in1k/
    - refs/main
    - snapshots/78f3ecfdb38e06d9b8397f662e7ab8fee96026fa/model.safetensors

1. Transfer the package to the offline Linux server

Example:

scp resnet50_tv_in1k_hf_cache_windows.zip USER@SERVER:/path/to/workdir/

If the server is fully offline, copy the zip file with your approved offline transfer method.

2. Unpack on the Linux server

cd /path/to/workdir
unzip resnet50_tv_in1k_hf_cache_windows.zip

After unpacking, the cache root should be:

/path/to/workdir/clam_hf_home

3. Set offline Hugging Face cache environment variables

export HF_HOME=/path/to/workdir/clam_hf_home
export HF_HUB_CACHE=/path/to/workdir/clam_hf_home/hub
export HF_HUB_OFFLINE=1

4. Offline verification

Run this on the Linux server in the Python environment that already has torch, torchvision,
timm, huggingface_hub, and safetensors installed:

python - <<'PY'
import os
import timm

assert os.environ.get("HF_HUB_OFFLINE") == "1"
model = timm.create_model("resnet50.tv_in1k", pretrained=True)
print("offline_ok", model.default_cfg.get("architecture", "resnet50.tv_in1k"))
print("HF_HOME", os.environ["HF_HOME"])
print("HF_HUB_CACHE", os.environ["HF_HUB_CACHE"])
PY
