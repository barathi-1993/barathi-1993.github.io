---
layout: page
title: CV
permalink: /cv/
description: Curriculum vitae of Barathi Subramanian.
nav: true
nav_order: 6
---

<style>
.cv-document-intro{max-width:1000px;margin:0 auto 1.5rem}
.cv-document-intro h2{margin:0 0 .4rem;font-size:clamp(1.55rem,3vw,2.1rem);letter-spacing:-.025em}
.cv-document-intro p{color:var(--global-text-color-light);line-height:1.7;margin:0 0 1.1rem}
.cv-document-actions{display:flex;align-items:center;flex-wrap:wrap;gap:.7rem;margin:0 0 1.2rem}
.cv-document-actions a{display:inline-flex;align-items:center;gap:.55rem;font-weight:650;text-decoration:none;border-radius:9px;padding:.72rem 1.08rem;min-height:44px}
.cv-document-actions .cv-download{background:var(--global-theme-color);color:#fff}
.cv-document-actions .cv-download:hover{filter:brightness(.94);color:#fff}
.cv-document-actions .cv-open{color:var(--global-theme-color);border:1px solid var(--global-theme-color)}
.cv-document-actions .cv-open:hover{background:var(--global-theme-color);color:#fff}
.cv-document-actions a:focus-visible{outline:2px solid var(--global-theme-color);outline-offset:3px}
.cv-document-viewer{max-width:1000px;margin:0 auto 1.5rem;border:1px solid var(--global-divider-color);border-radius:14px;overflow:hidden;background:var(--global-bg-color);box-shadow:0 8px 25px rgba(60,38,80,.06)}
.cv-document-viewer object{display:block;width:100%;height:min(85vh,1050px);min-height:620px;border:0}
.cv-document-fallback{padding:2rem;line-height:1.7;text-align:center}
@media(max-width:700px){.cv-document-viewer object{height:78vh;min-height:480px}.cv-document-actions a{flex:1;justify-content:center}.cv-document-intro{margin-bottom:1rem}}
</style>

{% comment %}Use the site's cache-busting filter so replacing the PDF invalidates cached links and embeds.{% endcomment %}
{% assign cv_document_url = '/assets/pdf/Barathi_Subramanian_CV.pdf' | relative_url | bust_file_cache %}

<div class="cv-document-intro">
  <h2>Barathi Subramanian</h2>
  <p>Curriculum vitae, including research experience, publications, technical skills, education and academic service.</p>
  <div class="cv-document-actions">
    <a class="cv-download" href="{{ cv_document_url }}" download="Barathi_Subramanian_CV.pdf" type="application/pdf"><i class="fa-solid fa-download" aria-hidden="true"></i>Download CV (PDF)</a>
    <a class="cv-open" href="{{ cv_document_url }}" target="_blank" rel="noopener noreferrer" type="application/pdf"><i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i>Open PDF</a>
  </div>
</div>

<div class="cv-document-viewer">
  <object data="{{ cv_document_url }}#view=FitH" type="application/pdf" aria-label="Barathi Subramanian curriculum vitae, five-page PDF">
    <div class="cv-document-fallback">
      <p>Your browser cannot display the PDF inline.</p>
      <p><a href="{{ cv_document_url }}" target="_blank" rel="noopener noreferrer">Open the full curriculum vitae</a>.</p>
    </div>
  </object>
</div>
