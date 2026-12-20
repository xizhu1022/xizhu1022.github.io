---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

# About Me {#about-me}

I am a Ph.D. candidate in <a href='http://cs.rutgers.edu/'>Computer Science</a> at <a href='http://www.rutgers.edu/'>Rutgers University</a>, working with Prof. <a href='https://people.cs.rutgers.edu/~dnm/'>Dimitris N. Metaxas</a>. Previously, I worked with Prof. <a href='http://www.yongfeng.me'>Yongfeng Zhang</a>. I was also a Research Scientist Intern at TikTok and an Applied Scientist Intern at Amazon. Before joining Rutgers, I received my M.E. and B.E. degrees from the <a href='http://en.ustc.edu.cn/'>University of Science and Technology of China (USTC)</a> and <a href='https://en.scu.edu.cn/'>Sichuan University (SCU)</a>, respectively, both in Computer Science.

My current research focuses on LLMs, agentic AI, and reinforcement learning, with a recent emphasis on self-evolution and recursive self-improvement (RSI). I also bring both research and industry experience in recommender systems, information retrieval, and graph machine learning.

<p style="color: black;">I am actively looking for <strong>full-time positions</strong> and <strong>research internships</strong> (Spring/Summer 2027), and would love to hear from you if there is a fit. My CV is available <a href='files/CV.pdf'>here</a> (Dec 2026).</p>

# 📝 Selected Publications {#selected-publications}

{% for section in site.data.publications %}
## {{ section.section }}
{% for paper in section.papers %}{% unless paper.hidden %}
{%- assign vp = paper.venue | split: "**" -%}
{%- if vp.size > 1 -%}
  {%- assign yr = paper.venue | split: ", " | last | remove: "." | strip -%}
  {%- assign venue = vp[1] -%}
  {%- unless venue contains yr -%}{%- assign venue = venue | append: " " | append: yr -%}{%- endunless -%}
  {%- if paper.venue contains "Findings" -%}{%- assign venue = venue | prepend: "Findings of " -%}{%- endif -%}
{%- else -%}
  {%- assign venue = paper.venue | remove_first: "In " -%}
  {%- assign lc = venue | slice: -1 -%}
  {%- if lc == "." -%}{%- assign n = venue.size | minus: 1 -%}{%- assign venue = venue | slice: 0, n -%}{%- endif -%}
{%- endif -%}
- **{{ paper.title }}**<br>{{ paper.authors | replace: "Xi Zhu", "<strong>Xi Zhu</strong>" }}<br><span class="pub-venue">{{ venue }}</span>{% for link in paper.links %} [[{{ link.name }}]]({{ link.url }}){% endfor %}
{% endunless %}{% endfor %}
{% endfor %}

# 📖 Education {#education}
- **Ph.D. Candidate**, 2024 - present, <a href='http://www.rutgers.edu/'>Rutgers University</a>, New Brunswick, NJ. <br>**Major:** <a href='https://cs.rutgers.edu'>Computer Science</a>   <br>**Advisor**: Prof. <a href='https://people.cs.rutgers.edu/~dnm/'>Dimitris N. Metaxas</a>

- **M.E. Student**, 2020 - 2023, <a href='http://en.ustc.edu.cn/'>University of Science and Technology of China (USTC)</a>, Hefei, China. <br>**Major:** <a href='https://saids.ustc.edu.cn'>Computer Science (Data Science)</a>   <br>**Advisors**: Prof. <a href='http://staff.ustc.edu.cn/~cheneh/'>En-Hong Chen (IEEE Fellow)</a> and Prof. <a href='http://staff.ustc.edu.cn/~tongxu/'>Tong Xu</a><br>**Affiliation**: <a href='https://bigdata.ustc.edu.cn/'>State Key Laboratory of Cognitive Intelligence</a>

- **B.E. Student**, 2016 - 2020, <a href='https://en.scu.edu.cn/'>Sichuan University (SCU)</a>, Chengdu, China. <br>**Major:** <a href='https://cs.scu.edu.cn'>Computer Science</a>

# 💻 Internship Experiences {#internship-experiences}
- **Research Scientist Intern**, TikTok, San Jose, CA, *May 2026 - August 2026* 

- **Applied Scientist Intern**, Amazon, Seattle, WA, *May 2025 - August 2025* 

- **Research Intern**, Alibaba, Hangzhou, China, *Dec 2021 - Nov 2023* 


# 🏫 Teaching Experiences {#teaching-experiences}
- **Teaching Assistant**, CS535: Pattern Recognition: Theory and Applications, Rutgers University, *2026 Fall*

- **Teaching Assistant**, CS527: Database System for Data Science, Rutgers University, *2025 Spring, 2026 Spring*

- **Teaching Assistant**, CS439: Introduction to Data Science, Rutgers University, *2024 Fall, 2025 Fall*

- **Teaching Assistant**, 11179.01: Web Information Processing and Application, University of Science and Technology of China, *2021 Fall*

# 🤝 Academic Service {#academic-service}
- Reviewer: ACM TOIS, IEEE TKDE, IEEE TNNLS
- PC Member: RecSys, WWW, KDD, SIGIR, NeurIPS, ICLR, EMNLP

# 🏅 Honors and Awards {#honors-and-awards}
- National Scholarship, *Dec 2019*
- Outstanding Undergraduate, *Jun 2020*
- Meritorious Winner of Mathematical Contest in Modeling (MCM), COMAP, *Apr 2019*
- First-class Freshman Academic Scholarship of USTC, *2020*
- First-class Comprehensive Scholarship of SCU, *2019*
- Second-class Comprehensive Scholarship of SCU (two times), *2017, 2018*
- Third Prize, National Undergraduate Mathematics Competition of China, *Dec 2017*
