---
layout: archive
title: "CV📄"
excerpt: "Profile"
permalink: /cv/
author_profile: true
redirect_from:
  - /cv
---

<div class="flexcontainer1">
  <div>
    <span><i>Download my:</i></span> <a href="https://github.com/user-attachments/files/34557841/Sudarshana_Sudheendra_Rao_Resume.pdf" onclick="trackOutboundLink(this);">
      <img class="bounce" height="100px" src="/images/resum.jpg" width="150px">
    </a>
  </div>
</div>

<style>
  .flexcontainer1 {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 20px;
  }
    .download-container {
    display: flex; /* Ensures content is in a row */
    align-items: center; /* Aligns text and image vertically */
    gap: 10px; /* Adds space between text and image */
  }
  .bounce {
    animation: bounce 1.5s infinite; /* Adjust '2s' to control speed */
  }
  @keyframes bounce {
    0%, 20%, 50%, 80%, 100% {
      transform: translateY(0);
    }
    40% {
      transform: translateY(-30px);
    }
    60% {
      transform: translateY(-15px);
    }
  }
</style>

Work Experience
==================
<div class="header-container">
  <a href="https://sudarshanasrao.github.io/achievements/">
    <button class="download-button">🏵️ Recognition 🏵️</button>
  </a>
</div>

<style>
.header-container {
  display: flex;
  align-items: center;       /* Vertical alignment */
  justify-content: space-between;  /* Header left, button right */
  margin-top: 10px;
  margin-bottom: 10px;
  flex-wrap: wrap;           /* Allows button to move below on small screens */
  gap: 10px;                 /* Space between header and button if wrapped */
  width: 100%;
}
.header-container h4 {
  margin: 0;
  font-size: 1rem;
}
/* Button Styles */
.download-button {
  border: 2px solid #000;
  padding: 6px 14px;      /* smaller padding */
  display: inline-flex;
  align-items: center;
  font-size: 14px;         /* smaller text */
  cursor: pointer;
  border-radius: 4px;
  background-color: transparent;
  color: black;
  font-weight: bold;
  transition: background-color 0.3s ease-in-out, border-color 0.3s ease-in-out, transform 0.2s;
}
.download-button:hover {
  background-color: #A9A9A9;
  color: white;
  border-color: #696969;
  transform: translateY(-3px);
}
.download-button:active {
  background-color: #696969;
  border-color: #696969;
  transform: translateY(2px);
  box-shadow: 0 2px #D3D3D3;
}
/* Responsive Styles */
@media (max-width: 600px) {
  .header-container {
    flex-direction: column;   /* Stack text and button vertically */
    align-items: flex-start;  /* Left-align everything */
  }
  .download-button {
    font-size: 14px;
    padding: 8px 16px;
  }
}
</style>

<div class="flexcontainer210">
  <div>
    <a href="https://www.liberateinc.com/" target="_blank" onclick="trackOutboundLink(this);">
      <img class="pulse" src="/images/Liberate.jpg" width="150px" height="150px">
    </a>
  </div>

 <div class="thumbnail-container210" onclick="openPopup210()">
    <img src="/images/Libjob.jpeg" class="thumbnail210">
    <span class="popup-icon210">&#x2197;</span>
</div>
</div>

<div id="popup210" onclick="closePopup210()">
    <div class="popup-content210" onclick="event.stopPropagation()">
        <span class="close-button210" onclick="closePopup210()">&times;</span>
        <img id="popupImage210" src="/images/Libjob.jpeg">
    </div>
</div>

<script>
    function openPopup210() {
        document.getElementById('popup210').style.display = 'flex';
    }
    function closePopup210() {
        document.getElementById('popup210').style.display = 'none';
    }
