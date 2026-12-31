---
layout: default
title: LLMs and Handwritten Archival Documents
description: SETS project page.
---

<section class="hero">
  <h1>SETS: LLMs and Handwritten Archival Documents</h1>
</section>


<section id="about">
    <p>Preliminary work on the development of SETS began in the Spring of 2025 when the team was awarded a Propel grant from the Dean of Research at Stanford University. The Propel grant funded experiments to improve efficiency in learning from archival handwritten sources, a complex and time-consuming task that severely constrains the scope of research agendas. 

</section>
<section id="analyses">
  <h3 style="margin-top:0;">Experiments Completed December 2026</h3>
  <p>The Propel funded work launched us into a more refined set of experiments. The following page links to the details and analyses:</p>
  <ul>
    <li><a href="{{ '/preliminary-experiments/' | relative_url }}"><b>Preliminary Experiments Part I and Part II</b></a> — Part I is a question-answering exercise across 39 archival page images under two conditions: with and without expert guidance. Part II is a data-extraction exercise across 3 archival page images which includes three conditions: without guidance, with guidance, and with both guidance and a transcription</li>
  </ul>
</section>
<section id="phase-1">
      <h3 style="margin-top:0;">Foundational work, completed November 2025</h3>

   <p>We examined approaches to scaling the analysis of several archival images. This operationrequired defining: 1. the components of scholarly analysis;  and 2. the dimensions to be considered when designing evaluation metrics.</p>
</section>

<section id="outcomes">
  <h3 id="outcomes-title" style="margin-top:0;">Early Experiments</h3>

  <div class="card" aria-labelledby="outcomes-title">
    <!-- Mermaid diagram -->
    <div class="mermaid">
    flowchart LR
      A[1.1 Archival Document Analysis by Scholar] --> B[1.2 Image Pre-processing & Text Transcription]
      B --> C[1.3 Naive LLM Document Analysis]
      C --> D[1.4 Expert-guided LLM Document Analysis]
      D --> E[1.5 LLM Data Extraction]


      A1[Establishing sophisticated benchmark<br/>for archival document understanding]
      B1[Comparison of methods and models<br/>for document digitization]
      C1[Measure confidence, entropy, and accuracy<br/>on 21 information retrieval tasks<br/>across three frontier models]
      D1[Evaluate scholar-language model<br/>interaction on analysis tasks]
      E1[Structured per-traveler extraction<br/>across naive, guided, and<br/>guided + transcription phases]


      A -.-> A1
      B -.-> B1
      C -.-> C1
      D -.-> D1
      E -.-> E1

      style A fill:#e1f5fe
      style B fill:#f3e5f5
      style C fill:#e8f5e8
      style D fill:#fff3e0
      style E fill:#fce4ec

    </div>
    <p class="small"></p>
  </div>

<h4 id="outcomes-title" style="margin-top:0;">Propel Experiment 1.1: Handwritten Archival Source Analysis</h4>
<p>We propose a real-world benchmark based on an expert analysis of handwritten archival sources. We address the critique that most benchmarks test breadth over depth by assuming that AI and scholars will work in collaboration. We address concerns that current benchmarks do not adequately present real-world relevant tasks by testing with an actual use case employing actual source materials (see examples <a href="/archives/">here</a>), rather than artificial tasks or generated images. <a href="{{ '/preliminary-work/propel-1.1/' | relative_url }}">Read the report.</a></p>
<h4 id="outcomes-title" style="margin-top:0;">Propel Experiment 1.2: Image pre-processing</h4>
<p>For many archives professionally produced digital images do not exist. Rather, scholars often enter archives with their own digital camera and are permitted to photograph documents themselves under sufficient but not ideal lighting conditions. The images for this case study were acquired this way. We experiment with existing methods to improve machine-readability of photographed archival manuscripts. We arrive at: 1. a merely adequate expedient method and 2. a preferred method that is computationally costly. Further work will need to be done to improve upon this preferred method. <a href="{{ '/preliminary-work/propel-1.2/' | relative_url }}">Read the report.</a></p>
<h4 id="outcomes-title" style="margin-top:0;">Propel Experiment 1.3: Naive Handwritten archival Source Analysis</h4>
<p>This experiment measures how the models’ answers to a set of questions posed about 39 document images compare to the ground truth. For each image there were three runs across the frontier models: Claude Opus, GPT 5.2, Gemini 2.5 Pro, Gemini 3.1 Pro Preview, and Claude Opus with thinking. <a href="{{ '/preliminary-work/propel-1.3/' | relative_url }}">Read the report.</a> &middot; <a href="{{ '/preliminary-work/question-answering/' | relative_url }}">View analyses</a></p>
<h4 id="outcomes-title" style="margin-top:0;">Propel Experiment 1.4: Expert-directed Handwritten archival Source Analysis</h4>
<p>This experiment builds on 1.1 and 1.3 to complete a manual, close evaluation of how LLMs fare when provided with expert scholarly guidance. We ran this experiment over the same 39 handwritten archival source documents used in 1.3 and we evaluate the same range of LLMs’ responses to the 22 questions. The difference is that we provide the LLMs with guidance established in 1.1. <a href="{{ '/preliminary-work/propel-1.4/' | relative_url }}">Read the report.</a> &middot; <a href="{{ '/preliminary-work/question-answering/' | relative_url }}">View analyses</a></p>

