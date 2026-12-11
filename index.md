---
layout: home-modern
---

<div class="hero-band"><section class="wrap hero" aria-labelledby="hero-title">
  <img class="hero-photo" src="{{ site.avatar | relative_url }}" alt="Portrait of Yanshang Wang" width="240" height="240">
  <div><p class="eyebrow">Social epidemiology · Health economics · Causal inference</p>
    <h1 id="hero-title">Yanshang Wang</h1>
    <p class="role">Research Fellow · <a href="{{ site.subaffiliation_link }}">Faculty of Brain Sciences</a>, <a href="{{ site.affiliation_link }}">UCL</a></p>
    <p class="lead">I combine epidemiology and econometrics to study aging, mental health and healthcare use with large-scale health data.</p>
    <div class="hero-links"><a class="button primary" href="{{ '/publications.html' | relative_url }}?v={{ site.time | date: '%Y%m%d%H%M' }}">Explore publications</a><a class="button" href="{{ site.cv_link | relative_url }}">Download CV</a><a class="button" href="mailto:{{ site.email }}">Email me</a></div>
    <div class="profile-links" aria-label="Academic profiles"><a href="{{ site.google_scholar }}">Google Scholar</a><a href="{{ site.orcid }}">ORCID</a><a href="{{ site.linkedin }}">LinkedIn</a><a href="{{ site.github_link }}">GitHub</a></div>
  </div>
</section></div>

<section class="wrap section about-grid" id="about">
  <div><p class="kicker">About</p><h2>Research that connects evidence with care</h2>
    <p>I am a Research Fellow at <a href="{{ site.affiliation_link }}">UCL</a> and completed my PhD at Peking University in 2025, where I trained in health economics and econometrics. My research brings together social epidemiology, causal inference and large-scale health data to study aging, mental health and healthcare use.</p>
    <p>At UCL, I work with electronic health records and longitudinal cohorts, including CPRD, ALSPAC, Connected Bradford and All of Us. I also collaborate with researchers at the Heidelberg Institute of Global Health on cross-country studies of aging, healthcare needs and costs. My methods include difference-in-differences, event studies and instrumental variables.</p>
  </div>
  <aside class="focus" aria-label="Research focus"><h3>Current focus</h3><ul><li>Aging and healthcare services</li><li>Mental health across the life course</li></ul></aside>
</section>

<section class="section tint" id="education"><div class="wrap"><p class="kicker">Education</p><h2>Academic background</h2>
  <div class="education-grid">
    <article><span class="education-years">2020–2025</span><h3>Ph.D.</h3><p>Peking University · China Center for Health Development Studies</p></article>
    <article><span class="education-years">2016–2020</span><h3>B.A.</h3><p>Tianjin Medical University · School of Public Health</p></article>
  </div>
</div></section>

<section class="section" id="research"><div class="wrap"><p class="kicker">Research</p><h2>Areas of interest</h2>
  <div class="research-grid">
    <article><span class="rule"></span><h3>Social epidemiology</h3><p>Using electronic health records and longitudinal cohorts to understand mental health, aging and healthcare use across populations.</p></article>
    <article><span class="rule"></span><h3>Health economics</h3><p>Applying econometrics and causal inference to evaluate health policies and the health and cost consequences of care.</p></article>
  </div>
</div></section>

<section class="wrap section" id="selected-publications"><div class="heading"><div><p class="kicker">Publications</p><h2>Recent publications</h2></div><a class="text-link" href="{{ '/publications.html' | relative_url }}?v={{ site.time | date: '%Y%m%d%H%M' }}">View all publications</a></div>
  <p class="publication-summary">As a first or corresponding author, I have published in journals including <em>Nature Communications</em>, <em>PLOS Medicine</em>, <em>Diabetes Care</em>, <em>International Journal of Epidemiology</em>, <em>American Journal of Epidemiology</em>, and <em>BMC Medicine</em>. My publications span mental health, multimorbidity, and healthcare services.</p>
  <div class="recent">{% for paper in site.data.publications.main limit:3 %}<article class="paper"><div class="paper-meta"><span>{{ paper.year }}</span><span>{{ paper.conference }}</span></div><h3><a href="{{ paper.page }}" rel="noopener" target="_blank">{{ paper.title }}</a></h3><p class="paper-authors">{{ paper.authors }}</p></article>{% endfor %}</div>
  <p class="note">Publication records on this site are added after review.</p>
</section>

<section class="section tint" id="contact"><div class="wrap contact-grid"><div><p class="kicker">Contact</p><h2>Let's connect</h2><p>Faculty of Brain Sciences, UCL<br>London, United Kingdom</p><a class="text-link" href="mailto:{{ site.email }}">{{ site.email }}</a>{% if site.email2 %}<br><a class="text-link" href="mailto:{{ site.email2 }}">{{ site.email2 }}</a>{% endif %}</div>
  <div class="wechat"><h3>HEpi Lab on WeChat</h3><p>Scan the QR code to follow the account.</p><details><summary>Show QR code</summary><img src="{{ site.wechat_qr | relative_url }}" alt="QR code for HEpi Lab on WeChat" width="320" height="108"></details></div>
</div></section>
