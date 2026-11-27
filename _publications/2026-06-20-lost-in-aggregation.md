---
title: "Lost in Aggregation: A Multi-Scale Diagnostic Benchmark for LLM Spatial Navigation"
collection: publications
category: preprints
permalink: /publication/2026-06-20-lost-in-aggregation
excerpt: 'Not just whether LLMs fail at navigation, but where in the spatial-cognition pipeline they get lost. A multi-scale benchmark that separates Fine, Meso and Macro reasoning shows the barrier is cross-scale aggregation, not any single perceptual deficit.'
date: 2026-06-20
authors: '<b>Y. Jiang</b>, P. Luo, L. Meng'
thumbnail: 'publications/lost-in-aggregation.jpg'
venue: 'arXiv preprint arXiv:2606.22219'
paperurl: 'https://arxiv.org/abs/2606.22219'
note: 'Journal version (*Good in parts, lost in whole: Where LLM route planning breaks down*) under review at *Cartography and Geographic Information Science*. Project page and code: [yuhanjiang415.github.io/lost-in-aggregation](https://yuhanjiang415.github.io/lost-in-aggregation/)'
citation: '<b>Jiang, Y.</b>, Luo, P., &amp; Meng, L. (2026). &quot;Lost in Aggregation: A Multi-Scale Diagnostic Benchmark for LLM Spatial Navigation.&quot; <i>arXiv preprint</i> arXiv:2606.22219.'
---

Large language models (LLMs) are increasingly deployed as planners and assistants in tasks with inherent spatial structure, such as navigation and route planning, yet they remain brittle in sequential spatial reasoning. We ask not merely whether LLMs fail at navigation but where in the spatial-cognition pipeline they get lost. We introduce a multi-scale diagnostic benchmark that decomposes maze navigation into three cognitive levels drawn from human spatial cognition: Fine (local passability), Meso (junction topology), and Macro (global goal direction). We evaluate three instruction-tuned chat LLMs (GPT-4o, DeepSeek-V3, Llama-3.3-70B) on 1,050 topology-annotated mazes spanning seven sizes (3x3 to 30x30) and three difficulty tiers. The benchmark is organized as three modules. (i) Input acquisition: among four input formats, structured coordinate text is the most navigable, far surpassing rendered images. (ii) Multi-scale representation: end-to-end one-shot navigation collapses to near zero by 10x10 for every model, yet the same models respond to isolated single-level probes (Fine, Meso, Macro) at 30-75% far beyond that size. A multi-hot first-error analysis localizes failures to Meso junction choices (59%) and Fine perception (39%), with global direction almost never at fault (1%). The barrier is therefore the cross-scale aggregation of individually available competences over a long sequential plan, not any single perceptual deficit. (iii) Hierarchical route planning: delegating per-step execution to a deterministic walker and querying the LLM only at junctions, with an explicit cell-type prompt, lifts GPT-4o success by up to 92 points at mid sizes, but the same scaling wall re-emerges by 30x30. We release the benchmark, mazes, and code as a reusable diagnostic instrument for spatial reasoning in LLMs, available at https://yuhanjiang415.github.io/lost-in-aggregation/.
