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
  display: grid;
  grid-template-columns: 190px minmax(0, 1fr);
  column-gap: 24px;
  align-items: start;
  padding: 20px 0;
}

.timeline-date {
  text-align: center;
  padding-top: 3px;
}

.timeline-content {
  min-width: 0;
  overflow-wrap: break-word;
}

.timeline-item + .timeline-item {
  border-top: 1px solid var(--global-divider-color);
}

.timeline-title {
  font-size: 1.1rem;
  font-weight: 700;
  line-height: 1.4;
  margin-bottom: 10px;
}

.timeline-item ul {
  padding-left: 20px;
  margin-bottom: 0;
  list-style-type: circle;
}

.timeline-item li {
  margin-bottom: 4px;
}

/* Responsive layout for mobile devices */
@media (max-width: 576px) {
  .timeline-item {
    grid-template-columns: 1fr;
    row-gap: 12px;
  }

  .timeline-date {
    text-align: left;
  }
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
            Advised by Prof. <a href ="https://fp.jaist.ac.jp/public/Default2.aspx?id=525&l=0" target="_blank" rel="noopener noreferrer">NGUYEN, Minh Le</a>
          </li>
          <li>
            Thesis: Evaluating Temporal Reasoning Robustness In Large Language Models Via Anchoring Density Control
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
            Advised by Prof. <a href ="https://fp.jaist.ac.jp/public/Default2.aspx?id=525&l=0" target="_blank" rel="noopener noreferrer">NGUYEN, Minh Le</a>
          </li>
          <li>
            Thesis: A study of bridge the connection of open-domain and task-oriented dialogue system
          </li>
          <li>Top 25% of master's students</li>
        </ul>

      </div>
    </div>

    <!-- Bachelor's Degree -->
    <div class="row timeline-item">

      <div class="col-md-3 mb-2">
        <span class="date-badge">SEP 2013 – JUN 2017</span>
      </div>

      <div class="col-md-9">

        <div class="timeline-title">
          Yantai University – B.S. in Computer Science
        </div>

        <ul>
          <li>Advised by: Kong, Fanru, Ph.D.</li>
          <li>Thesis: Your thesis title</li>
          <li>Graduate with Cum Laude</li>
        </ul>

      </div>
    </div>

  </div>
</div>

<div class="card profile-card mt-3 mb-4">
  <div class="card-body">

    <h2 class="card-title">Work Experience</h2>

  <!-- Industry Experience -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">JUL 2022 – SEP 2023</span>
      </div>
      <div class="timeline-content">
        <div class="timeline-title">
          AI Research Algorithm Engineer
        </div>
        <ul>
          <li>
            <a href="https://www.iflytek.com/"
              target="_blank"
              rel="noopener noreferrer">iFLYTEK</a>,
            Hefei, China
          </li>
          <li>Research and development of Natural Language Processing algorithms</li>
          <li>AI-powered educational systems, automated assessment, recommendation, and diagnostic analysis</li>
          <li>Semantic similarity and information retrieval</li>
        </ul>
      </div>
    </div>

  <!-- #region Research Ethics TA -->
    <!-- Research Ethics TA -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">OCT 2026 – PRESENT</span>
      </div>
      <div class="timeline-content">
        <div class="timeline-title">
          Teaching Assistant
        </div>
        <ul>
          <li>Research Ethics for AI/Humans II</li>
          <li>Instructor: Assoc. Prof. <a href ="https://morima.asia/" target="_blank" rel="noopener noreferrer">Mori, Masaki</a></li>
          <li>Teaching support, course material preparation, and report assessment</li>
          <li>Japan Advanced Institute of Science and Technology (JAIST)</li>
        </ul>
      </div>
    </div>
  <!-- #endregion -->

    <!-- Innovation TA -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">APR 2024 – JUL 2024</span>
      </div>
      <div class="timeline-content">
        <div class="timeline-title">
          Teaching Assistant
        </div>
        <ul>
          <li>Innovation Theory and Methodology for Social Competencies</li>
          <li>Instructor: Prof. <a href ="https://fp.jaist.ac.jp/public/Default2.aspx?id=19&l=1" target="_blank" rel="noopener noreferrer">Fujinami, Tsutomu</a></li>
          <li>Facilitated interdisciplinary and intercultural teamwork</li>
          <li>Japan Advanced Institute of Science and Technology (JAIST)</li>
        </ul>
      </div>
    </div>

        <!-- Japanese Language TA -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">APR 2024 – PRESENT</span>
      </div>
      <div class="timeline-content">
        <div class="timeline-title">
          Teaching Assistant
        </div>
        <ul>
          <li>Japanese Language Course</li>
          <li><a href ="https://niea.iki-iki-nomi.net/" target="_blank" rel="noopener noreferrer">Nomi International Exchange Association</a></li>
          <li>Japanese language education for international students and staff</li>
          <li>Japan Advanced Institute of Science and Technology (JAIST)</li>
        </ul>
      </div>
    </div>

    
    <!-- IT Help Desk -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">APR 2025 – PRESENT</span>
      </div>
      <div class="timeline-content">
        <div class="timeline-title">
          IT Help Desk Staff (Part-time)
        </div>
        <ul>
          <li><a href ="https://www.jaist.ac.jp/cii/" target="_blank" rel="noopener noreferrer">Center for Information Infrastructure</a></li>
          <li>Technical support, IT troubleshooting, and campus computing services</li>
          <li>Japan Advanced Institute of Science and Technology (JAIST)</li>
        </ul>
      </div>
    </div>

  <!-- Peer Counselor -->
  <div class="timeline-item">
    <div class="timeline-date">
      <span class="date-badge">OCT 2026 – PRESENT</span>
    </div>

    <div class="timeline-content">
      <div class="timeline-title">
        Peer Counselor
      </div>

      <ul>
        <li>Student Peer Counseling Service (学生によるなんでも相談室)</li>

        <li>
          Supervisor: Assoc. Prof.
          <a href="https://fp.jaist.ac.jp/public/Default2.aspx?id=630&l=0"
            target="_blank"
            rel="noopener noreferrer">Sasaki, Megumi</a>
        </li>

        <li>
          Provide peer-based consultation on academic studies,
          research activities, and seminar participation.
        </li>

        <li>
          Support students in navigating academic challenges
          and adjusting to university life.
        </li>

        <li>
          Japan Advanced Institute of Science and Technology (JAIST)
        </li>
      </ul>
    </div>
  </div>

    

  </div>
</div>