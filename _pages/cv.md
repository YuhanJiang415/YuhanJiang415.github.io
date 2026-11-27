---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<p><a href="/files/CV-Yuhan-Jiang.pdf" class="btn btn--primary">Download CV (PDF)</a></p>

Research interests
======
* Spatial reasoning and spatial memory in large language models (LLMs) and LLM agents
* Geospatial Artificial Intelligence (GeoAI) and visual analytics for urban mobility

Education
======
* **Ph.D. candidate**, Technical University of Munich, Sept. 2024 – present
  * Chair of Cartography and Visual Analytics, School of Engineering and Design
  * Supervisor: Prof. Dr.-Ing. Liqiu Meng (TUM); Mentor: Dr.-Ing. Peng Luo (University of Iowa & MIT Senseable City Lab)
* **Ph.D. candidate**, EIT Urban Mobility Doctoral Training Network (DTN), Jul. 2025 – present
  * DTN@TUM: International Graduate School of Science and Engineering
  * Components: Innovation & Entrepreneurship modules, Intercultural Skills & Leadership, International Placement, DTN Annual Forum
* **M.Eng.**, Wuhan University, Sept. 2021 – Jun. 2024
  * State Key Laboratory of Engineering in Surveying, Mapping and Remote Sensing (LIESMARS)
  * Major: Cartography and Geographic Information Engineering — average score 87.94/100
* **B.Eng.**, Wuhan University, Sept. 2017 – Jun. 2021
  * School of Remote Sensing and Information Engineering
  * Major: Remote Sensing Science and Technology — GPA 3.84/4.0 (top 7%)
* **Summer School**, Hong Kong Polytechnic University, Jun. 2019 – Jul. 2019
  * Department of Land Surveying and Geo-Informatics
  * Courses: Mobile GIS and Location-based Services; Spatial Big Data Analytics

Research experience
======
* **Risk-Controlled LLM Decisions for Geographic Tasks**, 2026 – present
  * Supervisors: Prof. Liqiu Meng, Dr. Peng Luo
  * Testing whether option probabilities from "System One" decision models support risk-controlled decisions (conformal risk control, Learn-then-Test) on disaster tweets, building-damage and satellite imagery, and whether the guarantees hold for unseen events and regions.

* **Spatial Reasoning and Memory in LLMs**, 2025 – present
  * Supervisors: Prof. Liqiu Meng, Dr. Peng Luo
  * *Lost in Aggregation*: a multi-scale diagnostic benchmark that localizes **where** LLMs get lost in spatial navigation, separating Fine (local passability), Meso (junction topology) and Macro (global goal direction) reasoning across 1,050 annotated mazes; also compares multimodal location inputs (image, coordinate, text, map) and proposes a hierarchical planning framework to improve performance (arXiv:2606.22219; journal version under review at CaGIS).
  * *LLM-MapRepair*: a framework for LLM agents to incrementally build and repair navigation graphs, keeping spatial memory coherent through version-controlled edits and impact-based corrections. Published at ACL 2026.

* **Hiking Behavior Patterns**, 2024 – present
  * Supervisors: Prof. Liqiu Meng, Dr. Peng Luo
  * Developing a dataset from user-generated GPS, imagery and textual data to model hiking patterns and assess ecological footprints for sustainability research.

* **Map Retrieval Intention Recognition**, 2021 – 2024
  * Supervisors: Prof. Jianya Gong, Prof. Zhipeng Gui
  * Drawing on user relevance feedback and geographic semantic guidance to improve retrieval accuracy and support the discovery of online geographic resources in an intention-driven way; hypergraph segmentation was employed to optimize the approach.
  * *OGC WMS Discovery Portal* (2021 – 2023): a web-based retrieval system for online geographic resources, supporting multimodal search and query of Web Map Services.

* **Spatial Analysis of COVID-19**, 2019 – 2021
  * Supervisor: Prof. Gang Xu
  * Quantified the spatial distribution patterns of COVID-19 cases in Wuhan from social media (Weibo) data, and analysed associations between case distribution and environmental factors.

Honors and awards
======
* **2024 – 2025**
  * International Cartographic Association (ICA) Scholarship
* **2021 – 2024 (Master's)**
  * Outstanding Master's Degree Graduates
  * The First Prize Academic Scholarship
  * Outstanding Postgraduate Student
  * Advanced Individual of Social Work
* **2017 – 2021 (Bachelor's)**
  * Outstanding Bachelor's Degree Graduates
  * National Encouragement Scholarship
  * Merit Student
  * The First Prize Scholarship

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Talks and conferences
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
  
Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
