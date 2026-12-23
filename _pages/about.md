---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
{% assign jmp = site.data.papers.working_papers | where: "id", "transparency" | first %}{% assign ssrn = jmp.links | where: "name", "SSRN" | first %}

<p>I am an applied behavioral and environmental economist and a research affiliate at the <a href="https://starlab.wcfia.harvard.edu/" target="_blank" rel="noopener noreferrer">STAR Lab</a> at <a href="https://www.harvard.edu/" target="_blank" rel="noopener noreferrer">Harvard University</a>. I <a class="black" href="https://www.linkedin.com/posts/begum-ozdemir-oluk-636b6799_i-am-happy-to-share-that-i-have-successfully-ugcPost-7443694344034902016-oFSE/" target="_blank" rel="noopener noreferrer">received</a> my PhD in Economics and Finance from the University of St. Gallen (<a href="https://www.unisg.ch/en/" target="_blank" rel="noopener noreferrer">HSG</a>) in 2026.</p>

<p>I study how consumers value firms' sustainability and social responsibility practices, using quasi-experimental methods and choice experiments.</p>

<h2>Working papers</h2>

{% for p in site.data.papers.working_papers %}{% assign main = p.links | where: "name", p.home_link | first %}<div class="home-paper">
<div><a href="{{ main.url }}" target="_blank" rel="noopener noreferrer">{{ p.title }}</a>{% if p.coauthors %}, with {{ p.coauthors }}{% endif %}</div>
{% if p.note %}<div>{{ p.note }}</div>{% endif %}
<div>{{ p.status }}, <span class="journal">{{ p.journal }}</span></div>
</div>
{% endfor %}

<h2>Updates</h2>

<dl class="dated">
<dt>Feb 2027</dt><dd>Presenting at the AERE sessions of the Eastern Economic Association Annual Conference, New York.</dd>
<dt>Dec 2026</dt><dd>New draft of my paper “<a class="black" href="{{ ssrn.url }}" target="_blank" rel="noopener noreferrer">Transparency of carbon-neutral labels</a>” available.</dd>
<dt>Oct 2026</dt><dd>Joined the <a class="black" href="https://starlab.wcfia.harvard.edu/people/begum-ozdemir-oluk" target="_blank" rel="noopener noreferrer">STAR Lab</a> at Harvard University as a research affiliate.</dd>
</dl>

<details class="previous">
<summary>Previous updates</summary>
<dl class="dated">
<dt>Apr 2026</dt><dd><a href="https://www.linkedin.com/feed/update/urn:li:activity:7450850230679498752/" target="_blank" rel="noopener noreferrer">Presented</a> <a href="/files/B_OzdemirOluk_HSG_Poster_2026.pdf" target="_blank" rel="noopener noreferrer">my research</a> at the HSG Academic Poster Session, HSG Responsibility &amp; Sustainability Services, University of St. Gallen, Switzerland.</dd>
<dt>Apr 2026</dt><dd><a href="/files/B_OzdemirOluk_JMP_slides.pdf" target="_blank" rel="noopener noreferrer">Presented</a> at the Institute of Responsible Innovation, Sustainability and Energy (RISE), University of St. Gallen, Switzerland.</dd>
<dt>Jun 2025</dt><dd>Presented at the Annual Congress of the Swiss Society of Economics and Statistics (SSES), ETH Zurich, Switzerland.</dd>
<dt>Jun 2025</dt><dd>Presented at the JEEM/REE Workshop on Nonmarket Valuation, Bergen, Norway.</dd>
<dt>Jun 2025</dt><dd>Presented at the 30th Annual Conference of the European Association of Environmental and Resource Economists (EAERE), Bergen, Norway.</dd>
<dt>Jan 2025</dt><dd>Presented at the ETH Domain Conference: Social Sciences on Environment, Technology and Sustainability, Dubendorf, Switzerland.</dd>
<dt>Dec 2024</dt><dd>Presented at the School of Economics and Political Science (SEPS), University of St. Gallen, Switzerland.</dd>
<dt>Sep 2024</dt><dd>Presented at the Workshop on Experimental Economics for the Environment (EE4E), Bochum, Germany.</dd>
<dt>Sep 2024</dt><dd>Presented at the Eawag Symposium, Dubendorf, Switzerland.</dd>
<dt>Jul 2024</dt><dd>Presented at the 29th Annual Conference of the European Association of Environmental and Resource Economists (EAERE), Leuven, Belgium.</dd>
<dt>Jun 2024</dt><dd>Presented at the European Association of Environmental and Resource Economists (EAERE) Summer School: Data Science in Environmental Economics Research, Graz, Austria.</dd>
<dt>Jun 2024</dt><dd>Presented at the Monte Verità Conference on Sustainable Resource Use and Economic Dynamics (SURED), Ascona, Switzerland.</dd>
<dt>Mar 2024</dt><dd>Presented at the Department of Environmental Social Sciences (ESS) Colloquium, Eawag, Dubendorf, Switzerland.</dd>
<dt>Feb 2024</dt><dd>Presented at the Choice Experiment Clinics, VU Amsterdam, Netherlands.</dd>
<dt>Jan 2024</dt><dd>Presented at the Workshop on Empirical Methods in Energy Economics (EMEE), ETH Zurich, Switzerland.</dd>
<dt>Oct 2023</dt><dd>Presented at the Graduate Program in Economics and Finance PhD Day, University of St. Gallen, Switzerland.</dd>
</dl>
</details>