<p>This experiment extends 1.3 and 1.4 from question answering to structured data extraction, asking models to populate a 9-field per-traveler schema (name, titles, dates, place of stay, family, origin, etc.) for three representative pages spanning page density (10, 18, and 37 travelers). Each (model, page) is run under three phases — naive, guided, and guided + transcription — for 10 runs each. <a href="{{ '/preliminary-work/data-extraction/' | relative_url }}">View analyses</a></p>
</section>


<section id="team" class="people" aria-labelledby="team-title">
  <h2 id="team-title">The Handwritten archival Source Analysis research team</h2>
  <div class="investigators">
    <div class="person">
      <span class="mug"><img src="{{ '/assets/images/people/ceserani-giovanna.webp' | relative_url }}" alt=""></span>
      <span class="name">Giovanna Ceserani</span>
      <span class="role">Principal Investigator</span>
      <span class="affiliation">Stanford University</span>
    </div>
    <div class="person">
      <span class="mug"><img src="{{ '/assets/images/people/coleman-nicole.jpg' | relative_url }}" alt=""></span>
      <span class="name">Nicole Coleman</span>
      <span class="affiliation">Independent</span>
    </div>
  </div>
  <div class="team">
    <div class="columns">
      <div class="person">
        <span class="mug"><img src="{{ '/assets/images/people/romano-allen.jpg' | relative_url }}" alt=""></span>
        <span class="name">Allen Romano</span>
        <span class="affiliation">Independent</span>
      </div>
      <div class="person">
        <span class="mug"><img src="{{ '/assets/images/people/mao-huijun.jpeg' | relative_url }}" alt=""></span>
        <span class="name">Huijun Mao</span>
        <span class="affiliation">Stanford University</span>
      </div>
      <div class="person">
        <span class="mug"><img src="{{ '/assets/images/people/ceserani-teresa.webp' | relative_url }}" alt=""></span>
        <span class="name">Teresa Ceserani</span>
        <span class="affiliation">Independent</span>
      </div>
    </div>
  </div>
  <div class="consultants">
    <h3>Consultants</h3>
    <div class="person">
      <span class="mug"><img src="{{ '/assets/images/people/Yang-Diyi.jpg' | relative_url }}" alt=""></span>
      <span class="name">Diyi Yang</span>
      <span class="affiliation">Stanford University</span>
    </div>
    <div class="person">
      <span class="mug"><img src="{{ '/assets/images/people/ahnert-sebastian.jpg' | relative_url }}" alt=""></span>
      <span class="name">Sebastian Ahnert</span>
      <span class="affiliation">Cambridge University</span>
    </div>
    <div class="person">
      <span class="mug"><img src="{{ '/assets/images/people/mauri-michele.jpg' | relative_url }}" alt=""></span>
      <span class="name">Michele Mauri</span>
      <span class="affiliation">Politecnico di Milano, DensityDesign</span>
    </div>
  </div>
</section>

<section id="references" aria-labelledby="references-title" class="section-spacer">
  <h2 id="references-title">References</h2>
  <ol class="refs">
    <li>Lee, Mina, Megha Srivastava, Amelia Hardy, et al. 2024. “Evaluating Human-Language Model Interaction.” https://arxiv.org/abs/2212.09746.</li>
    <li>Yue, Xiang, Yuansheng Ni, Kai Zhang, et al. 2024. “MMMU: A Massive Multi-Discipline Multimodal Understanding and Reasoning Benchmark for Expert AGI.” Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), June, 9556–67.</li>
  </ol>
</section>
