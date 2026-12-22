---
layout: about
title: About
permalink: /

profile:
  align: right
  image: xiao_zhang.jpg
  image_root: true
  image_circular: false
  more_info: >
    <p><strong>Xiao Zhang</strong> &nbsp;章潇</p>
    <p>Computational linguist</p>
    <p>Postdoctoral researcher</p>
    <p><a href="https://www.uu.nl/en/research/ai-labs/national-policelab-ai">National Police Lab AI</a></p>
    <p><a href="https://www.uu.nl/en">Utrecht University</a></p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: true
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I study meaning in language models: how to give it a form that can be checked, and how to tell when a model gets it wrong. I started in semantic parsing, mapping text to formal meaning representations. I now ask the same questions of large language models in general, from what they know and how consistently they reason to whether they can stay in character in a game. At the National Police Lab AI, I turn scattered, multilingual crime reporting into structured case records that the police can use.

## Research

<div class="research">
  <div class="research-card research-feature">
    <a class="research-figure" href="https://npcbank.org/blog-introducing-npcbank.html">
      <img src="{{ '/assets/img/npcbank/capabilities.webp' | relative_url }}" width="640" height="640" alt="The NPCBank capability map: what a character should preserve, and what should follow its state." loading="lazy">
    </a>
    <div class="research-body">
      <h3>NPCBank, the Non-Player Character Bank</h3>
      <p>Between a model that talks and a character that lives, the distance is still wide. I built NPCBank to measure it: every case states what a reply must change and what it must preserve, with the evidence for both open to inspection. The paper will appear at ICLR 2027.</p>
      <div class="post-links">
        <a href="https://npcbank.org">npcbank.org &#8599;</a>
        <a href="https://arxiv.org/abs/2612.28679">Paper &#8599;</a>
        <a href="https://npcbank.org/blog-introducing-npcbank.html">Read the introduction &#8599;</a>
        <a href="{{ '/blog/2026/curse-of-knowledge-in-role-play/' | relative_url }}">The curse of knowledge</a>
      </div>
    </div>
  </div>
  <div class="research-card">
    <h3>What models know</h3>
    <p>Whether large language models can operate on knowledge rather than merely recognise it: ontologies, systematic coverage, retrieval, and reasoning that stays consistent.</p>
    <ul class="research-works">
      <li><a href="https://doi.org/10.1016/j.websem.2026.100886">OntoURL</a> <span>Journal of Web Semantics 2026</span></li>
      <li><a href="https://aclanthology.org/2026.findings-acl.548/">KnowledgeBerg</a> <span>Findings of ACL 2026</span></li>
      <li><a href="https://arxiv.org/abs/2503.02670">Reasoning consistency</a> <span>AACL-IJCNLP 2026</span></li>
    </ul>
  </div>
  <div class="research-card">
    <h3>Meaning made explicit</h3>
    <p>Neural parsing into Discourse Representation Structures, across languages and modalities, and the challenge sets that show where parsers fall over.</p>
    <ul class="research-works">
      <li><a href="https://arxiv.org/abs/2610.13896">Structural automata</a> <span>arXiv 2026</span></li>
      <li><a href="https://aclanthology.org/2025.cl-1.7/">Taxonomical parsing</a> <span>Computational Linguistics 2025</span></li>
      <li><a href="https://aclanthology.org/2025.iwcs-main.5/">Retrieval-augmented parsing</a> <span>IWCS 2025</span></li>
      <li><a href="https://doi.org/10.1145/3746027.3755444">Tombstone inscriptions</a> <span>ACM Multimedia 2025</span></li>
    </ul>
  </div>
</div>

<p class="research-more"><a href="{{ '/publications/' | relative_url }}">All publications</a></p>

<!-- lists -->

## Background

<div class="timeline">
  <div class="timeline-item">
    <div class="timeline-when">2026 &ndash; now</div>
    <div class="timeline-what">
      <h3>Postdoctoral researcher &middot; <a href="https://www.uu.nl/en">Utrecht University</a></h3>
      <p><a href="https://www.uu.nl/en/research/ai-labs/national-policelab-ai">National Police Lab AI</a> and the <a href="https://uu-nlp.github.io/">NLP group</a>, with <a href="https://www.florisbex.com/">Floris Bex</a>, <a href="https://www.uu.nl/staff/AGatt">Albert Gatt</a> and <a href="https://www.tudelft.nl/en/staff/j.p.mense/">Jelte Mense</a> (TU Delft). Information extraction from multilingual crime news, with small language models that run on police hardware.</p>
    </div>
  </div>
  <div class="timeline-item">
    <div class="timeline-when">2022 &ndash; 2026</div>
    <div class="timeline-what">
      <h3>PhD, Computational Linguistics &middot; <a href="https://www.rug.nl/">University of Groningen</a></h3>
      <p>Supervised by <a href="https://www.rug.nl/staff/johan.bos/?lang=en">Johan Bos</a> and <a href="https://www.let.rug.nl/gosse/">Gosse Bouma</a>. Defence in February 2027.</p>
    </div>
  </div>
  <div class="timeline-item">
    <div class="timeline-when">2020 &ndash; 2022</div>
    <div class="timeline-what">
      <h3>MSc, Computer Science &middot; <a href="https://www.universiteitleiden.nl/en">Leiden University</a></h3>
      <p>Supervised by <a href="https://www.universiteitleiden.nl/en/staffmembers/suzan-verberne">Suzan Verberne</a>.</p>
    </div>
  </div>
  <div class="timeline-item">
    <div class="timeline-when">2016 &ndash; 2020</div>
    <div class="timeline-what">
      <h3>BEng, Information Engineering &middot; <a href="https://en.xjtu.edu.cn/">Xi'an Jiaotong University</a></h3>
    </div>
  </div>
</div>

## What I want to build

Language models that can be held to what they say: that keep track of state, stay consistent when pushed, and know what is true in a world that keeps changing. Game characters are my favourite test, because players find every seam. In the longer run I would like structured world models and language models to stop being treated as rival approaches.

I am always glad to hear from people working on language model evaluation, neuro-symbolic systems or intelligent characters, in academia or industry. The best way to reach me is <a href="mailto:{{ site.data.socials.email }}">email</a>.
