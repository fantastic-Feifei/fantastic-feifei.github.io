---
layout: profile
permalink: /profile/
title: Profile
# description: Academic and Professional Background
nav: true
nav_order: 1
cv_pdf: /assets/pdf/feifeisun_CV.pdf
toc:
  sidebar: left
---

<style>
  /* Profile Page Width */

  body > .container {
    max-width: 1100px;
  }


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
    color: var(--global-hover-color);
    font-weight: 400;
    margin-bottom: 24px;
  }

  .profile-card th {
    white-space: nowrap;
    width: 150px;
    vertical-align: top;
  }

  .profile-card .badge {
    background-color: var(--personal-yellow) !important;
    color: white;
    font-size: 0.8rem;
    padding: 6px 10px;
  }

.date-badge {
  display: inline-block;
  width: 175px;
  box-sizing: border-box;
  text-align: center;
  background-color: var(--personal-yellow);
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

/* Computer Skills */

.skill-item {
  padding: 15px 0;
}

.skill-item + .skill-item {
  border-top: 1px solid var(--global-divider-color);
}

.skill-item ul {
  padding-left: 25px;
  margin: 0;
  list-style-type: circle;
}

.skill-item strong {
  font-weight: 500;
}
</style>

<div class="card profile-card mt-3 mb-4">
  <div class="card-body">
  <!-- #region General Information -->
    <h2 class="card-title" id="General Information">General Information</h2>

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
        <ul>
          <li>Chinese (Native)<br></li>
          <li>English (Intermediate,
            <a href="https://www.iibc-global.org/toeic/test/lr.html" target="_blank" rel="noopener noreferrer">TOEIC</a> 915,
          <a href="https://www.ets.org/toefl.html" target="_blank" rel="noopener noreferrer">TOEFL iBT</a> 98
          )<br></li>

          <li>Japanese (Intermediate, <a href="https://www.jlpt.jp/maintenance.html" target="_blank" rel="noopener noreferrer">JLPT N1</a>)<br></li>
        </ul>
          All listed language qualifications were achieved on the first attempt.
        </td>
      </tr>
    </table>
      </div>

</div>

<div class="card profile-card mt-3 mb-4">
  <div class="card-body">
  <!-- #region Research Areas -->
    <h2 class="card-title" id="Research Areas">Research Areas</h2>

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

    <h2 class="card-title" id="Education">Education</h2>

  <!-- #region Education -->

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

    <h2 class="card-title" id="Work Experience">Work Experience</h2>

  <!-- #region Industry Experience -->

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
          <li>Research and development of AI Education algorithms</li>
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

  <!-- #region Innovation TA -->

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

  <!-- #region Japanese Language TA -->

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

  <!-- #region IT Help Desk -->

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

  <!-- #region Peer Counselor -->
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
          Instructor: Assoc. Prof.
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

<!-- #region Honors, Awards & Scholarships -->

<div class="card profile-card mt-3 mb-4">
  <div class="card-body">

    <h2 class="card-title" id="Honors, Awards & Scholarships">Honors, Awards & Scholarships</h2>

  <!-- JAIST Scholarship M Program -->
  <div class="timeline-item">
    <div class="timeline-date">
      <span class="date-badge">APR 2021 – MAR 2022</span>
    </div>
    <div class="timeline-content">
      <div class="timeline-title">
        JAIST Scholarship M Program
      </div>
      <ul>
        <li>
          Japan Advanced Institute of Science and Technology
          (JAIST)
        </li>
        <li>
          Ranked among the top 25% of second-year
          master's students
        </li>
      </ul>
    </div>
  </div>

    <!-- JASSO Scholarship -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">OCT 2023 – MAR 2024</span>
      </div>
      <div class="timeline-content">
        <div class="timeline-title">
          JASSO Scholarship
        </div>
        <ul>
          <li>
            <a href="https://www.jasso.go.jp/en/"
              target="_blank"
              rel="noopener noreferrer">
              Japan Student Services Organization (JASSO)
            </a>
          </li>
          <li>
            Repayment exemption granted in recognition
            of outstanding academic performance
          </li>
        </ul>
      </div>
    </div>

    



    <!-- NLP2026 Poster Special Award -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">MAR 2026</span>
      </div>
      <div class="timeline-content">
        <div class="timeline-title">
          Poster Special Award
        </div>
        <ul>
          <li>
          <a href="https://anlp.jp/nlp2026/"
              target="_blank"
              rel="noopener noreferrer">
              The 32nd Annual Meeting of the Association
            for Natural Language Processing (NLP2026)
            </a>
          </li>
        </ul>
      </div>
    </div>

  </div>
</div>

<!-- #region Computer Skills -->

<div class="card profile-card mt-3 mb-4">
  <div class="card-body">

    <h2 class="card-title" id="Computer Skills">Computer Skills</h2>

    <!-- Programming Languages -->
    <div class="skill-item">
      <ul>
        <li>
          <strong>Programming Languages:</strong>
          <td>Python, C, C++, SQL, Java/C#, JavaScript</td>
        </li>
      </ul>
    </div>

    <!-- AI and Machine Learning -->
    <div class="skill-item">
      <ul>
        <li>
          <strong>AI & Machine Learning:</strong>
          PyTorch, TensorFlow, Hugging Face Transformers, Scikit-learn
        </li>
      </ul>
    </div>

    <!-- Data Analytics -->
    <div class="skill-item">
      <ul>
        <li>
          <strong>Data Analytics & Visualization:</strong>
          NumPy, Pandas, SciPy, Matplotlib, Seaborn
        </li>
      </ul>
    </div>

    <!-- Operating Systems -->
    <div class="skill-item">
      <ul>
        <li>
          <strong>Operating Systems:</strong>
          Windows, Linux
        </li>
      </ul>
    </div>

    <!-- Development Tools -->
    <div class="skill-item">
      <ul>
        <li>
          <strong>Development Tools:</strong>
          Git, GitHub, Docker, VS Code
        </li>
      </ul>
    </div>

    <!-- Academic Tools -->
    <div class="skill-item">
      <ul>
        <li>
          <strong>Academic Tools:</strong>
          LaTeX, Overleaf, BibTeX
        </li>
      </ul>
    </div>

    <!-- Web Development -->
    <div class="skill-item">
      <ul>
        <li>
          <strong>Web Development:</strong>
          HTML, CSS, Markdown, Jekyll
        </li>
      </ul>
    </div>

  </div>
</div>

<!-- #region Licenses & Certifications -->

<div class="card profile-card mt-3 mb-4">
  <div class="card-body">

    <h2 class="card-title" id="Licenses & Certifications">Licenses & Certifications</h2>

    <p class="qualification-note">
      All qualifications and test scores listed below were achieved on the first attempt.
    </p>

    <!-- TOEFL -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">Jan 2018</span>
      </div>

      <div class="timeline-content">
        <div class="timeline-title">
          TOEFL iBT
        </div>
        <ul>
          <li>Score: 98 / 120</li>
        </ul>
      </div>
    </div>

    <!-- JLPT -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">Jul 2019</span>
      </div>

      <div class="timeline-content">
        <div class="timeline-title">
          Japanese-Language Proficiency Test (JLPT N1)
        </div>
        <ul>
          <li>Highest certification level (N1)</li>
        </ul>
      </div>
    </div>

    <!-- TOEIC -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">Aug 2021</span>
      </div>

      <div class="timeline-content">
        <div class="timeline-title">
          TOEIC Listening & Reading
        </div>
        <ul>
          <li>Score: 915 / 990</li>
        </ul>
      </div>
    </div>

    

    <!-- Driving License -->

  <div class="timeline-item">
    <div class="timeline-date">
      <span class="date-badge">Mar 2024</span>
    </div>

    <div class="timeline-content">
      <div class="timeline-title">
        Japanese Driver's License
      </div>
      <ul>
        <li>普通自動車第一種運転免許</li>
      </ul>
    </div>
    </div>



  <!-- Guide Interpreter -->
  <div class="timeline-item">
    <div class="timeline-date">
      <span class="date-badge">JAN 2025</span>
    </div>

    <div class="timeline-content">
      <div class="timeline-title">
        Regional Licensed Guide Interpreter (Kanazawa)
      </div>
      <ul>
        <li>地域通訳案内士（金沢）</li>
      </ul>
    </div>
  </div>

  </div>
</div>

<!-- #region Physical Skills -->

<div class="card profile-card mt-3 mb-4">
  <div class="card-body">

    <h2 class="card-title" id="Physical Skills">Physical Skills</h2>

    <!-- Kyudo -->
    <div class="timeline-item">
      <div class="timeline-date">
        <span class="date-badge">OCT 2026</span>
      </div>

      <div class="timeline-content">
        <div class="timeline-title">
          Kyudo (Japanese Archery) – 3rd Dan
        </div>
        <ul>
          <li>
            <a href="https://www.kyudo.jp/"
              target="_blank"
              rel="noopener noreferrer">
              All Nippon Kyudo Federation
            </a>
          </li>
        </ul>
      </div>
    </div>

  </div>
</div>
