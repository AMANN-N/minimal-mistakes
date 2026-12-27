---
layout: portfolio-single
title: "Member of Technical Staff at Temple"
excerpt: "Data Science & ML team at Temple, a brain-health wearable. Designing and training deep learning models on long, multimodal physiological time series, from research to production."
icon: "fas fa-brain"
weight: 0
github: ""
---

<div class="notice--info" style="display: flex; flex-wrap: wrap; gap: 20px; align-items: center; background: #f8f9fa; border-left: 4px solid #007bff; padding: 1em;">
  <div>
    <span style="color: #6c757d; font-size: 0.9em; text-transform: uppercase; letter-spacing: 1px;">Role</span><br>
    <strong>Member of Technical Staff, Data Science &amp; ML</strong>
  </div>
  <div>
    <span style="color: #6c757d; font-size: 0.9em; text-transform: uppercase; letter-spacing: 1px;">Company</span><br>
    <strong>Temple, Gurugram</strong>
  </div>
  <div>
    <span style="color: #6c757d; font-size: 0.9em; text-transform: uppercase; letter-spacing: 1px;">Dates</span><br>
    <strong>May 2026 - Present</strong>
  </div>
</div>

## Key Contributions

* Designed and trained a **~1M-parameter multimodal transformer** for long, irregularly sampled physiological time series: modality-specific tokenisers (strided and dilated CNN stems, learned time-attention over sparse signals), **masked cross-modal fusion** that stays robust when sensors drop out, and a dilated-convolution plus windowed-attention sequence model with learned relative position bias. It improved Cohen's κ by **46%** over the production model on held-out subjects.
* Added auxiliary per-modality and boundary losses and simulated sensor dropout so one architecture serves two sensing regimes. Earlier shipped a CNN and cross-attention model trained with focal, masked-predictive-coding and supervised-contrastive losses, served through ONNX.
* Designed controlled experiments to discover **novel biomarkers** in multimodal physiological signals, using spectral and time-frequency analysis, and validated candidates against lab-grade references such as EEG.
* Worked in the algorithms team on population-level models of recovery and other physiological markers, using personal and population baselines and robust handling of outliers and sensor noise.
* Orchestrated model inference in production within an event-driven pipeline that syncs data from the wearable to the backend and on to the app.

## Tech Stack

* ML: PyTorch, transformers, multimodal and time-series modelling, ONNX, Weights & Biases
* Signals: PPG, accelerometer, EEG
* Backend: Python, FastAPI, gRPC, event-driven pipelines
