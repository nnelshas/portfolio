---
layout: about
title: about
permalink: /
subtitle: >
  Robotics PhD Candidate · Georgia Tech &nbsp;|&nbsp;
  <a href="mailto:nshah@gatech.edu">nshah@gatech.edu</a> &nbsp;|&nbsp;
  NSF-GRFP Fellow

profile:
  align: right
  image: meLinked.jpg
  image_circular: false
  more_info: >
    <p><i class="fa-solid fa-location-dot"></i> Atlanta, GA</p>
    <p><i class="fa-solid fa-envelope"></i> <a href="mailto:nshah@gatech.edu">nshah@gatech.edu</a></p>
    <p><i class="fa-brands fa-linkedin"></i> <a href="https://linkedin.com/in/neelshah8" target="_blank">neelshah8</a></p>
    <p><i class="fa-solid fa-file-pdf"></i> <a href="/portfolio/resume/">Resume</a></p>

selected_papers: false
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

I’m a **Robotics PhD candidate at Georgia Tech** (NSF-GRFP Fellow, graduating May 2028). I build **real-time sensing and control systems on real hardware**, combining control theory, physical sensors, and machine learning. My thesis applies this to monitoring and controlling metal 3D printing. Recently, I built an on-device AI audio system for AR glasses as an intern at **Meta Reality Labs**, and my team, **AI of Sauron**, finished in the **top 5 at the 2026 AI Grand Prix** drone racing finals with [**Sulimo**](https://github.com/AIofSauron/sulimo), the autonomy stack we built and open-sourced.

---

### Research Highlights

<div class="row mt-2 mb-3">
  <div class="col-sm-4">
    <div class="card p-3 h-100" style="border-top: 3px solid var(--global-theme-color);">
      <h6><strong><i class="fa-solid fa-wave-square"></i> Adaptive Control</strong></h6>
      <p class="small mb-0">Controllers that <strong>tune themselves online</strong> to steer nonlinear systems with long delays, with stability proven mathematically (Lyapunov-based MRAC).</p>
    </div>
  </div>
  <div class="col-sm-4">
    <div class="card p-3 h-100" style="border-top: 3px solid var(--global-theme-color);">
      <h6><strong><i class="fa-solid fa-satellite-dish"></i> Multi-Physics Sensing</strong></h6>
      <p class="small mb-0">Three custom sensors (piezoelectric, triboelectric, optical) whose readings are <strong>fused</strong> into one reliable measurement, even under heavy noise.</p>
    </div>
  </div>
  <div class="col-sm-4">
    <div class="card p-3 h-100" style="border-top: 3px solid var(--global-theme-color);">
      <h6><strong><i class="fa-solid fa-flag-checkered"></i> Top-5 AI Grand Prix Finish</strong></h6>
      <p class="small mb-0">As <strong>Team AI of Sauron</strong>, we built and open-sourced <a href="{{ '/projects/ai_grand_prix_drone_racing/' | relative_url }}">Sulimo</a>, an autonomy stack that races a real quadcopter on only a camera and an IMU.</p>
    </div>
  </div>
</div>

---

### Selected Works

<p class="text-center" style="margin-top: -4px; margin-bottom: 1.2rem; opacity: 0.85;">
  <i class="fa-solid fa-circle-play" style="color: var(--global-theme-color);"></i>
  <strong>Hover any card to play a short demo</strong> · click for the full write-up.
</p>

<div class="projects">
  <div class="row row-cols-1 row-cols-md-3">
    {% assign sorted_projects = site.projects | sort: "importance" %}
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Neel Shah",
  "url": "https://nnelshas.github.io/portfolio/",
  "image": "https://nnelshas.github.io/portfolio/assets/img/meLinked.jpg",
  "jobTitle": "Robotics PhD Candidate",
  "affiliation": {
    "@type": "CollegeOrUniversity",
    "name": "Georgia Institute of Technology",
    "sameAs": "https://www.gatech.edu/"
  },
  "worksFor": {
    "@type": "CollegeOrUniversity",
    "name": "Georgia Institute of Technology"
  },
  "email": "mailto:nshah@gatech.edu",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Atlanta",
    "addressRegion": "GA",
    "addressCountry": "US"
  },
  "award": "NSF Graduate Research Fellowship (GRFP)",
  "knowsAbout": [
    "Robotics",
    "Sensor Fusion",
    "State Estimation",
    "Adaptive Control",
    "Autonomous Systems",
    "Perception"
  ],
  "sameAs": [
    "https://www.linkedin.com/in/neelshah8",
    "https://github.com/nnelshas",
    "https://scholar.google.com/citations?user=Aj9EktEAAAAJ"
  ]
}
</script>
