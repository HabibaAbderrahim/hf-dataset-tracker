# Hugging Face Dataset Download Tracker

[![Dataset on Hugging Face]([https://shields.io🤗%20Hugging%20Face-Tunisian%20Proverbs%20Dataset-blue](https://huggingface.co/datasets/HabibaAbderrahim/Tunisian-Proverbs-with-Image-Associations-A-Cultural-and-Linguistic-Dataset))]([https://huggingface.co](https://huggingface.co/datasets/HabibaAbderrahim/Tunisian-Proverbs-with-Image-Associations-A-Cultural-and-Linguistic-Dataset))

An automated GitHub Actions pipeline that fetches daily download metrics for a Hugging Face dataset via the official Hub API, logs historical snapshots to `downloads_log.csv`, generates an updated growth chart (`download_growth.png`), and pushes it directly to the Hugging Face dataset repository. It gets the numbers directly from Hugging Face's own database via the official Hugging Face API (HfApi.dataset_info).

## Live Chart Preview

![Download Growth](https://huggingface.co)

## How It Works

1. **Fetch Live Metrics:** Runs daily at `12:00 UTC` via GitHub Actions (`.github/workflows/update.yml`) and queries the Hugging Face Hub API using `HfApi.dataset_info`:
   ```python
   info = api.dataset_info(REPO_ID, expand=["downloads", "downloadsAllTime"])
