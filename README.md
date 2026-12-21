# AI-Based Image Retrieval System

Find a photo by describing what you remember, or use a reference image to look for visually similar results. The Flask app searches a folder on your computer or retrieves stock photos from Unsplash, Pexels, and Pixabay. For local videos, a match opens at the timestamp of the most relevant sampled frame.

| Search mode | What you can search | What you get |
| --- | --- | --- |
| **Local files** | Photos and videos in a folder and its subfolders | Up to 30 ranked files, with a preview and a matching timestamp for each video |
| **Online photos** | Stock photos from providers you configure | Up to 15 ranked photos across providers, with photographer details, source links, and downloads |

## Run locally

Use Python 3.11 (the project specifies 3.11.9). The first run downloads the pretrained CLIP model from Hugging Face unless it is already cached. PyTorch uses CUDA or Apple MPS when available and otherwise runs on the CPU.

```sh
git clone https://github.com/NamanS4ini/AI-image-retrival-system.git
cd AI-image-retrival-system
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS and Linux. Then install the dependencies and start Flask.

```sh
python -m pip install -r requirements.txt
python app.py
```

Open [the app on localhost](http://127.0.0.1:5000/). You can start with **Local files** immediately. Stock-photo API keys are optional for this mode.

### Enable online photos

Create a file named `.env` beside `app.py`. Add the real key for each provider you want to use, then restart Flask. One configured provider is enough.

```dotenv
UNSPLASH_ACCESS_KEY=your_unsplash_access_key
PEXELS_API_KEY=your_pexels_api_key
PIXABAY_API_KEY=your_pixabay_api_key
```

## Try a search

1. **Search a folder.** Open **Local files**, enter a folder path such as `D:\Photos`, and select **Scan folder**. The path must be accessible on the computer running Flask. If your collection is a ZIP, extract it first. When the scan finishes, try `a dog running through shallow water`. Open a video result to play from the matching frame.
2. **Exclude a detail.** Try `man -hat` or `man -"white hat"`. A strong match to an excluded word or phrase lowers the item's ranking. It can still appear farther down the list.
3. **Search by image.** Expand **Search by image** in either mode and choose a reference photo. For online search, you can supply stock-photo keywords or let CLIP select a topic. Providers receive those keywords. The app uses the uploaded image to rank the returned photos.
4. **Review results.** Change **Minimum match score** to filter the returned list. Open **History** to revisit searches or folder scans saved in this browser. To repeat an image search, select the reference file again.

Local scanning supports JPG, JPEG, PNG, WebP, BMP, GIF, and TIFF (`.tiff`) images, plus MP4, MOV, AVI, MKV, and WebM videos. Reference-image uploads accept up to 10 MiB and 25 million pixels.

## How retrieval works

The app uses the pretrained [OpenAI CLIP ViT-B/32 model](https://huggingface.co/openai/clip-vit-base-patch32). Its text and vision encoders map descriptions and images into a shared 512-dimensional space. The app normalizes the vectors and compares them using cosine similarity.

- **Local indexing.** A background worker scans the folder. It stores one vector per photo and timestamped vectors for video frames in `embeddings_cache.json`. OpenCV normally samples a frame every two seconds and widens the interval for long videos to target roughly 120 samples. Each video contributes its best-scoring sampled frame. Events between samples can be missed.
- **Cache reuse.** Subsequent searches use the saved vectors. Rescanning reuses entries by file path, so replacing a file at the same path can leave its previous vector in use.
- **Online ranking.** The app requests up to 15 candidates from each configured provider, downloads the available images, and ranks the combined set against the query. The final gallery contains up to 15 photos in total.
- **Match scores.** For text queries, the interface maps similarities between 0.12 and 0.32 onto a 0–100 display scale. For image queries, it clips similarity to 0–1 and multiplies by 100. The percentage shows relative match strength. The default gallery threshold is 50%.

## Code map

| File or directory | Responsibility |
| --- | --- |
| [app.py](app.py) | Flask application entry point and blueprint registration |
| [clip_model.py](clip_model.py) | Model loading and text and image embeddings |
| [config.py](config.py) | Provider configuration, media extensions, and cache location |
| [routes/](routes/) | Page navigation, search endpoints, reference uploads, and media serving |
| [services/scanner.py](services/scanner.py) | Folder indexing, cache reuse, video sampling, and local ranking |
| [services/text_query.py](services/text_query.py) | Query parsing and exclusion scoring |
| [services/online_search.py](services/online_search.py), [services/ranker.py](services/ranker.py), [services/image_keywords.py](services/image_keywords.py) | Stock-photo retrieval, candidate ranking, and reference-image keyword selection |
| [templates/](templates/), [static/](static/) | Search forms, progress indicators, gallery, media preview, and browser history |

## Project team

Naman Saini, Sahil Kumar, and Nishant Gaurav.

[MIT License](LICENSE)
