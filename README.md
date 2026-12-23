
# Visual Similarity Search & Vision-Language Agent

An experimental project exploring image similarity search using deep visual embeddings, vector search with FAISS, and a hybrid Vision-Language Model (VLM) agent.

The objective is to investigate how different pretrained vision models perform on visual retrieval tasks and whether combining retrieval-based predictions with a VLM can improve classification accuracy on uncertain cases.

## Overview

This project explores three main components:

1. **Visual Feature Extraction:** Benchmarking pretrained vision models to generate image embeddings.
2. **Similarity Search:** Implementing exact and approximate nearest-neighbor retrieval using FAISS.
3. **Hybrid AI Agent:** Combining similarity-based predictions with a Vision-Language Model to handle uncertain predictions.

Experiments were conducted using the **Oxford-IIIT Pet dataset**, containing images from 37 pet breeds.

## Architecture

```text
             Input Image
                  |
                  v
         Visual Feature Extraction
                  |
          +-------+-------+
          |       |       |
        ResNet50  CLIP  DINOv2
          |       |       |
          +-------+-------+
                  |
             Image Embeddings
                  |
                  v
             FAISS Index
                  |
          Top-K Similar Images
                  |
                  v
          Similarity-Based Voting
                  |
            Confidence Check
                  |
          +-------+-------+
          |               |
      High Confidence   Low Confidence
          |               |
          v               v
      Final Class     Qwen2-VL-2B
                          |
                          v
                    Final Prediction
```

## 1. Visual Embedding Benchmark

Three pretrained models were evaluated for image representation and similarity retrieval:

- **ResNet50:** CNN-based visual feature extraction.
- **CLIP ViT-B/32:** Vision-language image embeddings.
- **DINOv2-S:** Self-supervised visual representations.

### Retrieval Results

| Model | Recall@1 | mAP@10 |
|---|---:|---:|
| ResNet50 | 0.890 | 0.813 |
| CLIP ViT-B/32 | 0.700 | 0.493 |
| DINOv2-S | **0.929** | **0.849** |

DINOv2-S achieved the best retrieval performance in these experiments.

## 2. Similarity Search with FAISS

FAISS was used to perform efficient nearest-neighbor search over image embeddings.

Two indexing strategies were investigated:

- **IndexFlatIP:** Exact similarity search using inner product.
- **IndexIVFFlat:** Approximate nearest-neighbor search using an inverted file index.

Different `nprobe` configurations were evaluated to understand the trade-off between retrieval speed and search accuracy.

With `nprobe=4`, approximate search achieved approximately **99.33% recall** relative to exact search.

## 3. Robustness Experiments

The retrieval system was also evaluated under different image transformations:

- Gaussian blur
- Center cropping
- Grayscale conversion
- Image rotation

These experiments helped assess how visual transformations affect embedding quality and similarity retrieval.

Center cropping was particularly challenging for the retrieval system.

## 4. Hybrid Retrieval + VLM Agent

A hybrid agent was developed to combine similarity-based predictions with visual reasoning from a Vision-Language Model.

### Workflow

1. Retrieve the top 10 most similar images using FAISS.
2. Generate a prediction using similarity-weighted voting.
3. Evaluate prediction confidence.
4. If confidence is insufficient, invoke Qwen2-VL-2B.
5. Provide the VLM with the query image and the three candidate classes.
6. Use the VLM response to produce the final prediction.

The VLM is invoked selectively rather than for every query.

### Results

| Metric | Result |
|---|---:|
| kNN baseline accuracy | 92.6% |
| Hybrid agent accuracy | **94.8%** |
| VLM invocation rate | 14.3% |
| VLM accuracy on invoked cases | 78.3% |

The hybrid approach improved overall accuracy by **2.2 percentage points**, while invoking the VLM for only a subset of queries.

## 5. Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Deep Learning | PyTorch |
| Vision Models | ResNet50, CLIP, DINOv2 |
| Vision-Language Models | Qwen2-VL-2B |
| Vector Search | FAISS |
| Dataset | Oxford-IIIT Pet |
| Evaluation | Recall@1, mAP@10, Accuracy |

## 6. Key Takeaways

- Compared different pretrained visual representation models.
- Explored the impact of embedding quality on similarity retrieval.
- Implemented exact and approximate vector search with FAISS.
- Investigated retrieval robustness under image transformations.
- Built a hybrid retrieval and VLM-based prediction workflow.
- Evaluated the trade-off between accuracy and selective VLM invocation.

## 7. Limitations & Future Improvements

Potential next steps include:

- Evaluating the retrieval system on larger and more diverse image collections.
- Exploring more advanced embedding models.
- Optimizing FAISS indexing for large-scale image retrieval.
- Improving confidence estimation and VLM invocation strategies.
- Extending the system toward natural-language image search and more general visual queries.

## 8. Repository Contents

```text
.
├── visual_search_vlm_agent.ipynb
└── README.md
```

The notebook contains the experiments, model comparisons, retrieval evaluation, robustness tests, and hybrid agent implementation.

---

**Author:** Soukaina Amehri  
**Field:** Data Science & Engineering | Computer Vision | AI Agents
