<h1 id="publications"></h1>

<div class="publications-intro">
  <h2>First or Corresponding Author</h2>
  <p class="publication-summary"><strong>As a first or corresponding author,</strong> I have published in journals including <em>Nature Communications</em>, <em>PLOS Medicine</em>, <em>Diabetes Care</em>, <em>International Journal of Epidemiology</em>, <em>American Journal of Epidemiology</em>, and <em>BMC Medicine</em>. My publications span mental health, multimorbidity, and healthcare services.</p>
  <p>
    <a href="https://scholar.google.com/citations?user=bbGBlQ0AAAAJ&hl=en&oi=ao" target="_blank" rel="noopener">Google Scholar</a>
    <span aria-hidden="true">·</span>
    <a href="https://www.researchgate.net/profile/Yanshang-Wang" target="_blank" rel="noopener">ResearchGate</a>
  </p>
</div>

<div class="publications">
  <ol class="bibliography publication-list">
    {% for link in site.data.publications.main %}
    <li class="publication-item">
      <article class="publication-card">
        <div class="publication-card__meta">
          {% if link.conference %}
          <span class="publication-venue">{{ link.conference }}</span>
          {% endif %}
          {% if link.year %}
          <span class="publication-year">{{ link.year }}</span>
          {% endif %}
          {% if link.notes %}
          <span class="publication-status">{{ link.notes }}</span>
          {% endif %}
        </div>

        <h3 class="publication-title">
          {% if link.page %}
          <a href="{{ link.page }}" target="_blank" rel="noopener">{{ link.title }}</a>
          {% else %}
          {{ link.title }}
          {% endif %}
        </h3>

        <div class="publication-authors">{{ link.authors }}</div>

      </article>
    </li>
    {% endfor %}
  </ol>
</div>
