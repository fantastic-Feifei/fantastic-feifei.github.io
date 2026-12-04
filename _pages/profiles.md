---
layout: page
title: Profile
permalink: /profile/
description:
nav: true
nav_order: 1
---

<style>
  .profile-card {
    border: none;
    border-radius: 8px;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.12);
    margin-bottom: 24px;
  }

  .profile-card .card-body {
    padding: 28px;
  }

  .profile-card .card-title {
    color: var(--global-theme-color);
    font-weight: 400;
    margin-bottom: 24px;
  }

  .profile-card th {
    white-space: nowrap;
    width: 150px;
    vertical-align: top;
  }

  .profile-card .badge {
    background-color: var(--global-theme-color) !important;
    color: white;
    font-size: 0.8rem;
    padding: 6px 10px;
  }

  .date-badge {
  display: inline-block;
  background-color: var(--global-theme-color);
  color: #ffffff;
  font-size: 0.85rem;
  font-weight: 700;
  padding: 4px 8px;
  border-radius: 4px;
  text-transform: uppercase;
  white-space: nowrap;
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.18);
}

.timeline-item {
  padding: 20px 0;
}

.timeline-item + .timeline-item {
  border-top: 1px solid var(--global-divider-color);
}

.timeline-title {
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 12px;
}

.timeline-item ul {
  padding-left: 20px;
  margin-bottom: 0;
  list-style-type: circle;
}
</style>

<div class="card mt-3 mb-4">
  <div class="card-body">

    <h2 class="card-title">General Information</h2>

    <table class="table table-borderless mb-0">
      <tr>
        <th>Full Name</th>
        <td>Feifei Sun</td>
      </tr>
      <tr>
        <th>漢字　Katakana</th>
        <td>孫飛飛　ソンフィフィ</td>
      </tr>
      <tr>
        <th>Affiliation</th>
        <td>Japan Advanced Institute of Science and Technology (JAIST)</td>
      </tr>
      <tr>
        <th>Position</th>
        <td>Ph.D. Candidate</td>
      </tr>
      <tr>
        <th>Languages</th>
        <td>
          Chinese (Native)<br>
          English (TOEIC 915, TOEFL iBT 98)<br>
          Japanese (<a href="https://www.jlpt.jp/maintenance.html" target="_blank" rel="noopener noreferrer">JLPT N1</a>, intermediate)
        </td>
      </tr>
    </table>

  </div>
</div>


<div class="card mt-3 mb-4">
  <div class="card-body">

    <h2 class="card-title">Research Areas</h2>

    <p>
      My research primarily focuses on Natural Language
      Processing (NLP) and Artificial Intelligence (AI),
      with particular interests in Large Language Models (LLMs),
      temporal reasoning, reasoning robustness,
      and Explainable AI (XAI).
    </p>

    <p>
      I am also interested in interdisciplinary research,
      exploring how AI can be integrated with knowledge
      and methodologies from different scientific disciplines.
    </p>

  </div>
</div>


<div class="card profile-card mt-3 mb-4">
  <div class="card-body">

    <h2 class="card-title">Education</h2>

    <!-- Doctoral Degree -->
    <div class="row timeline-item">

      <div class="col-md-3 mb-2">
        <span class="date-badge">OCT 2023 – PRESENT</span>
      </div>

      <div class="col-md-9">

        <div class="timeline-title">
          Japan Advanced Institute of Science and Technology
          – Ph.D. in Information Science
        </div>

        <ul>
          <li>
            Advised by Prof. Minh Le Nguyen
          </li>
          <li>
            Thesis: <em>Your doctoral thesis title</em>
          </li>
          <li>
            Expected graduation: March 2027
          </li>
        </ul>

      </div>
    </div>

    <!-- Master's Degree -->
    <div class="row timeline-item">

      <div class="col-md-3 mb-2">
        <span class="date-badge">Apr 2020 – Jun 2022</span>
      </div>

      <div class="col-md-9">

        <div class="timeline-title">
          Japan Advanced Institute of Science and Technology
          – M.S. in Information Science
        </div>

        <ul>
          <li>
            Advised by Prof. Minh Le Nguyen
          </li>
          <li>
            Thesis: <em>Your master's thesis title</em>
          </li>
        </ul>

      </div>
    </div>

    <!-- Bachelor's Degree -->
    <div class="row timeline-item">

      <div class="col-md-3 mb-2">
        <span class="date-badge">START – END</span>
      </div>

      <div class="col-md-9">

        <div class="timeline-title">
          University Name – Bachelor's Degree
        </div>

        <ul>
          <li>Major: Your major</li>
          <li>Thesis: <em>Your thesis title</em></li>
        </ul>

      </div>
    </div>

  </div>
</div>