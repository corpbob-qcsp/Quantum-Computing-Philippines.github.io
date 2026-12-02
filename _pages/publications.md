---
title: "Publications"
permalink: "/publications.html"
---

<style>
.pub-list { display: flex; flex-direction: column; gap: 1.2rem; margin-top: 1.5rem; }
.pub-card { display: flex; gap: 1.2rem; background: #fff; border: 1px solid #ece8f2; border-radius: 10px; padding: 1.1rem; }
.pub-cover { flex: 0 0 120px; }
.pub-cover img { width: 100%; border: 1px solid #ddd; border-radius: 3px; }
.pub-body { flex: 1; min-width: 0; }
.pub-type { font-size: 0.72rem; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: #dc3545; margin: 0 0 0.2rem; }
.pub-title { font-size: 1.15rem; font-weight: 700; margin: 0 0 0.2rem; }
.pub-sub { font-size: 0.9rem; color: #555; margin: 0 0 0.4rem; }
.pub-meta { font-size: 0.84rem; color: #888; margin: 0 0 0.6rem; }
.pub-desc { font-size: 0.94rem; line-height: 1.55; margin: 0 0 0.9rem; }
.pub-actions { display: flex; flex-wrap: wrap; gap: 0.6rem; }
@media (max-width: 575px) {
  .pub-card { flex-direction: column; align-items: center; }
  .pub-cover { flex: none; width: 140px; }
}
</style>

White papers and reports published by the Quantum Computing Society of the Philippines (QCSP). Each one has a summary page and a PDF you can download.

<div class="pub-list">
{% assign pubs = site.data.publications | sort: "date" | reverse %}
{% for p in pubs %}
<div class="pub-card">
  {% if p.cover %}
  <div class="pub-cover">
    <a href="{{site.baseurl}}{{ p.url }}"><img src="{{site.baseurl}}{{ p.cover }}" alt="Cover of {{ p.title }}"></a>
  </div>
  {% endif %}
  <div class="pub-body">
    <p class="pub-type">{{ p.type }}</p>
    <h2 class="pub-title"><a href="{{site.baseurl}}{{ p.url }}">{{ p.title }}</a></h2>
    {% if p.subtitle %}<p class="pub-sub">{{ p.subtitle }}</p>{% endif %}
    <p class="pub-meta">{{ p.date | date: "%-d %B %Y" }}{% if p.authors %} &middot; {{ p.authors }}{% endif %}{% if p.pages %} &middot; {{ p.pages }} pages{% endif %}</p>
    {% if p.description %}<p class="pub-desc">{{ p.description }}</p>{% endif %}
    <div class="pub-actions">
      <a class="btn btn-dark btn-sm" href="{{site.baseurl}}{{ p.url }}">Read the summary</a>
      {% if p.pdf %}<a class="btn btn-outline-dark btn-sm" href="{{site.baseurl}}{{ p.pdf }}" download>Download PDF</a>{% endif %}
    </div>
  </div>
</div>
{% endfor %}
</div>