</script>

 <style>
    /* Flexcontainer styling for your main content */
    .flexcontainer210 {
        display: flex;
        flex-wrap: wrap;
        justify-content: space-between;
        align-items: flex-start;
    }
    /* Thumbnail and popup styling */
    .thumbnail-container210 {
        position: relative;
        display: inline-block;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail210 {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon210 {
        position: absolute;
        top: 10px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    /* Popup overlay */
    #popup210 {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    /* Popup content styling */
    .popup-content210 {
        position: relative;
        width: 535px;
        height: 535px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button210 {
        position: absolute;
        top: 35px;
        right: 5px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    /* Popup image styling */
    #popupImage210 {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
    /* Media query to ensure responsiveness */
    @media (max-width: 768px) {
        .flexcontainer210 {
            flex-direction: column;
            align-items: flex-start;
        }
        .thumbnail-container210 {
            align-self: flex-end;
        }
    }
</style>
### AI Agent Engineer at Liberate, Berkeley [March 2026-Present]
* Led the end-to-end implementation and production launch of an enterprise AI Transfer Agent, enabling customer go-live and activating **$10,000** in contracted revenue within my first quarter while integrating campaign tracking into DNC and disposition pipelines.
* Owned technical delivery for one of the largest U.S. insurance providers, building four repair-shop automation tools, post-call analytics pipelines, and **Retool** operational dashboards supporting **~2,000** AI-assisted calls per month **(~$20K/month in platform usage)**. Rapidly diagnosed and resolved production integration failures involving third-party APIs, endpoint changes, and schema evolution within **24 hours**.
* Served as the primary engineer for a strategic enterprise AI rollout, designing data ingestion pipelines, agentic SMS workflows, and platform migrations while identifying and remediating a critical PII compliance risk through a secure Python-based ingestion service delivered within 24 hours.
* Designed and built a multi-tenant observability platform in **NewRelic**, monitoring **150+** external API integrations across **30** enterprise tenants to proactively detect degraded services. The platform became part of the engineering observability toolkit and enabled leadership to accurately estimate third-party API usage and pricing for enterprise customer contracts.
* Prevented customer-facing production incidents by identifying platform workflow defects before release, coordinating cross-functional engineering teams, and leading rapid remediation during critical enterprise deployments and hypercare, ensuring uninterrupted production launches.
* Engineered and deployed production multi-agent voice workflows using **AWS Lambda**, **LangGraph**, and **Livekit** developing reusable tool adapters, SDKs, and prompts.
  
<div class="flexcontainer88cd">
  <div>
    <a href="https://eltropy.com/" target="_blank" onclick="trackOutboundLink(this);">
      <img class="pulse" src="/images/worklogo.png">
    </a>
  </div>

<div class="thumbnail-container4cd" onclick="openPopup4cd()">
    <img src="/images/ID.png" class="thumbnail4cd">
    <span class="popup-icon4cd">&#x2197;</span>
</div>
</div>

<div id="popup4cd" onclick="closePopup4cd()">
    <div class="popup-content4cd" onclick="event.stopPropagation()">
        <span class="close-button4cd" onclick="closePopup4cd()">&times;</span>
        <img id="popupImage4cd" src="/images/ID.png">
    </div>
</div>

<style>
    /* Flexcontainer styling for your main content */
    .flexcontainer88cd {
        display: flex;
        flex-wrap: wrap;
        justify-content: space-between;
        align-items: flex-start;
    }
    /* Thumbnail and popup styling */
    .thumbnail-container4cd {
        position: relative;
        display: inline-block;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail4cd {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon4cd {
        position: absolute;
        top: 10px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    /* Popup overlay */
    #popup4cd {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    /* Popup content styling */
    .popup-content4cd {
        position: relative;
        width: 535px;
        height: 535px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button4cd {
        position: absolute;
        top: 35px;
        right: 5px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    /* Popup image styling */
    #popupImage4cd {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
    /* Media query to ensure responsiveness */
    @media (max-width: 768px) {
        .flexcontainer88cd {
            flex-direction: column;
            align-items: flex-start;
        }
        .thumbnail-container4cd {
            align-self: flex-end;
        }
    }
</style>

<script>
    function openPopup4cd() {
        document.getElementById('popup4cd').style.display = 'flex';
    }
    function closePopup4cd() {
        document.getElementById('popup4cd').style.display = 'none';
    }
</script>
 
### AI Implementations Specialist, Forward Deployed Engineer at Eltropy, Santa Clara [December 2024-March 2026]
* **Personally selected** by the **CEO** for the Center of Excellence, recognizing flawless AI implementations and advanced expertise in delivering consultative onboarding and complex AI integrations across **35+** customer deployments, maintaining a **4.7/5** customer satisfaction score.
* Delivered tailored Videate-powered customer training that increased adoption by **20%**, and spearheaded internal AI enablement by training the organization and building Ask Eltropy, the internal AI chatbot.
* Managing **SaaS** customer implementation projects using **Jira**, **Confluence**, integrating **Voiceflow**, **AWS** (**S3** & **QuickSight**), **Pinecone**, and **Azure** for secure data storage and **RAG**-based **AI** (**GPT**) **agentic workflows**, ensuring **95%** on-time delivery.
* Developing and testing **API integrations** for core banking and marketing automation systems using **Postman**, ensuring seamless interoperability between financial services platforms and Eltropy’s Unified Conversations Platform.
* Collaborating with cross-functional teams and customers, leveraging **Gong**, **Salesforce CRM**, **Microsoft 365 (SharePoint)**, **Google Workspace**, **Atlassian Cloud**, and **Zoom Workplace** to resolve **90%** of technical challenges within **48 hours**.
 
<style>
    /* Flexcontainer styling for your main content */
    .flexcontainer88c {
        display: flex;
        flex-wrap: wrap;
        justify-content: space-between;
        align-items: flex-start;
    }
    /* Thumbnail and popup styling */
    .thumbnail-container4c {
        position: relative;
        display: inline-block;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail4c {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon4c {
        position: absolute;
        top: 10px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    /* Popup overlay */
    #popup4c {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    /* Popup content styling */
    .popup-content4c {
        position: relative;
        width: 535px;
        height: 535px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button4c {
        position: absolute;
        top: 35px;
        right: 5px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    /* Popup image styling */
    #popupImage4c {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
    /* Media query to ensure responsiveness */
    @media (max-width: 768px) {
        .flexcontainer88c {
            flex-direction: column;
            align-items: flex-start;
        }
        .thumbnail-container4c {
            align-self: flex-end;
        }
    }
</style>
  
<div class="flexcontainer88c">
  <div>
    <a href="https://sail.usc.edu/" target="_blank" onclick="trackOutboundLink(this);">
      <img class="pulse" src="/images/4951549.png">
    </a>
  </div>

<div class="thumbnail-container4c" onclick="openPopup4c()">
    <img src="/images/Letter_OPT_proof.jpg" class="thumbnail4c">
    <span class="popup-icon4c">&#x2197;</span>
</div>
</div>

<div id="popup4c" onclick="closePopup4c()">
    <div class="popup-content4c" onclick="event.stopPropagation()">
        <span class="close-button4c" onclick="closePopup4c()">&times;</span>
        <img id="popupImage4c" src="/images/Letter_OPT_proof.jpg">
    </div>
</div>

<script>
    function openPopup4c() {
        document.getElementById('popup4c').style.display = 'flex';
    }
    function closePopup4c() {
        document.getElementById('popup4c').style.display = 'none';
    }
</script>

### Student worker at the University of Southern California, Los Angeles [October 2022-December 2024]
🧑‍🔬_{August 2024-December 2024}_
* Researched and implemented **LLM** use cases in **Data Analytics** as a **Researcher**.
* Launched an **AI-powered app**, [**Data Visualization Assistant**](https://sudarshanasrao.github.io/portfolio/portfolio-1/), with **Anthropic’s Claude** (LLM) integration to facilitate user interaction with data.
* Developed a comprehensive end-to-end automated [**ETL pipeline**](https://sudarshanasrao.github.io/portfolio/portfolio-0/) of Steam video games data, created an interactive **Tableau sales dashboard** and deployed a **Python PyPI package**. 

🧑‍🏫_{January 2024-May 2024}_ 
* **Course Producer** for the **Database Systems (CSCI-585) course** in the [**Computer Science**](https://www.cs.usc.edu/){:target="_blank"} department under [**Prof. Saty**](https://www.linkedin.com/in/satychary/){:target="_blank"} [**Raghavachary's**](https://viterbi.usc.edu/directory/faculty/Raghavachary/Saty){:target="_blank"} guidance.
* Held office hours, mentored, and evaluated homework and exams for a class of **300+** students.

👷_{May 2023-August 2024}_ (**Disney** sponsored project)
* Researched and analyzed human interaction with a **Conversational AI agent** (Nobu) to improve its Automatic Speech Recognition (ASR) at the **S**ignal **A**nalysis and **I**nterpretation **L**aboratory (**SAIL** under [**SIPI**](https://minghsiehece.usc.edu/groups-and-institutes/sipi/){:target="_blank"}- **S**ignal and **I**mage **P**rocessing **I**nstitute).  
* Managed the interaction sessions (data collection) by assigning participants to the respective time slots.
* _Project_: Speech quality assessment for automatic speech recognition. 

🎧_{October 2022-May 2023}_ (**Apple** funded project)
* Worked at **SAIL** to annotate audio files using **Sonic Visualizer**.    
* These annotations will train a Machine Learning model to identify, classify, and filter out the noise in recorded conversations.
* Appeared at the Interspeech 2023 conference under the research paper title- "Understanding Spoken Language Development of Children with ASD Using Pre-trained Speech Embeddings".

<style>
    /* Flexcontainer styling for your main content */
    .flexcontainer88 {
        display: flex;
        flex-wrap: wrap;
        justify-content: space-between;
        align-items: flex-start;
    }
    /* Thumbnail and popup styling */
    .thumbnail-container4 {
        position: relative;
        display: inline-block;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail4 {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon4 {
        position: absolute;
        top: 10px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    /* Popup overlay */
    #popup4 {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    /* Popup content styling */
    .popup-content4 {
        position: relative;
        width: 535px;
        height: 535px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button4 {
        position: absolute;
        top: 35px;
        right: 5px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    /* Popup image styling */
    #popupImage4 {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
    /* Media query to ensure responsiveness */
    @media (max-width: 768px) {
        .flexcontainer88 {
            flex-direction: column;
            align-items: flex-start;
        }
        .thumbnail-container4 {
            align-self: flex-end;
        }
    }
</style>
  
 <div class="flexcontainer88">
  <div>
    <a href="https://ennvee.com/" target="_blank" onclick="trackOutboundLink(this);">
      <img class="pulse" height="100px" src="/images/ennlogog.jpeg" width="70px">
    </a>
  </div>

<div class="thumbnail-container4" onclick="openPopup4()">
    <img src="/images/Internship_page-0001.jpg" class="thumbnail4">
    <span class="popup-icon4">&#x2197;</span>
</div>
</div>

<div id="popup4" onclick="closePopup4()">
    <div class="popup-content4" onclick="event.stopPropagation()">
        <span class="close-button4" onclick="closePopup4()">&times;</span>
        <img id="popupImage4" src="/images/Internship_page-0001.jpg">
    </div>
</div>

<script>
    function openPopup4() {
        document.getElementById('popup4').style.display = 'flex';
    }
    function closePopup4() {
        document.getElementById('popup4').style.display = 'none';
    }
</script>

### Summer Intern at ennVee Solutions Private Limited, Bangalore [July 2021-September 2021]
I worked on **Robotics Process Automation** using **UiPath studio** for automating and streamlining day-to-day business operations, which include:
  *  Developed a bot (using ReFramework) for E-commerce companies to generate purchase order I.D.s against orders received online, thus ensuring on-time delivery of products.
  *  Programmed a bot to automatically fill Google forms by taking input (applicant's details) from an **MS Excel spreadsheet**, reducing the hiring process time by **25%**.
  *  Built a bot to extract specific emails based on textual metadata, improving employee productivity; ported the extracted data to Excel sheets for analysis.
  *  Implemented a bot to extract identified data from websites into Excel workbooks, saving **15%** of the buyer's time.
  *  Coded a bot to automatically generate complaint tickets and assign tickets to responsible personnel, enhancing customer service.

<style>
.separator_cv {
  width: 90%;
  margin: 20px auto;
  position: relative;  /* Allows positioning of the pseudo-element */
  height: 3px;  /* Height of the separator */
  background: #ddd;  /* Fallback color */
}
.separator_cv::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 100%;  
  /* Multicolor gradient applied to the separator */
  background: linear-gradient(135deg, #ff7078 0%, #f8a1b0 25%, #f58ad4 50%, #8b70c1 75%, #f8a1b0 100%);
}
</style>
<hr class="separator_cv">

Skills
==================
<style>
    .tech-icons-container {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      align-items: center;
      gap: 20px;
      max-width: 90%;
      margin: auto;
    }
     .tech-container {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      align-items: center;
      gap: 20px;
      max-width: 90%;
      object-fit: contain;
      margin-bottom: 20px;
    } 
    .tech-icon {
      width: 55px;
      height: 55px;
      object-fit: contain;
    }
</style>

<div class="tech-icons-container">
  <img class="tech-icon" src="https://www.vectorlogo.zone/logos/opencv/opencv-icon.svg" alt="opencv" />
  <img class="tech-icon" src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="git" />
  <img class="tech-icon" src="https://upload.wikimedia.org/wikipedia/commons/2/21/Matlab_Logo.png" alt="matlab" />
  <img class="tech-icon" src="https://seaborn.pydata.org/_images/logo-mark-lightbg.svg" alt="seaborn" />
  <img class="tech-icon" alt="msazure" src="https://miro.medium.com/v2/resize:fit:526/0*cRQxJXXdoxsEpeYH.png" />
  <img class="tech-icon" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/c/c-original.svg" alt="c" />
  <img class="tech-icon" src="https://www.vectorlogo.zone/logos/sqlite/sqlite-icon.svg" alt="sqlite" />
  <img class="tech-icon" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original-wordmark.svg" alt="css3" />
  <img class="tech-icon" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="mongodb" />
  <img class="tech-icon" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="docker" />
</div>
* **⚙️Programming Languages**
  * ![Python](https://img.shields.io/badge/python-white?style=for-the-badge&logo=python&logoColor=ffdd54)  \|  SQL  \|  ![C++](https://img.shields.io/badge/c++-white?style=for-the-badge&logo=c%2B%2B&logoColor=blue)  \|  C  \|  ![HTML](https://img.shields.io/badge/HTML-white?style=for-the-badge&logo=html5)  \|  CSS  \|  ![JavaScript](https://img.shields.io/badge/JavaScript-white?style=for-the-badge&logo=javascript)  \|  ![R](https://img.shields.io/badge/r-white?style=for-the-badge&logo=r&logoColor=blue)  \|  MATLAB  \| XML  \|  ![TypeScript](https://img.shields.io/badge/TypeScript-white?style=for-the-badge&logo=typescript)  \|  JSONata   
* **📥Databases (Relational, non-relational & vector)**
  * <img alt="MS SQL Server (SSMS)" src="https://img.shields.io/badge/MS SQL Server (SSMS)-black?logo=Microsoft&style=plastic" />  \|  ![MySQL](https://img.shields.io/badge/mysql-white?style=for-the-badge&logo=mysql)  \|  MongoDB Atlas (NoSQL)  \|  ![PostgreSQL](https://img.shields.io/badge/postgresql-white?style=for-the-badge&logo=postgresql)PostGIS  \|  <img alt="ESRI ArcGIS" src="https://img.shields.io/badge/ESRI ArcGIS-white?style=for-the-badge&logo=ESRI&logoColor=black" />  \|  <img alt="BigQuery" src="https://img.shields.io/badge/BigQuery-white?style=for-the-badge&logo=Google" />  \|  ChromaDB  \|  SQLite  \|  Amazon S3  \|  Pinecone  \|  <img alt="Redis" src="https://img.shields.io/badge/Redis-white?style=for-the-badge&logo=Redis" />(query/LRU cache)
* **💹Data Visualization Tools**
  * <img alt="Power BI" src="https://img.shields.io/badge/Power BI-black?logo=Microsoft&style=plastic" />  \|  Tableau  \|  QuickSight  \|  <img alt="NewRelic" src="https://img.shields.io/badge/NewRelic-white?style=for-the-badge&logo=NewRelic&logoColor=green" />  \|  <img alt="Retool" src="https://img.shields.io/badge/Retool-white?style=for-the-badge&logo=Retool&logoColor=black" />  
* **🤖📔Large Language Models (LLMs)**
  * <img alt="LLaMA" src="https://img.shields.io/badge/LLaMA-white?style=for-the-badge&logo=meta&logoColor=blue" />  \|  <img alt="Mistral" src="https://img.shields.io/badge/Mistral-white?style=for-the-badge&logo=Mistral-AI" />  \|  <img alt="T5" src="https://img.shields.io/badge/T5-white?style=for-the-badge&logo=Google" />  \|  <img alt="BART" src="https://img.shields.io/badge/BART-white?style=for-the-badge&logo=Meta&logoColor=blue" />  \|  <img alt="GPT" src="https://img.shields.io/badge/GPT-silver?logo=OpenAI&logoColor=black&amp;amp;style=plastic" />  \|  <img alt="Claude" src="https://img.shields.io/badge/Claude-white?style=for-the-badge&logo=Anthropic&logoColor=black" />  \|  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-white?style=for-the-badge&logo=Google" />  \|  <img alt="Deepseek" src="https://img.shields.io/badge/Deepseek-white?style=for-the-badge&logo=Deepseek" />  \|  <img alt="Qwen" src="https://img.shields.io/badge/Qwen-white?style=for-the-badge&logo=Qwen" />  \|  GLM  \|  Cartesia  \|  <img alt="Kimi K" src="https://img.shields.io/badge/Kimi K-white?style=for-the-badge&logo=MoonshotAI&logoColor=black" />
* **🏗️Frameworks & Libraries**
  * ![PyTorch](https://img.shields.io/badge/PyTorch-white?style=for-the-badge&logo=PyTorch)  \|  ![TensorFlow](https://img.shields.io/badge/TensorFlow-white?style=for-the-badge&logo=TensorFlow)  \| ![NumPy](https://img.shields.io/badge/numpy-white?style=for-the-badge&logo=numpy&logoColor=blue) \|  ![Keras](https://img.shields.io/badge/Keras-white?style=for-the-badge&logo=Keras&logoColor=red)  \|  ![Scikit-learn](https://img.shields.io/badge/scikit--learn-white?style=for-the-badge&logo=scikit-learn)  \|  ![SciPy](https://img.shields.io/badge/SciPy-white?style=for-the-badge&logo=scipy)  \|  ![Plotly](https://img.shields.io/badge/Plotly-white?style=for-the-badge&logo=plotly&logoColor=blue)  \|  Matplotlib  \|  Seaborn  \|  ![Pandas](https://img.shields.io/badge/pandas-white?style=for-the-badge&logo=pandas&logoColor=139c5a)  \|  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-white?style=for-the-badge&logo=LangChain&logoColor=green" />(LangGraph)  \|  OpenCV  \|  <img alt="Streamlit GUI" src="https://img.shields.io/badge/Streamlit GUI-white?style=for-the-badge&logo=Streamlit" /><img alt="Snowflake" src="https://img.shields.io/badge/-white?style=for-the-badge&logo=Snowflake" />  \|  Beautiful Soup  \|  <img alt="Gradio GUI" src="https://img.shields.io/badge/Gradio GUI-white?style=for-the-badge&logo=HuggingFace" />  \|  CrewAI  \|  Natural Language Toolkit (NLTK)  \|  Requests  \|  <img alt="React" src="https://img.shields.io/badge/React-white?style=for-the-badge&logo=React" />  \|  LiveKit  \|  OAuth  
* **💾APIs**
  * <img alt="HuggingFace" src="https://img.shields.io/badge/HuggingFace-white?style=for-the-badge&logo=HuggingFace" />  \|  <img alt="Kaggle" src="https://img.shields.io/badge/Kaggle-white?style=for-the-badge&logo=Kaggle" />  \|  <img src="https://img.shields.io/badge/Postman-white?style=for-the-badge&logo=postman" alt="Postman" />  \|  Model Context Protocol (MCP)  \| REST APIs  \|  Webhooks  
* **☁️Cloud Platforms**
  * <img alt="MS Azure" src="https://img.shields.io/badge/MS Azure-black?logo=Azure&style=plastic" />  \|  ![Google Cloud Platform (GCP)](https://img.shields.io/badge/Google%20Cloud Platform (GCP)-white?style=for-the-badge&logo=google-cloud)  \|  Aiven  \|  ![Vertex AI](https://img.shields.io/badge/Vertex_AI-white?style=for-the-badge&logo=google-cloud)  \|  Amazon Web Services (AWS)           
* **🛠️Software Tools**
  * <img alt="Git" src="https://img.shields.io/badge/Git-white?logo=github-actions&amp;amp;style=plastic" />  \|  <img alt="MS (Excel) Office" src="https://img.shields.io/badge/MS (Excel) Office-black?logo=Microsoft&style=plastic" />  \|  <img alt="MS SharePoint" src="https://img.shields.io/badge/MS SharePoint-black?logo=Microsoft&style=plastic" />   \|  <img alt="Google Sheets" src="https://img.shields.io/badge/Google Sheets-white?style=for-the-badge&logo=Google" />  \|  <img alt="gitlab" src="https://img.shields.io/badge/GitLab-white?&amp;amp;style=plastic&logo=gitlab" />  \|  ![Jupyter Notebook](https://img.shields.io/badge/Jupyter Notebook-white?style=for-the-badge&logo=jupyter)![Anaconda navigator](https://img.shields.io/badge/Anaconda-white?style=for-the-badge&logo=anaconda)  \|  <img alt="VS Code" src="https://img.shields.io/badge/MS Visual Studio-black?logo=Microsoft&style=plastic" />  \|  ![LATEX](https://img.shields.io/badge/latex-white?style=for-the-badge&logo=latex&logoColor=lime)  \|  <img alt="UiPath studio (Robotics Process Automation)" src="https://img.shields.io/badge/UiPath studio (Robotics Process Automation)-white?style=for-the-badge&logo=UiPath" />  \|  GUIDEcx  \|  Gong  \|  <img alt="Jira" src="https://img.shields.io/badge/Jira-white?style=for-the-badge&logo=Jira&logoColor=blue" />  \|  <img alt="Confluence" src="https://img.shields.io/badge/Confluence-white?style=for-the-badge&logo=Confluence&logoColor=blue" />  \|  Salesforce CRM  \|  Slack  \|  <img alt="Microsoft 365" src="https://img.shields.io/badge/Microsoft 365-black?logo=Microsoft;style=plastic" />  \|  <img alt="Google Workspace" src="https://img.shields.io/badge/Google Workspace-white?style=for-the-badge&logo=Google" />  \|  <img alt="Atlassian Cloud" src="https://img.shields.io/badge/Atlassian Cloud-white?style=for-the-badge&logo=Atlassian&logoColor=blue" />  \|  Oracle VirtualBox  \|  <img alt="zoom workplace" src="https://img.shields.io/badge/Zoom Workplace-white?style=for-the-badge&logo=zoom&logoColor=blue" />  \|  Cursor AI  \|  ![Notion](https://img.shields.io/badge/Notion-white?style=for-the-badge&logo=notion&logoColor=black)  \|  Voiceflow  \|  ![Cisco Webex](https://img.shields.io/badge/Cisco_Webex-white?style=for-the-badge&logo=Cisco)  \|  Workday  \|  <img alt="Lucidchart" src="https://img.shields.io/badge/Lucidchart-white?style=for-the-badge&logo=Lucid&logoColor=696969" />  \|  <img alt="Dropbox" src="https://img.shields.io/badge/Dropbox-white?style=for-the-badge&logo=Dropbox&logoColor=blue" />  \|  <img alt="Discord" src="https://img.shields.io/badge/Discord-white?style=for-the-badge&logo=Discord&logoColor=purple" />  \|  Docusign  \|  Adobe Creative Cloud  \|  KloudFuse  \|  Videate  \|  Twilio  \|  Rocketlane  \|  <img alt="Linear" src="https://img.shields.io/badge/Linear-white?style=for-the-badge&logo=Linear&logoColor=black" />  \|  AWS CloudWatch  \|  AWS EventBridge  \|  <img alt="Deepgram" src="https://img.shields.io/badge/Deepgram-white?style=for-the-badge&logo=Google" />  \|  <img alt="ElevenLabs" src="https://img.shields.io/badge/ElevenLabs-white?style=for-the-badge&logo=elevenlabs&logoColor=black" />  \|  <img alt="Miro" src="https://img.shields.io/badge/Miro-white?style=for-the-badge&logo=Miro&logoColor=yellow" />  \|  <img alt="Zendesk" src="https://img.shields.io/badge/Zendesk-white?style=for-the-badge&logo=Zendesk&logoColor=green" />
* **📠Tech Stack**
  * LLMOps  \|  MLOps  \|  DataOps  \|  AIOps  \|  Conversational Agents  \|  Multi-modal Agentic Workflows  \|  ![CI-CD](https://img.shields.io/badge/CI-CD-orange?style=for-the-badge)  \|  Data Structures and Algorithms  \|  ETL Pipelines  \|  SaaS (Software as a Service)  \|  JSON  \|  LiquidJS  \|  Docker  \|  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-white?style=for-the-badge&logo=Terraform&logoColor=purple" />  \|  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-white?style=for-the-badge&logo=Kubernetes&logoColor=blue" />  \|  AWS Lambda  \|  MS Entra ID   \|  MS Active Directory  \|  VoIPmonitor  \|  <img alt="Tailscale" src="https://img.shields.io/badge/Tailscale VPN-white?style=for-the-badge&logo=Tailscale&logoColor=black" />  \|  <img alt="Okta" src="https://img.shields.io/badge/Okta Verify-white?style=for-the-badge&logo=Okta&logoColor=black" />
<div class="tech-container">
  <img alt="LINUX" src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img alt="brave" src="https://img.shields.io/badge/Brave-maroon?logo=brave&amp;amp;style=plastic" />
  <img alt="googlecolab" src="https://img.shields.io/badge/Google Colab-green?style=for-the-badge&logo=googlecolab" />
  <img class="tech-icon" src="https://cdn.worldvectorlogo.com/logos/arduino-1.svg" alt="arduino">
  <img alt="chrome" src="https://img.shields.io/badge/Chrome-pink?logo=google-chrome&amp;amp;style=plastic" />
</div>

<hr class="separator_cv">

Education
==================
<style>
    /* Flexcontainer styling for your main content */
    .flexcontainer {
        display: flex;
        flex-wrap: wrap;
        justify-content: space-between;
        align-items: flex-start;
    }
    /* Styling for the list item */
    .flexcontainer ul li {
        display: flex;
        justify-content: space-between;
        width: 100%;
        padding-right: 10px;
    }
    /* Thumbnail and popup styling */
    .thumbnail-container2 {
        position: relative;
        display: inline-block;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail2 {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon2 {
        position: absolute;
        top: 10px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    /* Popup overlay */
    #popup2 {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    /* Popup content styling */
    .popup-content2 {
        position: relative;
        width: 600px;
        height: 600px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button2 {
        position: absolute;
        top: 35px;
        right: 5px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    /* Popup image styling */
    #popupImage2 {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
    /* Media query to ensure responsiveness */
    @media (max-width: 768px) {
        .flexcontainer {
            flex-direction: column;
            align-items: flex-start;
        }
        .thumbnail-container2 {
            align-self: flex-end;
        }
    }
</style>

<div class="flexcontainer">
  <div>
    <!-- USC logo and main link -->
    <a href="https://minghsiehece.usc.edu/" target="_blank" onclick="trackOutboundLink(this);">
      <img class="pulse" height="150px" src="/images/usc_logo.png" width="250px">
    </a>
  </div>
  
  <!-- Floating thumbnail with popup functionality, aligned right -->
  <div class="thumbnail-container2" onclick="openPopup2()">
      <img src="/images/Scanned Documents_page-0001.jpg" class="thumbnail2">
      <span class="popup-icon2">&#x2197;</span>
  </div>
  
  <!-- Bullet point section -->
  <div>
    <ul>
      <li>
        <span>Master of Science (MS) in Electrical Engineering (Machine Learning & Data Science), University of Southern California</span>
        <span>2024</span>
      </li>
    </ul>
  </div>
</div>

<!-- Popup overlay for the image -->
<div id="popup2" onclick="closePopup2()">
    <div class="popup-content2" onclick="event.stopPropagation()">
        <span class="close-button2" onclick="closePopup2()">&times;</span>
        <img id="popupImage2" src="/images/Scanned Documents_page-0001.jpg">
    </div>
</div>

<!-- Popup control script -->
<script>
    function openPopup2() {
        document.getElementById('popup2').style.display = 'flex';
    }
    function closePopup2() {
        document.getElementById('popup2').style.display = 'none';
    }
</script>

<style>
    /* Thumbnail and popup styling */
    .thumbnail-container3 {
        position: relative;
        display: inline-block;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail3 {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon3 {
        position: absolute;
        top: 10px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    /* Popup overlay */
    #popup3 {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    /* Popup content styling */
    .popup-content3 {
        position: relative;
        width: 535px;
        height: 535px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button3 {
        position: absolute;
        top: 35px;
        right: 5px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    /* Popup image styling */
    #popupImage3 {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
    /* Media query to ensure responsiveness */
    @media (max-width: 768px) {
        .flexcontainer77 {
            flex-direction: column;
            align-items: flex-start;
        }
        .thumbnail-container3 {
            align-self: flex-end;
        }
    }
</style>

<div class="flexcontainer">
  <div>
    <a href="https://www.bmsce.ac.in/" target="_blank" onclick="trackOutboundLink(this);">
      <img class="pulse" height="140px" src="/images/bmsce_logo.jpg" width="70px">
    </a>
  </div>

<div class="thumbnail-container3" onclick="openPopup3()">
  <img src="/images/Degree Certificate_page-0001.jpg" class="thumbnail3">
  <span class="popup-icon3">&#x2197;</span>
</div>

<div>
  <ul>
    <li>
    <span>Bachelor of Engineering (B.E.) in Electronics and Instrumentation Engineering, B.M.S. College of Engineering (BMSCE)</span> &nbsp; &nbsp; &nbsp; &nbsp;
      <span>  2022</span>
    </li>
  </ul>
</div>
</div>

<div id="popup3" onclick="closePopup3()">
    <div class="popup-content3" onclick="event.stopPropagation()">
        <span class="close-button3" onclick="closePopup3()">&times;</span>
        <img id="popupImage3" src="/images/Degree Certificate_page-0001.jpg">
    </div>
</div>

<script>
    function openPopup3() {
        document.getElementById('popup3').style.display = 'flex';
    }
    function closePopup3() {
        document.getElementById('popup3').style.display = 'none';
    }
</script>

<style>
@keyframes pulse {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
  100% {
    transform: scale(1);
  }
}
.pulse {
  animation: pulse 3s infinite ease-in-out;
}
</style>

<hr class="separator_cv">

Awards
==================
<style>
    .content-container {
        display: flex;
        align-items: center;
        justify-content: space-between;
    }
    .thumbnail-container {
        position: relative;
        display: inline-block;
        margin-left: 20px;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon {
        position: absolute;
        top: 5px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    #popup {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    .popup-content {
        position: relative;
        width: 500px;
        height: 500px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button {
        position: absolute;
        top: 10px;
        right: 10px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    #popupImage {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
</style>

<div class="content-container">
    <p>✔ Won second prize in a Computer Science seminar on satellite communication held at the Sumeru Fest in <a href="https://rvpucollege.edu.in/" target="_blank"><strong>RV PU College</strong></a>.</p>
    <div class="thumbnail-container" onclick="openPopup()">
        <img src="/images/Trophy.jpg" alt="Satellite Communication Seminar" class="thumbnail"> 
        <span class="popup-icon">&#x2197;</span>
    </div>
</div>
<div id="popup" onclick="closePopup()">
    <div class="popup-content" onclick="event.stopPropagation()">
        <span class="close-button" onclick="closePopup()">&times;</span>
        <img id="popupImage" src="/images/Trophy.jpg" alt="Full size image"> 
    </div>
</div>

<script>
    function openPopup() {
        document.getElementById('popup').style.display = 'flex';
    }
    function closePopup() {
        document.getElementById('popup').style.display = 'none';
    }
</script>

<style>
    .content-container1 {
        display: flex;
        align-items: center;
        justify-content: space-between;
    }
    .thumbnail-container1 {
        position: relative;
        display: inline-block;
        margin-left: 20px;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail1 {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon1 {
        position: absolute;
        top: 10px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    #popup1 {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    .popup-content1 {
        position: relative;
        width: 600px;
        height: 600px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button1 {
        position: absolute;
        top: 35px;
        right: 5px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    #popupImage1 {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
</style>

<div class="content-container1">
    <p>✔ Qualified in the 12<sup>th</sup> grade state-level examination with distinction and scored 100/100 in mathematics.</p>
    <div class="thumbnail-container1" onclick="openPopup1()">
        <img src="/images/Second PUC math.jpg" alt="Second PUC Math" class="thumbnail1">
        <span class="popup-icon1">&#x2197;</span>
    </div>
</div>
<div id="popup1" onclick="closePopup1()">
    <div class="popup-content1" onclick="event.stopPropagation()">
        <span class="close-button1" onclick="closePopup1()">&times;</span>
        <img id="popupImage1" src="/images/Second PUC math.jpg" alt="Full size image PUC Math">
    </div>
</div>

<script>
    function openPopup1() {
        document.getElementById('popup1').style.display = 'flex';
    }
    function closePopup1() {
        document.getElementById('popup1').style.display = 'none';
    }
</script>

<hr class="separator_cv">

Leadership & Involvement
==================
<style>
    .content-container17 {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 5px;
    }
    .thumbnail-container17 {
        position: relative;
        display: inline-block;
        margin-left: 20px;
        margin-bottom: 5px;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail17 {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon17 {
        position: absolute;
        top: 5px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    #popup17 {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    .popup-content17 {
        position: relative;
        width: 500px;
        height: 500px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button17 {
        position: absolute;
        top: 10px;
        right: 10px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    #popupImage17 {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
</style>

<div class="content-container17">
    <p>❖ Student Volunteer of <a href="https://mitsubishielectric.in/fa/mecup/index.php" target="_blank"><strong>Mitsubishi Electric Cup</strong></a>- National Level Competition for Factory Automation held at BMSCE.</p>
    <div class="thumbnail-container17" onclick="openPopup17()">
        <img src="/images/LOR-1.jpg" alt="LOR" class="thumbnail17"> 
        <span class="popup-icon17">&#x2197;</span>
    </div>
</div>
<div id="popup17" onclick="closePopup17()">
    <div class="popup-content17" onclick="event.stopPropagation()">
        <span class="close-button17" onclick="closePopup17()">&times;</span>
        <img id="popupImage17" src="/images/LOR-1.jpg" alt="Full size image lor"> 
    </div>
</div>

<script>
    function openPopup17() {
        document.getElementById('popup17').style.display = 'flex';
    }
    function closePopup17() {
        document.getElementById('popup17').style.display = 'none';
    }
</script>

<style>
    .content-container57 {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 5px;
    }
    .thumbnail-container57 {
        position: relative;
        display: inline-block;
        margin-left: 20px;
        margin-bottom: 5px;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail57 {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon57 {
        position: absolute;
        top: 5px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    #popup57 {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    .popup-content57 {
        position: relative;
        width: 500px;
        height: 500px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button57 {
        position: absolute;
        top: 10px;
        right: 10px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    #popupImage57 {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
</style>

<div class="content-container57">
    <p>❖ Participated in the “CyHack” <strong>hackathon</strong> on 26<sup>th</sup> May 2021.</p>
    <div class="thumbnail-container57" onclick="openPopup57()">
        <img src="/images/Hackathon.jpeg" alt="hack" class="thumbnail57"> 
        <span class="popup-icon57">&#x2197;</span>
    </div>
</div>
<div id="popup57" onclick="closePopup57()">
    <div class="popup-content57" onclick="event.stopPropagation()">
        <span class="close-button57" onclick="closePopup57()">&times;</span>
        <img id="popupImage57" src="/images/Hackathon.jpeg" alt="Full size image hack"> 
    </div>
</div>

<script>
    function openPopup57() {
        document.getElementById('popup57').style.display = 'flex';
    }
    function closePopup57() {
        document.getElementById('popup57').style.display = 'none';
    }
</script>

<style>
    .content-container77 {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 5px;
    }
    .thumbnail-container77 {
        position: relative;
        display: inline-block;
        margin-left: 20px;
        margin-bottom: 5px;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail77 {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon77 {
        position: absolute;
        top: 5px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    #popup77 {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    .popup-content77 {
        position: relative;
        width: 500px;
        height: 500px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button77 {
        position: absolute;
        top: 10px;
        right: 10px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    #popupImage77 {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
</style>

<div class="content-container77">
    <p>❖ Volunteered to create a <strong>website</strong> to support a societal cause.</p>
    <div class="thumbnail-container77" onclick="openPopup77()">
        <img src="/images/Volunteering website.jpeg" alt="web" class="thumbnail77"> 
        <span class="popup-icon77">&#x2197;</span>
    </div>
</div>
<div id="popup77" onclick="closePopup77()">
    <div class="popup-content77" onclick="event.stopPropagation()">
        <span class="close-button77" onclick="closePopup77()">&times;</span>
        <img id="popupImage77" src="/images/Volunteering website.jpeg" alt="Full size image web"> 
    </div>
</div>

<script>
    function openPopup77() {
        document.getElementById('popup77').style.display = 'flex';
    }
    function closePopup77() {
        document.getElementById('popup77').style.display = 'none';
    }
</script>

<style>
    .content-container18 {
        display: flex;
        align-items: center;
        justify-content: space-between;
    }
    .thumbnail-container18 {
        position: relative;
        display: inline-block;
        margin-left: 20px;
        margin-bottom: 10px;
        cursor: pointer; /* Makes the entire container clickable */
    }
    .thumbnail18 {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 10px;
    }
    .popup-icon18 {
        position: absolute;
        top: 10px;
        right: 5px;
        font-size: 18px;
        color: white;
        background: rgba(0, 0, 0, 0.5);
        border-radius: 50%;
        padding: 2px 5px;
    }
    #popup18 {
        display: none;
        position: fixed;
        z-index: 1000;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.8);
        align-items: center;
        justify-content: center;
    }
    .popup-content18 {
        position: relative;
        width: 600px;
        height: 600px;
        border-radius: 10px;
        overflow: hidden;
    }
    .close-button18 {
        position: absolute;
        top: 35px;
        right: 5px;
        color: #fff;
        font-size: 24px;
        font-weight: bold;
        cursor: pointer;
        background-color: rgba(0, 0, 0, 0.5);
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }
    #popupImage18 {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
</style>

<div class="content-container18">
    <p>❖ Project Coordinator of the department of Electronics & Instrumentation Engineering during the National Level Annual Technical Symposium <a href="https://bmsce.ac.in/home/Phase-Shift" target="_blank"><strong>Phase Shift</strong></a> <a href="https://phaseshift.bmsce.in/2021/" target="_blank"><strong>2021</strong></a>, organized in BMSCE.</p>
    <div class="thumbnail-container18" onclick="openPopup18()">
        <img src="/images/PS21 Certificate.jpg" alt="Phase" class="thumbnail1">
        <span class="popup-icon18">&#x2197;</span>
    </div>
</div>
<div id="popup18" onclick="closePopup18()">
    <div class="popup-content18" onclick="event.stopPropagation()">
        <span class="close-button18" onclick="closePopup18()">&times;</span>
        <img id="popupImage18" src="/images/PS21 Certificate.jpg" alt="Full size image Phase">
    </div>
</div>

<script>
    function openPopup18() {
        document.getElementById('popup18').style.display = 'flex';
    }
    function closePopup18() {
        document.getElementById('popup18').style.display = 'none';
    }
</script>

<iframe width="853" height="480" src="https://www.youtube.com/embed/WVq641EbiAQ" title="BMSCE Phase Shift 2022" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
