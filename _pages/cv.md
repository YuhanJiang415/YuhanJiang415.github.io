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
* Geospatial Artificial Intelligence (GeoAI)
* Spatial reasoning of large language models (LLMs)
* Trustworthy GeoAI: reliability, fairness and explainability

Education
======
* **Ph.D. candidate**, Technical University of Munich, Sept. 2024 – present
  * Chair of Cartography and Visual Analytics, School of Engineering and Design
  * Supervisor: Prof. Dr.-Ing. Liqiu Meng (TUM); Mentor: Dr.-Ing. Peng Luo (University of Iowa & MIT Senseable City Lab)
* **Doctoral candidate**, EIT Urban Mobility Doctoral Training Network (DTN), Jul. 2025 – present
  * Programme of the European Institute of Innovation and Technology (EIT)
  * DTN@TUM: International Graduate School of Science and Engineering
  * Components: Innovation & Entrepreneurship, Intercultural Leadership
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
* **Reliability and Fairness of GeoAI under Distribution Shift**, 2026 – present
  * *Risk-controlled LLM decisions*: investigating whether option probabilities of "System One" decision models can ground risk-controlled decisions (conformal risk control, Learn then Test) on disaster and satellite data, where the guarantees break down for unseen events and regions, and how to make them shift-aware.
  * *Environmental embeddings and group mobility*: examining how geospatial foundation-model embeddings (AlphaEarth) encode the drivers of origin–destination flows across age and gender groups, separating within-group gains from cross-group transfer.

* **Spatial Reasoning and Memory in LLMs**, 2025 – present
  * *Lost in Aggregation*: built a multi-scale benchmark (1,050 mazes; 90 OpenStreetMap routes in three cities) showing that LLMs answer isolated junction questions correctly but fail to assemble complete routes (arXiv:2606.22219; under review, CaGIS).
  * *LLM-MapRepair* (2025 – 2026): developed a framework for LLM agents to build and repair navigation graphs through version-controlled edits (published, ACL 2026).

* **Multi-Agent Systems for Explainable and Ethical GeoAI**, 2026
  * Designed a multi-agent framework to audit latent ethical risks of GeoAI models in Earth observation (major revision, ISPRS JPRS).
  * Co-developed GeoXAI-Agent, a multi-agent system that turns model attributions into audited, role-specific explanations (under review, KBS).

* **Hiking Behavior Patterns**, 2024 – 2025
  * Supervisors: Prof. Liqiu Meng, Dr. Peng Luo
  * Developed a dataset from user-generated GPS, imagery and textual data to model hiking patterns and assess ecological footprints for sustainability research.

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
