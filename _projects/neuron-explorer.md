---
layout: portfolio-single
title: "Neuron Explorer"
excerpt: "A steering-first explorer for the MLP neurons of Qwen3.5-4B: every neuron in a layer is pushed up and down, every rollout is kept, and the results are laid out over a 3D view of the model."
icon: "fas fa-project-diagram"
image: "/assets/img/portfolio/neuron-explorer-cover.jpg"
github: "https://github.com/AMANN-N/neuron-explorer"
---

<div class="notice--info" style="display: flex; flex-wrap: wrap; gap: 20px; align-items: center; background: #f0f7fd; border-left: 4px solid #007bff; padding: 1em;">
  <div>
    <span style="color: #6c757d; font-size: 0.9em; text-transform: uppercase; letter-spacing: 1px;">Type</span><br>
    <strong>Interpretability Research Tool</strong>
  </div>
  <div>
    <span style="color: #6c757d; font-size: 0.9em; text-transform: uppercase; letter-spacing: 1px;">Model</span><br>
    <strong>Qwen3.5-4B</strong>
  </div>
  <div>
    <span style="color: #6c757d; font-size: 0.9em; text-transform: uppercase; letter-spacing: 1px;">Tech Stack</span><br>
    <strong>PyTorch, vLLM, Python, JavaScript, UMAP</strong>
  </div>
</div>

![Neuron Explorer](/assets/img/portfolio/neuron-explorer.jpg)

## Overview

Neuron Explorer studies what individual MLP neurons in an LLM do by **steering** them: each neuron is pushed up and down on a set of prompts, every steered rollout is kept, and the effects are compared against random-direction controls. An interactive explorer then lays the results out over a 3D view of the model.

## Key Features

- **Steering sweeps** on a GPU pod: per-neuron activation statistics, then steered generations at several doses (scaled to the residual-stream norm), with random-direction controls to tell real effects from noise.
- **Map view** of the model's layers in perspective, one point per neuron, with steer-lens and logit-lens previews on hover.
- **Ranked list** of neurons by how distinctive their steered outputs are, plus search over the lenses and a mode that runs your own text through the model to find the neurons that fire.
- **Neuron view** with steered rollouts per prompt and dose, a side-by-side multi-turn steered chat (−, 0, +), and its connections.
- **Embeddings view**: UMAP of a layer's rollouts, coloured by neuron, prompt, dose or kind.
- **Built-in agent**: a Claude chat connected to the explorer as an MCP server, which can read neurons, run the live model (steering, activations, ablations) and drive the views.

## Code

🔗 [View on GitHub](https://github.com/AMANN-N/neuron-explorer)
