# DepositPhotos Portrait & Full-Body Images Dataset (Sample)

> [!NOTE]
> This is a free sample of a larger commercially licensed dataset. Need the full dataset or a custom collection?
> [Get the full dataset](https://depositphotos.com/ai-training-data/image-datasets/?utm_source=github&utm_medium=dataset_sample&utm_campaign=face-full-body-multiview-dataset-sample) or contact us at datasets@vista.com.

## Overview

A curated sample of 1,100 high-resolution portrait and full-body photos of people from the DepositPhotos library, with diverse subjects, poses, compositions, lighting and clothing. Every image is an original JPEG, from 1514×1633 px up to 11000×8688 px, and comes with the description, keywords and dimensions from the DepositPhotos catalogue.

All assets are reviewed by DepositPhotos moderation.

**Use cases:**

- Person detection and image classification
- Human pose estimation
- Image captioning and image-to-text models
- Text-to-image and other generative models of people
- Vision-language model training and evaluation

## Dataset structure

```
.
├── README.md
├── LICENSE.md
├── metadata.csv
└── data/
    └── <deposit_item_id>.jpg    # 1,100 portrait and full-body photos
```

- Number of files: 1,100
- Total size: 12.3 GB

## Metadata fields

`metadata.csv` has one row per image.

| Column | Description |
|---|---|
| `file_name` | Path to the image relative to `metadata.csv`, e.g. `data/123456789.jpg` |
| `deposit_item_id` | DepositPhotos item ID |
| `description` | Item description |
| `title` | Item title (empty for many items) |
| `keywords` | Keywords describing the item |
| `type` | Item type: `photo` or `illustration` |
| `height` | Image height in pixels |
| `width` | Image width in pixels |
| `extension` | File extension, e.g. `jpg` |
| `available_for_ai_training` | Whether the item is licensed for AI training |
| `user_id` | DepositPhotos contributor ID |

## Explore the sample

See LICENSE.md for permitted use.

With pandas and Pillow:

```python
import pandas as pd
from PIL import Image

df = pd.read_csv("metadata.csv")
print(df.head())

row = df.iloc[0]
image = Image.open(row["file_name"])
print(row["title"], image.size)
```

With Hugging Face `datasets`:

```python
from datasets import load_dataset

ds = load_dataset("imagefolder", data_dir=".")
print(ds["train"][0])
```

## Also available on

- Hugging Face: https://huggingface.co/datasets/Depositphotos/Portrait_n_Fullbody_images

## License

See [LICENSE.md](LICENSE.md).

## About DepositPhotos

DepositPhotos provides commercially licensed AI training data, including image, video, audio and multimodal datasets with detailed metadata. Every dataset is built from licensed content with relevant model and property releases where applicable.

Learn more: [DepositPhotos AI training data](https://depositphotos.com/ai-training-data.html)
