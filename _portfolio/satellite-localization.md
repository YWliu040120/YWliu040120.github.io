---
title: "Hong Kong Satellite Payload Positioning"
collection: portfolio
permalink: /portfolio/satellite-localization/
---

## Satellite/UAV Image Localization

**Deep Space Exploration Laboratory · Mar 2026 - Aug 2026**  
**Technologies:** Python, PyTorch, Vision Transformers, image retrieval, local feature matching

This engineering project partitions Hong Kong orthophotos into a satellite gallery and synthesizes simulated UAV query images through cropping, rotation, and scaling. Regional-overlap annotations supervise a ViT-based retrieval model.

The system first retrieves the most relevant satellite image and then refines the location with feature correspondences between the query and retrieved candidates. On the project test set, it achieved **99% Recall@1** and a **median localization error of 1.09 basemap pixels**, while supporting on-board deployment and inference acceleration.
