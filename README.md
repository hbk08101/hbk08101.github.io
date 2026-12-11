<style>
.cv-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #eaecef;
  margin-bottom: 24px;
}

.cv-header h1 {
  margin: 0;
  padding-bottom: 8px;
  font-size: 2em;
}

.language-switch {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
}

.language-switch button {
  background: none;
  border: none;
  padding: 6px 2px;
  cursor: pointer;
  color: #888;
  font-size: 14px;
  font-weight: 600;
}

.language-switch button.active {
  color: #0969da;
}

.language-switch button:hover {
  color: #0969da;
}
</style>

<div class="cv-header">
  <h1>Curriculum Vitae</h1>
  <div class="language-switch">
    <button id="btn-eng" class="active" onclick="switchLanguage('en')">ENG</button>
    <span>|</span>
    <button id="btn-kor" onclick="switchLanguage('ko')">KOR</button>
  </div>
</div>
<div id="cv-en" markdown="1">
# 👋 Hello! I'm Kim Hyeongbeom.
> **AI Researcher** specializing in Change Captioning | B.S. in Life Sciences & EECS

[GitHub](https://github.com/hbk08101) | [LinkedIn](https://www.linkedin.com/in/%ED%98%95%EB%B2%94-%EA%B9%80-328574410/)
📧 081007a@gmail.com / hbk08101@gm.gist.ac.kr | 📍 Gwangju, South Korea

---

## 🎓 Education

### **Hanyang University School of Law**
*Mar 2027 - Present*
* Currently pursuing a **J.D.** degree

### **Gwangju Institute of Science and Technology (GIST)**
*Feb 2019 – Aug 2025*
* **B.S., Double Major:** Life Sciences and Electrical Engineering & Computer Science
* **Minor:** AI Convergence
* **GPA:** 4.02 / 4.5 *(Graduated with Honors)*

### **Gwangju Science Academy (Specialized Academy for the Gifted; High School Equivalent)**
*Mar 2016 – Jan 2019*
* **Highlights:** 1 Year Early Admission, Outstanding R&E Grand Prize (Environmental Purification Project)
* **Leadership:** Student Council Treasurer

---

## 🔬 Experience

### **Research Staff** | ACSL Lab @ GIST
*Aug 2025 – Feb 2027*
* Conducted research on Change Captioning model benchmarks.
* Managed and performed extensive data collection and labeling tasks.

### **Intern** | AI Dept. @ KJ Bank
*Feb 2026 - Aug 2026*
* Conducted market research on domestic AI transformation.
* Designed PoC and MVP of several corporate AI hackathon ideas.

### **Research Intern** | ACSL Lab @ GIST
*Sep 2024 – Aug 2025*
* Conducted research on improving and extending Change Captioning methods.

---

## 📚 Publications

* 📄 **[C3-Bench: A Context-Aware Change Captioning Benchmark]**
  * *Co-author* | Published at **ECCV 2026**
<!--
* 📄 **[Your Large Vision-Language Model Already Knows How to Localize Changes]**
  * *Co-author* | Published at **ICLR 2027**
-->
---

## 💡 Tech Stack & Interests

| Category | Details |
| :--- | :--- |
| **Languages** | `Python` `C variants` `Java` `Bash` `SQL` |
| **AI & ML** | `AI Modeling` `Language Model` `Change Captioning` `Change Localization` |

---

<h2>📜 Languages & Certifications</h2>

<table>
  <thead>
    <tr>
      <th>Certificate</th>
      <th>Score</th>
      <th>Date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TOEIC</td>
      <td>870</td>
      <td>Mar 15, 2026</td>
    </tr>
    <tr>
      <td>TEPS</td>
      <td>407</td>
      <td>Jun 13, 2026</td>
    </tr>
    <tr>
      <td>JLPT</td>
      <td>N1</td>
      <td>Aug 18, 2026</td>
    </tr>
    <tr>
      <td>Engineer Information Processing</td>
      <td>Certified</td>
      <td>Dec 18, 2026</td>
    </tr>
    <tr>
      <td>Bigdata Analysis Engineer</td>
      <td>Certified</td>
      <td>Dec 18, 2026</td>
    </tr>
    <tr>
      <td>SQLD</td>
      <td>Certified</td>
      <td>Jun 19, 2026</td>
    </tr>
    <tr>
      <td>ADsP</td>
      <td>Certified</td>
      <td>Aug 28, 2026</td>
    </tr>
    <tr>
      <td>Korean History Proficiency Test</td>
      <td>Level 1</td>
      <td>Jun 5, 2026</td>
    </tr>
  </tbody>
</table>

</div>

<div id="cv-ko" markdown="1" style="display: none;">

<!-- 한국어 CV 전체 -->

</div>

<script>
function switchLanguage(lang) {
  document.getElementById('cv-en').style.display =
    lang === 'en' ? 'block' : 'none';

  document.getElementById('cv-ko').style.display =
    lang === 'ko' ? 'block' : 'none';

  document.getElementById('btn-eng').classList.toggle(
    'active', lang === 'en'
  );

  document.getElementById('btn-kor').classList.toggle(
    'active', lang === 'ko'
  );
}
</script>
