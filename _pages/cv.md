---
layout: page
permalink: /cv/
title: cv
description: Curriculum vitae
nav: true
nav_order: 4
---

<p class="cv-download-row">
  <a class="cv-download" href="/assets/pdf/cv.pdf" target="_blank" rel="noopener">View / download CV (PDF)</a>
</p>

<div class="cv-embed-wrap">
  <object class="cv-embed" data="/assets/pdf/cv.pdf" type="application/pdf" width="100%" height="900px">
    <p>Your browser cannot display embedded PDFs. <a href="/assets/pdf/cv.pdf">Download the CV (PDF)</a>.</p>
  </object>
</div>

<p class="cv-mobile-note">On mobile, use the button above to open or download the CV.</p>

<style>
  .post-header { display: none !important; }
  .cv-download-row { margin: 0 0 1.25rem; }
  .cv-download { display: inline-block; padding: 0.35rem 0.9rem; border: 1px solid var(--global-theme-color, #123c6b); border-radius: 4px; color: var(--global-theme-color, #123c6b); text-decoration: none; }
  .cv-download:hover { background: var(--global-theme-color, #123c6b); color: #fff; text-decoration: none; }
  .cv-embed { width: 100%; height: 900px; border: 1px solid rgba(128,128,128,0.3); border-radius: 4px; }
  .cv-mobile-note { display: none; opacity: 0.75; }
  @media (max-width: 575px) {
    .cv-embed-wrap { display: none; }
    .cv-mobile-note { display: block; }
  }
</style>
