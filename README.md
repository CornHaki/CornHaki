[![Dimpal Baishya · Machine learning and full-stack development](./assets/profile.svg)](https://dimpalbaishya.vercel.app)

<div align="center">

<a href="https://dimpalbaishya.vercel.app">
  <img src="https://img.shields.io/badge/Portfolio-006D62?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
</a>
<a href="https://www.linkedin.com/in/dimpal-baishya-a008a1249/">
  <img src="https://img.shields.io/badge/LinkedIn-00565A?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:baishyadimpal31@gmail.com">
  <img src="https://img.shields.io/badge/Email-00645F?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>
<a href="https://github.com/CornHaki">
  <img src="https://img.shields.io/badge/GitHub-034449?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>

</div>

I’m **Dimpal Baishya**, an MCA student at **Cotton University** in Guwahati. I studied physics before moving into software development. Today I work on ECG classification, memory for AI assistants and full-stack applications for businesses.

**Open to internships and entry-level roles in machine learning and software engineering.** [Get in touch](mailto:baishyadimpal31@gmail.com)

[Selected work](#selected-work) · [Project archive](#project-archive) · [Technical skills](#technical-skills) · [Experience](#experience) · [GitHub activity](#github-activity)

## Selected work

### Myocardial infarction detection
*Machine learning research · Python, PyTorch, PTB-XL*

I compared four neural networks on 12-lead ECGs, keeping recordings from the same patient in a single split. On **2,198 held-out recordings**, the choice of metric changed which model came out ahead.

| Model | Best result in the comparison |
| --- | --- |
| 1D DenseNet with channel attention | 0.9279 AUROC |
| 1D multi-scale attention | 0.8300 AUPRC |
| 1D baseline CNN | 0.7478 F1 at the selected threshold |

DenseNet led the baseline by just 0.0002 AUROC. At the selected thresholds, the baseline detected 76% of positive cases, compared with 70.18% for DenseNet. That difference matters when weighing missed cases against false alarms.

[Code and results](https://github.com/CornHaki/myocardial-infarction-detection) · [PTB-XL dataset](https://physionet.org/content/ptb-xl/1.0.3/)

---

### Raimona Cargo
*Full-stack development · React, Flask, REST APIs*

I built both the frontend and backend of Raimona Cargo with **Himan Kashyap**. We connected the customer booking form to the administrative dashboard, so a shipment could move from a pickup request through status updates, invoicing and email confirmation.

[View platform](https://transport-frontend-drab.vercel.app) · [Frontend repository](https://github.com/CornHaki/transport-frontend) · [Backend repository](https://github.com/CornHaki/transport-backend)

---

### NeuroMemory
*NeuroHack · Python, MiniLM, cosine similarity*

At the **IITG.ai × Smallest.ai hackathon**, I teamed up with **Himan Kashyap** and **Mayur Haque** to build **NeuroMemory**. We explored how an assistant could recall a detail from an earlier conversation. Our prototype ranks stored memories by similarity to the current question and passes relevant matches to the language model. The project includes a simulation with **1,000 synthetic memory vectors**.

[Repository and demonstration guide](https://github.com/CornHaki/NeuroHack)

### More team projects

#### UseEquip · Hackathon

I built **UseEquip** with **Arnabjyoti Deka**, **Chandan Giri** and **Katyayan Borthakur** during a hackathon. Together we developed an equipment-sharing application in React and Vite, connecting the interface to Firebase Authentication for sign-in and Cloud Firestore for application data.

[View application](https://useequip-phi.vercel.app) · [Repository](https://github.com/CornHaki/useequip)

#### Mono Motor Works · Frontend development

I worked with **Himan Kashyap** on the website for an automotive service centre. We organized service information and customer enquiries around a responsive layout, with vehicle animations that follow the visitor’s scroll.

[View website](https://mono-motor-works.vercel.app) · [Repository](https://github.com/CornHaki/Mono-Motor-Works)

## Project archive

Expand a project for its architecture, evaluation and implementation details. Private repositories require access.

<details>
<summary><strong>01 &nbsp; | &nbsp; Myocardial Infarction Detection — Explainable Deep Learning</strong></summary>

<br>

<img src="https://img.shields.io/badge/Deep%20Learning-006D62?style=flat-square" alt="Deep Learning" />
<img src="https://img.shields.io/badge/Medical%20AI-00565A?style=flat-square" alt="Medical AI" />
<img src="https://img.shields.io/badge/Explainable%20AI-005352?style=flat-square" alt="Explainable AI" />
<img src="https://img.shields.io/badge/Research-034449?style=flat-square" alt="Research" />

### Patient-Independent ECG Classification

A comparative deep learning study investigating myocardial infarction detection using twelve-lead electrocardiogram signals from the PTB-XL dataset.

| Attribute | Details |
|:---|:---|
| **Stack** | Python, PyTorch, NumPy, Scikit-learn, Matplotlib |
| **Scale** | Twelve-lead ECG signals, four deep learning architectures and patient-independent evaluation |
| **Performance** | Best AUROC of **0.9279**, best AUPRC of **0.8300**, and best accuracy of **87.17%** across different architectures |
| **Security** | Public research dataset, patient-independent evaluation and research-only intended use |
| **Impact** | Comparative evidence for selecting ECG classification architectures and understanding diagnostic trade-offs |
| **Repository** | [myocardial-infarction-detection](https://github.com/CornHaki/myocardial-infarction-detection) |

#### Architecture Comparison

| Architecture | AUROC | AUPRC | Accuracy | F1-Score |
|:---|:---:|:---:|:---:|:---:|
| 1D Baseline CNN | 0.9277 | 0.8240 | **87.17%** | **0.7478** |
| 1D Multi-Scale Attention | 0.9263 | **0.8300** | 86.99% | 0.7423 |
| 1D DenseNet + SE | **0.9279** | 0.8228 | 86.76% | 0.7262 |

The study also evaluates a two-dimensional EfficientNet-B0 architecture using time-frequency representations.

The project examines how temporal convolution, multi-scale feature extraction, channel attention, and representation choices influence classification quality.

Evaluation considers sensitivity, specificity, class imbalance, threshold selection, and interpretability alongside overall accuracy.

**Engineering outcome:** A reproducible experimental framework for comparing deep learning approaches to biomedical signal analysis.

<br>

<a href="https://github.com/CornHaki/myocardial-infarction-detection">
  <img src="https://img.shields.io/badge/View%20Repository-00645F?style=for-the-badge&logo=github&logoColor=white" alt="View Repository" />
</a>
<a href="https://physionet.org/content/ptb-xl/1.0.3/">
  <img src="https://img.shields.io/badge/PTB--XL%20Dataset-034449?style=for-the-badge&logo=databricks&logoColor=white" alt="PTB-XL Dataset" />
</a>

</details>

<details>
<summary><strong>02 &nbsp; | &nbsp; NeuroMemory — Long-Term Memory for AI Agents</strong></summary>

<br>

<img src="https://img.shields.io/badge/Generative%20AI-006D62?style=flat-square" alt="Generative AI" />
<img src="https://img.shields.io/badge/Vector%20Search-00565A?style=flat-square" alt="Vector Search" />
<img src="https://img.shields.io/badge/Embeddings-005352?style=flat-square" alt="Embeddings" />
<img src="https://img.shields.io/badge/Hackathon-034449?style=flat-square" alt="Hackathon" />

### Context-Aware Conversational Memory

An AI memory system designed to retrieve relevant information from long conversations without repeatedly supplying the entire conversation history to a language model.

| Attribute | Details |
|:---|:---|
| **Stack** | Python, Sentence Transformers, NumPy, Groq API and semantic retrieval |
| **Scale** | A simulated conversation with 1,000 stored memory vectors |
| **Performance** | Local MiniLM embeddings and cosine similarity search over synthetic memories |
| **Security** | Environment-based API configuration and local vector processing |
| **Impact** | Demonstrates selective context retrieval for long-running AI conversations |
| **Repository** | [NeuroHack](https://github.com/CornHaki/NeuroHack) |

#### Engineering Highlights

- Semantic representation using `all-MiniLM-L6-v2`.
- Cosine similarity for identifying relevant historical context.
- Retrieval of earlier conversational facts across extended interactions.
- Separation of memory retrieval from language generation.
- Demonstration workflow for evaluating memory recall.

The project investigates a fundamental limitation of conversational AI systems: maintaining useful context as interaction history grows.

**Engineering outcome:** A prototype memory architecture that retrieves relevant information before generating a response.

<br>

<a href="https://github.com/CornHaki/NeuroHack">
  <img src="https://img.shields.io/badge/View%20Repository-00645F?style=for-the-badge&logo=github&logoColor=white" alt="View Repository" />
</a>

</details>

<details>
<summary><strong>03 &nbsp; | &nbsp; Credit Score Classification — Artificial Neural Network</strong></summary>

<br>

<img src="https://img.shields.io/badge/Neural%20Networks-006D62?style=flat-square" alt="Neural Networks" />
<img src="https://img.shields.io/badge/TensorFlow-00565A?style=flat-square" alt="TensorFlow" />
<img src="https://img.shields.io/badge/Multiclass%20Classification-005352?style=flat-square" alt="Multiclass Classification" />

### Financial Data Classification

A multilayer perceptron developed to classify credit records into three categories using structured financial data.

| Attribute | Details |
|:---|:---|
| **Stack** | Python, TensorFlow, Keras, Pandas, NumPy and Scikit-learn |
| **Scale** | **99,960 records**, 20 predictors, three output classes and 19,992 test records |
| **Performance** | **73.53% test accuracy** and 73.29% best validation accuracy |
| **Security** | Offline educational analysis with no connection to live financial accounts |
| **Impact** | Demonstrates multiclass learning and the limitations of accuracy-based financial modelling |
| **Repository** | [credit-score-classification-ann](https://github.com/CornHaki/credit-score-classification-ann) |

#### Model Evaluation

| Metric | Result |
|:---|---:|
| Dataset Size | 99,960 |
| Test Records | 19,992 |
| Training Accuracy | 76.30% |
| Final Validation Accuracy | 72.83% |
| Test Accuracy | **73.53%** |
| Training Epochs | 50 |
| Output Classes | 3 |

The implementation covers feature preparation, numerical transformation, neural network training, learning-curve visualization, and sample inference.

Future evaluation priorities include class-specific precision, recall, F1-score, calibration, and fairness analysis.

**Engineering outcome:** An end-to-end classification experiment demonstrating how neural networks learn from structured financial features.

<br>

<a href="https://github.com/CornHaki/credit-score-classification-ann">
  <img src="https://img.shields.io/badge/View%20Repository-00645F?style=for-the-badge&logo=github&logoColor=white" alt="View Repository" />
</a>

</details>

<details>
<summary><strong>04 &nbsp; | &nbsp; Customer Churn Prediction — Banking Analytics</strong></summary>

<br>

<img src="https://img.shields.io/badge/Predictive%20Analytics-006D62?style=flat-square" alt="Predictive Analytics" />
<img src="https://img.shields.io/badge/Binary%20Classification-00565A?style=flat-square" alt="Binary Classification" />
<img src="https://img.shields.io/badge/Keras-005352?style=flat-square" alt="Keras" />

### Customer Retention Modelling

An artificial neural network trained to predict whether a bank customer is likely to discontinue their relationship with the institution.

| Attribute | Details |
|:---|:---|
| **Stack** | Python, TensorFlow, Keras, Pandas and Scikit-learn |
| **Scale** | Structured banking records with numerical and categorical customer attributes |
| **Performance** | **86.10% test accuracy** |
| **Security** | Customer identifiers excluded from the model feature set |
| **Impact** | Demonstrates a predictive workflow for investigating customer retention |
| **Repository** | [Customer-Churn-Prediction-ANN](https://github.com/CornHaki/Customer-Churn-Prediction-ANN) |

#### Engineering Highlights

- Removed identifier columns unrelated to predictive behaviour.
- Applied categorical encoding for geography and gender.
- Standardized numerical features.
- Developed a feedforward neural network for binary classification.
- Evaluated training and validation behaviour across epochs.

The project explores the relationship between customer characteristics and churn while highlighting the importance of minority-class evaluation.

**Engineering outcome:** A practical neural network classification pipeline with clear opportunities for threshold tuning and class-sensitive evaluation.

<br>

<a href="https://github.com/CornHaki/Customer-Churn-Prediction-ANN">
  <img src="https://img.shields.io/badge/View%20Repository-00645F?style=for-the-badge&logo=github&logoColor=white" alt="View Repository" />
</a>

</details>

<details>
<summary><strong>05 &nbsp; | &nbsp; Employee Attrition Prediction — HR Analytics</strong></summary>

<br>

<img src="https://img.shields.io/badge/HR%20Analytics-006D62?style=flat-square" alt="HR Analytics" />
<img src="https://img.shields.io/badge/Class%20Imbalance-00565A?style=flat-square" alt="Class Imbalance" />
<img src="https://img.shields.io/badge/Model%20Evaluation-005352?style=flat-square" alt="Model Evaluation" />

### Imbalanced Classification Analysis

An experimental neural network model investigating employee attrition using the IBM HR Analytics dataset.

| Attribute | Details |
|:---|:---|
| **Stack** | Python, TensorFlow, Keras, Pandas, NumPy and Scikit-learn |
| **Scale** | 1,470 employee records, 1,176 training samples and 294 testing samples |
| **Performance** | 59% test accuracy, 0.50 attrition recall and 0.33 attrition F1-score |
| **Security** | Educational analysis using a public dataset, with no live employee decision-making |
| **Impact** | Identifies the limitations of neural networks when handling imbalanced classification problems |
| **Repository** | [Employee-Attrition-Prediction-ANN](https://github.com/CornHaki/Employee-Attrition-Prediction-ANN) |

#### Engineering Highlights

- Exploratory analysis of employee-related features.
- Investigation of minority-class representation.
- Class weighting and dropout regularization.
- Evaluation through precision, recall, and F1-score.
- Identification of model limitations and improvement opportunities.

The experiment highlights how a model can struggle with minority-class prediction and why performance must be compared against simple statistical baselines.

**Engineering outcome:** A documented investigation into class imbalance, evaluation trade-offs, and the importance of transparent reporting.

<br>

<a href="https://github.com/CornHaki/Employee-Attrition-Prediction-ANN">
  <img src="https://img.shields.io/badge/View%20Repository-00645F?style=for-the-badge&logo=github&logoColor=white" alt="View Repository" />
</a>

</details>

<details>
<summary><strong>06 &nbsp; | &nbsp; Raimona Cargo — Logistics Management Platform</strong></summary>

<br>

<img src="https://img.shields.io/badge/Full%20Stack-006D62?style=flat-square" alt="Full Stack" />
<img src="https://img.shields.io/badge/REST%20API-00565A?style=flat-square" alt="REST API" />
<img src="https://img.shields.io/badge/Business%20Automation-005352?style=flat-square" alt="Business Automation" />

### Transportation Booking & Shipment Management

A full-stack logistics application supporting transportation bookings, shipment administration, invoice generation, and automated email communication.

| Attribute | Details |
|:---|:---|
| **Stack** | React, JavaScript, Python, Flask, REST APIs and SMTP |
| **Scale** | Separate customer and administrative interfaces with four shipment lifecycle states |
| **Performance** | Automates booking confirmation, invoice generation and shipment status updates |
| **Security** | Administrative authentication and server-side processing of booking requests |
| **Impact** | Consolidates multiple transportation management tasks into a single application |
| **Repository** | [Frontend](https://github.com/CornHaki/transport-frontend) · [Backend](https://github.com/CornHaki/transport-backend) |

#### Engineering Highlights

- Customer-facing shipment booking forms.
- Pickup and destination information management.
- Administrative booking dashboard.
- Automated invoice generation and email notifications.
- Shipment tracking through pending, in-transit, delivered, and cancelled states.
- Responsive layouts for desktop and mobile devices.

The application separates customer interactions from administrative responsibilities while connecting both through backend services.

**Engineering outcome:** A complete business workflow spanning frontend development, backend integration, document generation, and communication automation.

<br>

<a href="https://github.com/CornHaki/transport-frontend">
  <img src="https://img.shields.io/badge/Frontend-00645F?style=for-the-badge&logo=react&logoColor=white" alt="Frontend Repository" />
</a>
<a href="https://github.com/CornHaki/transport-backend">
  <img src="https://img.shields.io/badge/Backend-034449?style=for-the-badge&logo=flask&logoColor=white" alt="Backend Repository" />
</a>

</details>

<details>
<summary><strong>07 &nbsp; | &nbsp; Mono Motor Works — Automotive Service Platform</strong></summary>

<br>

<img src="https://img.shields.io/badge/Frontend%20Engineering-006D62?style=flat-square" alt="Frontend Engineering" />
<img src="https://img.shields.io/badge/Interactive%20UI-00565A?style=flat-square" alt="Interactive UI" />
<img src="https://img.shields.io/badge/Product%20Design-005352?style=flat-square" alt="Product Design" />

### Automotive Business Website

A responsive automotive service website developed for Mono Motor Works, a Maruti Suzuki authorized service centre.

| Attribute | Details |
|:---|:---|
| **Stack** | HTML, CSS, JavaScript, responsive design and animation techniques |
| **Scale** | Multi-section business website covering services, company history and customer enquiries |
| **Performance** | Responsive rendering and motion design adapted for desktop and mobile devices |
| **Security** | Public-facing informational website with no payment processing in scope |
| **Impact** | Presents the business's service offerings and more than five decades of automotive experience |
| **Repository** | [Mono-Motor-Works](https://github.com/CornHaki/Mono-Motor-Works) |

#### Engineering Highlights

- Responsive automotive-themed interface.
- Scroll-driven vehicle animations.
- Interactive navigation and micro-interactions.
- Light and dark theme support.
- Mobile layout refinement.
- Custom loading and transition effects.

The project brings together frontend engineering, motion design, and commercial branding to create an accessible digital presence for an established automotive business.

**Engineering outcome:** A product-focused implementation balancing visual identity, interaction design, and usability.

<br>

<a href="https://github.com/CornHaki/Mono-Motor-Works">
  <img src="https://img.shields.io/badge/View%20Repository-00645F?style=for-the-badge&logo=github&logoColor=white" alt="View Repository" />
</a>

</details>

<details>
<summary><strong>08 &nbsp; | &nbsp; SubSync — Subscription Management Dashboard</strong></summary>

<br>

<img src="https://img.shields.io/badge/React-006D62?style=flat-square" alt="React" />
<img src="https://img.shields.io/badge/Firebase-00565A?style=flat-square" alt="Firebase" />
<img src="https://img.shields.io/badge/Data%20Visualization-005352?style=flat-square" alt="Data Visualization" />

### Personal Subscription & Expense Management

A financial organization dashboard designed to track recurring subscriptions, upcoming payments, spending patterns, and subscription history.

| Attribute | Details |
|:---|:---|
| **Stack** | React, Tailwind CSS, Firebase, Three.js and Framer Motion |
| **Scale** | Six subscription categories, recurring payments, historical records and multiple analytical views |
| **Performance** | Interactive spending summaries, renewal calculations and responsive data visualization |
| **Security** | Firebase Authentication for user account access |
| **Impact** | Helps users understand recurring expenses and upcoming financial commitments |
| **Repository** | [SubSync](https://github.com/CornHaki/subsync) · Private |

#### Engineering Highlights

- Subscription creation and management.
- Monthly and annual expense summaries.
- Upcoming payment reminders.
- Category-based spending analytics.
- Payment history and recurring renewal calculations.
- Persistent currency and spending-limit preferences.
- Responsive navigation and mobile interaction design.

**Engineering outcome:** A complete personal productivity application integrating authentication, recurring data management, and interactive analytics.

</details>

<details>
<summary><strong>09 &nbsp; | &nbsp; Dr. AI — AI-Assisted Healthcare Application</strong></summary>

<br>

<img src="https://img.shields.io/badge/Artificial%20Intelligence-006D62?style=flat-square" alt="Artificial Intelligence" />
<img src="https://img.shields.io/badge/Gemini%20API-00565A?style=flat-square" alt="Gemini API" />
<img src="https://img.shields.io/badge/Healthcare-005352?style=flat-square" alt="Healthcare" />

### AI-Powered Health Information Assistant

An experimental application exploring how generative AI can organize and explain health-related information through a structured conversational interface.

| Attribute | Details |
|:---|:---|
| **Stack** | React, Vite, JavaScript, Gemini API and React Markdown |
| **Scale** | Three primary information modules covering symptoms, medications and laboratory reports |
| **Performance** | On-demand AI-generated explanations and structured Markdown rendering |
| **Security** | Sensitive-data handling and server-side API key protection are deployment priorities |
| **Impact** | Demonstrates accessible presentation of complex health information for educational purposes |
| **Repository** | [Dr-AI](https://github.com/CornHaki/Dr-AI) · Private |

#### Engineering Highlights

- Symptom information interface.
- Medication information module.
- Laboratory report explanation workflow.
- Generative AI integration.
- Structured response formatting.
- Emergency guidance notices and responsive layouts.

The application is an educational prototype and is not intended to provide clinical diagnoses or replace professional medical care.

**Engineering outcome:** Practical experience integrating language models into a domain-specific user experience.

</details>

<details>
<summary><strong>10 &nbsp; | &nbsp; Stride — AI & Machine Learning Roadmap</strong></summary>

<br>

<img src="https://img.shields.io/badge/Product%20Engineering-006D62?style=flat-square" alt="Product Engineering" />
<img src="https://img.shields.io/badge/Learning%20Platform-00565A?style=flat-square" alt="Learning Platform" />
<img src="https://img.shields.io/badge/Progress%20Analytics-005352?style=flat-square" alt="Progress Analytics" />

### Structured Engineering Learning Platform

A personalized learning dashboard designed to organize the journey from programming fundamentals to machine learning engineering, generative AI, and production deployment.

| Attribute | Details |
|:---|:---|
| **Stack** | HTML5, CSS3, JavaScript, Canvas API and Local Storage |
| **Scale** | 20 learning phases, 98 weeks, 40 AI skills and 744 total checkpoints |
| **Performance** | Client-side progress calculations and browser-local persistence without a backend dependency |
| **Security** | Learning records remain within the user's browser storage |
| **Impact** | Consolidates study planning, technical practice, project documentation and interview preparation |
| **Repository** | [Stride-ML-Roadmap](https://github.com/CornHaki/Stride-ML-Roadmap) · Private |

#### Platform Coverage

| Component | Scope |
|:---|---:|
| Learning Phases | 20 |
| Weekly Study Plans | 98 |
| Weekly Checklist Tasks | 686 |
| AI Engineering Skills | 40 |
| Interview Readiness Checkpoints | 18 |
| Total Checkpoints | **744** |

#### Engineering Highlights

- Interactive learning roadmap with phase and priority filters.
- Weekly timetable and task completion tracking.
- Coding practice and revision records.
- Reusable project documentation templates.
- AI engineering skill assessments.
- Interview readiness monitoring.
- Persistent local progress management.

**Engineering outcome:** A structured learning product that turns a long-term professional objective into measurable weekly activities.

</details>

<br>

<div align="center">

<a href="https://github.com/CornHaki?tab=repositories">
  <img src="https://img.shields.io/badge/Explore%20All%20Repositories-00645F?style=for-the-badge&logo=github&logoColor=white" alt="Explore All Repositories" />
</a>

</div>

## Technical skills

| Area | Tools I’ve used |
| --- | --- |
| Machine learning | Python, PyTorch, TensorFlow, Keras, scikit-learn |
| Data analysis | NumPy, pandas, Matplotlib, Seaborn, Jupyter |
| Web applications | JavaScript, React, Tailwind CSS, Vite, Flask |
| Data and delivery | Firebase, MySQL, MongoDB, Git, Linux, Docker |

<details>
<summary><strong>Full technology stack</strong></summary>

<div align="center">

### Languages

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=python,cpp,c,js&theme=dark&perline=7" alt="Python, C++, C and JavaScript" />
</a>

### Frontend Development

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=html,css,react,tailwind,vite,threejs,bootstrap&theme=dark&perline=7" alt="HTML, CSS, React, Tailwind CSS, Vite, Three.js and Bootstrap" />
</a>

### Backend & Databases

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=nodejs,django,flask,firebase,mysql,mongodb&theme=dark&perline=7" alt="Node.js, Django, Flask, Firebase, MySQL and MongoDB" />
</a>

### Artificial Intelligence & Machine Learning

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=python,tensorflow,pytorch,sklearn,opencv&theme=dark&perline=5" alt="Python, TensorFlow, PyTorch, Scikit-learn and OpenCV" />
</a>

<br><br>

<img src="https://img.shields.io/badge/NumPy-034449?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
<img src="https://img.shields.io/badge/Pandas-07464A?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
<img src="https://img.shields.io/badge/Keras-005352?style=flat-square&logo=keras&logoColor=white" alt="Keras" />
<img src="https://img.shields.io/badge/Matplotlib-00565A?style=flat-square&logo=python&logoColor=white" alt="Matplotlib" />
<img src="https://img.shields.io/badge/Seaborn-09685F?style=flat-square&logo=python&logoColor=white" alt="Seaborn" />
<img src="https://img.shields.io/badge/Jupyter-00645F?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
<img src="https://img.shields.io/badge/Google%20Colab-006D62?style=flat-square&logo=googlecolab&logoColor=white" alt="Google Colab" />

### Cloud, DevOps & Tooling

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=git,github,linux,ubuntu,docker,vercel,netlify,vscode,postman,figma&theme=dark&perline=10" alt="Git, GitHub, Linux, Ubuntu, Docker, Vercel, Netlify, VS Code, Postman and Figma" />
</a>

<br><br>

<img src="https://img.shields.io/badge/WSL-034449?style=flat-square&logo=linux&logoColor=white" alt="Windows Subsystem for Linux" />
<img src="https://img.shields.io/badge/LaTeX-07464A?style=flat-square&logo=latex&logoColor=white" alt="LaTeX" />
<img src="https://img.shields.io/badge/Obsidian-005352?style=flat-square&logo=obsidian&logoColor=white" alt="Obsidian" />
<img src="https://img.shields.io/badge/npm-00565A?style=flat-square&logo=npm&logoColor=white" alt="npm" />
<img src="https://img.shields.io/badge/Render-00645F?style=flat-square&logo=render&logoColor=white" alt="Render" />

</div>

</details>

<details>
<summary><strong>Applied ML skills and areas I’m learning</strong></summary>

My machine learning work combines mathematical foundations, practical experimentation, model evaluation, and software development.

<br>

| Domain | Proficiency | Details |
|:---|:---:|:---|
| **Mathematics for ML** | ![Foundation](https://img.shields.io/badge/Foundation-00565A?style=flat-square) | Linear algebra, calculus, probability, statistics, vectors and matrix operations |
| **Python for ML** | ![Applied](https://img.shields.io/badge/Applied-006D62?style=flat-square) | NumPy, Pandas, numerical computation and data preprocessing |
| **Data Analysis** | ![Applied](https://img.shields.io/badge/Applied-006D62?style=flat-square) | Exploratory data analysis, visualization, missing values and feature transformation |
| **Supervised Learning** | ![Applied](https://img.shields.io/badge/Applied-006D62?style=flat-square) | Regression, classification and predictive modelling |
| **Feature Engineering** | ![Applied](https://img.shields.io/badge/Applied-006D62?style=flat-square) | One-hot encoding, feature selection, normalization and standardization |
| **Neural Networks** | ![Applied](https://img.shields.io/badge/Applied-006D62?style=flat-square) | Perceptrons, multilayer networks, activation functions, backpropagation and regularization |
| **Deep Learning** | ![Project Experience](https://img.shields.io/badge/Project%20Experience-00645F?style=flat-square) | CNNs, DenseNet, EfficientNet, multi-scale attention and squeeze-and-excitation |
| **Model Evaluation** | ![Applied](https://img.shields.io/badge/Applied-006D62?style=flat-square) | Accuracy, precision, recall, F1-score, AUROC, AUPRC and confusion matrices |
| **Explainable AI** | ![Research](https://img.shields.io/badge/Research-005352?style=flat-square) | Model interpretability, attention analysis and medical signal classification |
| **Embeddings & Retrieval** | ![Project Experience](https://img.shields.io/badge/Project%20Experience-00645F?style=flat-square) | Sentence embeddings, cosine similarity, vector representations and semantic search |
| **Unsupervised Learning** | ![Learning](https://img.shields.io/badge/Learning-005F61?style=flat-square) | Clustering, distance metrics and dimensionality reduction |
| **Natural Language Processing** | ![Learning](https://img.shields.io/badge/Learning-005F61?style=flat-square) | Tokenization, text representations, attention and transformers |
| **Generative AI** | ![Exploring](https://img.shields.io/badge/Exploring-034449?style=flat-square) | LLM APIs, prompt engineering, retrieval-augmented generation and AI agents |
| **MLOps** | ![Exploring](https://img.shields.io/badge/Exploring-034449?style=flat-square) | Model serving, experiment tracking, containerization and deployment |

<br>

<div align="center">

### Machine Learning Workflow

<img src="https://img.shields.io/badge/01-Data%20Collection-034449?style=for-the-badge&labelColor=082F33" alt="Data Collection" />
<img src="https://img.shields.io/badge/02-Preprocessing-00565A?style=for-the-badge&labelColor=082F33" alt="Preprocessing" />
<img src="https://img.shields.io/badge/03-Feature%20Engineering-005352?style=for-the-badge&labelColor=082F33" alt="Feature Engineering" />

<br>

<img src="https://img.shields.io/badge/04-Model%20Training-00645F?style=for-the-badge&labelColor=082F33" alt="Model Training" />
<img src="https://img.shields.io/badge/05-Evaluation-006D62?style=for-the-badge&labelColor=082F33" alt="Evaluation" />
<img src="https://img.shields.io/badge/06-Deployment-08776B?style=for-the-badge&labelColor=082F33" alt="Deployment" />

</div>

</details>

## Experience

**Web Development Intern · Prodigy InfoTech**  
January 2025 · Remote  
Built five frontend projects, including a weather app using an external API and an interactive stopwatch.

**Web Development Intern · CodSoft**  
November – December 2024 · Remote  
Developed a portfolio, the Innovexa landing page and a calculator using HTML, CSS and JavaScript.

**Student contributor · Namami Tourism**  
Reproduced interface defects, helped implement fixes and checked that the affected workflows worked as expected.

<details>
<summary><strong>Internship assignments and testing responsibilities</strong></summary>

#### Web Development Intern · Prodigy InfoTech

*Remote*

<img src="https://img.shields.io/badge/January%202025-00565A?style=flat-square&logo=googlecalendar&logoColor=white" alt="January 2025" />
<img src="https://img.shields.io/badge/Virtual%20Internship-034449?style=flat-square" alt="Virtual Internship" />

<br>

Developed interactive web applications as part of a structured frontend development internship, focusing on responsive layouts, JavaScript programming, and external API integration.

**Scope of Work**

- Developed an interactive navigation component with scroll-based behaviour.
- Implemented a stopwatch with timing controls and state management.
- Built a browser-based Tic-Tac-Toe application.
- Designed and implemented a personal portfolio website.
- Developed a weather application using external API data.
- Practised version control and repository-based project delivery.

**Skills**

![HTML5](https://img.shields.io/badge/HTML5-034449?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-00565A?style=flat-square&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-005352?style=flat-square&logo=javascript&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-00645F?style=flat-square)
![GitHub](https://img.shields.io/badge/GitHub-006D62?style=flat-square&logo=github&logoColor=white)

#### Web Development Intern · CodSoft

*Remote*

<img src="https://img.shields.io/badge/15%20Nov%202024%20–%2015%20Dec%202024-00565A?style=flat-square&logo=googlecalendar&logoColor=white" alt="November to December 2024" />
<img src="https://img.shields.io/badge/Virtual%20Internship-034449?style=flat-square" alt="Virtual Internship" />

<br>

Developed frontend applications through practical assignments involving website design, interactive interfaces, and JavaScript-based application logic.

**Scope of Work**

- Built a responsive personal portfolio.
- Designed the Innovexa landing page.
- Developed a browser-based calculator.
- Implemented reusable visual components and responsive layouts.
- Practised debugging and browser-based interface testing.

**Skills**

![HTML5](https://img.shields.io/badge/HTML5-034449?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-00565A?style=flat-square&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-005352?style=flat-square&logo=javascript&logoColor=white)
![Responsive Design](https://img.shields.io/badge/Responsive%20Design-00645F?style=flat-square)
![UI Development](https://img.shields.io/badge/UI%20Development-006D62?style=flat-square)

#### Software Testing & Bug Fixing · Namami Tourism

*Student Project*

<img src="https://img.shields.io/badge/Student%20Contributor-00565A?style=flat-square&logo=github&logoColor=white" alt="Student Contributor" />
<img src="https://img.shields.io/badge/Quality%20Assurance-034449?style=flat-square" alt="Quality Assurance" />

<br>

Contributed to the testing and improvement of a tourism-oriented software application through functional verification and defect resolution.

**Scope of Work**

- Identified interface and application behaviour issues.
- Reproduced and investigated software defects.
- Assisted with bug fixes and functional verification.
- Evaluated usability and application consistency.

**Skills**

![Testing](https://img.shields.io/badge/Software%20Testing-034449?style=flat-square)
![Debugging](https://img.shields.io/badge/Debugging-00565A?style=flat-square)
![QA](https://img.shields.io/badge/Quality%20Assurance-005352?style=flat-square)
![Problem Solving](https://img.shields.io/badge/Problem%20Solving-00645F?style=flat-square)

</details>

### Education

<a href="https://cottonuniversity.ac.in/">
  <img src="https://img.shields.io/badge/MCA-Cotton%20University-006D62?style=flat-square&logo=googlescholar&logoColor=white&labelColor=082F33" alt="MCA at Cotton University" />
</a>
<a href="https://cottonuniversity.ac.in/">
  <img src="https://img.shields.io/badge/B.Sc.-Physics-09685F?style=flat-square&logo=academia&logoColor=white&labelColor=082F33" alt="B.Sc. Physics" />
</a>
<a href="https://www.google.com/maps/search/Guwahati+Assam+India">
  <img src="https://img.shields.io/badge/Guwahati-Assam%2C%20India-08776B?style=flat-square&logo=googlemaps&logoColor=white&labelColor=082F33" alt="Guwahati, Assam, India" />
</a>

<details>
<summary><strong>Academic and engineering milestones</strong></summary>

<div align="center">

| Recognition | Details |
|:---|:---|
| **Academic Excellence** | Secured **94.4%** in Higher Secondary examinations |
| **Physics Graduate** | Completed a Bachelor of Science degree in Physics at Cotton University |
| **Postgraduate Education** | Pursuing a Master of Computer Applications at Cotton University |
| **NeuroHack Participation** | Developed NeuroMemory for the IITG.ai × Smallest.ai hackathon |
| **Medical AI Research Project** | Compared four deep learning architectures for myocardial infarction detection |
| **ECG Classification** | Achieved a best experimental AUROC of **0.9279** on PTB-XL |
| **Machine Learning Development** | Built predictive models for customer churn, credit classification and employee attrition |
| **Large Dataset Experimentation** | Developed a multiclass neural network using **99,960 financial records** |
| **Web Development Experience** | Undertook virtual internships with CodSoft and Prodigy InfoTech |
| **Full-Stack Product Development** | Built applications across logistics, healthcare, automotive services and personal productivity |
| **AI Learning Platform** | Developed a structured 98-week AI and ML learning dashboard with 744 checkpoints |

</div>

</details>

## Current focus

I’m learning how to evaluate retrieval quality, compare neural networks against simple baselines and serve trained models through APIs.

<details>
<summary><strong>Explore my learning plan and current builds</strong></summary>

```yaml
Dimpal_Baishya:

  Education:
    University: "Cotton University"
    Current_Degree: "Master of Computer Applications"
    Previous_Degree: "Bachelor of Science in Physics"

  Career_Objective: "Machine Learning Engineer"

  Learning:
    Software_Engineering:
      - Data Structures and Algorithms
      - Object-Oriented Programming
      - Design and Analysis of Algorithms
      - Database Management Systems
      - Operating Systems
      - Computer Networks
      - System Design
      - Software Architecture

    Mathematics:
      - Linear Algebra
      - Probability and Statistics
      - Multivariable Calculus
      - Numerical Optimization
      - Matrix Operations

    Machine_Learning:
      - Supervised Learning
      - Unsupervised Learning
      - Reinforcement Learning
      - Feature Engineering
      - Model Evaluation
      - Hyperparameter Optimization
      - Performance Benchmarking

    Deep_Learning:
      - Artificial Neural Networks
      - Convolutional Neural Networks
      - Recurrent Neural Networks
      - LSTM and GRU
      - Attention Mechanisms
      - Transformers
      - Transfer Learning
      - Explainable AI

  Building:
    - End-to-End Machine Learning Applications
    - Intelligent Full-Stack Products
    - Predictive Analytics Systems
    - AI-Powered Productivity Tools
    - University Email Infrastructure
    - Reproducible ML Experiments

  Exploring:
    Generative_AI:
      - Large Language Models
      - Prompt Engineering
      - Structured Outputs
      - Hugging Face
      - OpenAI API
      - Claude API
      - Gemini API
      - Ollama

    Retrieval_Systems:
      - Text Embeddings
      - Semantic Search
      - Vector Databases
      - Retrieval-Augmented Generation
      - LangChain
      - LlamaIndex
      - Pinecone
      - pgvector

    Agentic_AI:
      - Tool Calling
      - Model Context Protocol
      - LangGraph
      - Multi-Agent Systems
      - AI Evaluation
      - Guardrails

    Production_ML:
      - FastAPI
      - Docker
      - AWS
      - MLflow
      - CI/CD
      - Model Monitoring
      - Data Drift Detection

  Open_To:
    - Machine Learning Internships
    - AI Engineering Opportunities
    - Software Engineering Roles
    - Full-Stack Development
    - Open-Source Contributions
    - Research Collaborations
    - Hackathons

  Engineering_Principles:
    - Write maintainable code
    - Understand mathematical foundations
    - Measure before optimizing
    - Evaluate models honestly
    - Build for real user requirements
    - Document engineering decisions
    - Learn through implementation
```

</details>

## GitHub activity

<div align="center">

<a href="https://github.com/CornHaki">
  <img src="https://komarev.com/ghpvc/?username=CornHaki&label=PROFILE+VIEWS&color=006D62&style=flat-square" alt="Profile views" />
</a>
<a href="https://github.com/CornHaki?tab=followers">
  <img src="https://img.shields.io/github/followers/CornHaki?label=Followers&style=flat-square&logo=github&logoColor=white&color=09685F&labelColor=082F33" alt="GitHub followers" />
</a>
<a href="https://github.com/CornHaki?tab=repositories">
  <img src="https://img.shields.io/github/stars/CornHaki?affiliations=OWNER&label=Stars&style=flat-square&logo=github&logoColor=white&color=08776B&labelColor=082F33" alt="GitHub stars" />
</a>

</div>

<details>
<summary><strong>Statistics, languages and contribution history</strong></summary>

#### GitHub Analytics

<div align="center">

<a href="https://github.com/CornHaki">
  <img width="49%" src="https://github-readme-stats.vercel.app/api?username=CornHaki&show_icons=true&include_all_commits=true&hide_border=false&border_radius=12&bg_color=071F23&title_color=70DDC0&icon_color=65CFB6&text_color=DCF5EB&border_color=034449&ring_color=6ADFC1&rank_icon=github&custom_title=GitHub%20Statistics" alt="Dimpal Baishya's GitHub Statistics" />
</a>
<a href="https://github.com/CornHaki">
  <img width="49%" src="https://streak-stats.demolab.com?user=CornHaki&theme=dark&background=071F23&border=034449&stroke=034449&ring=6ADFC1&fire=70DDC0&currStreakNum=BEF3DC&sideNums=BEF3DC&currStreakLabel=70DDC0&sideLabels=70DDC0&dates=98C5BD&border_radius=12" alt="GitHub Contribution Streak" />
</a>

<br><br>

<a href="https://github.com/CornHaki?tab=repositories">
  <img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=CornHaki&layout=compact&langs_count=8&hide_border=false&border_radius=12&bg_color=071F23&title_color=70DDC0&text_color=DCF5EB&border_color=034449&custom_title=Most%20Used%20Languages" alt="Most Used Languages" />
</a>
<a href="https://github.com/CornHaki">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=CornHaki&theme=nord&utcOffset=5.5" alt="Commit Activity by Time of Day" />
</a>

<br><br>

<a href="https://github.com/CornHaki">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=CornHaki&theme=nord" alt="GitHub Profile Summary" />
</a>

</div>

#### GitHub Trophies

<div align="center">

<a href="https://github.com/ryo-ma/github-profile-trophy">
  <img width="100%" src="https://github-profile-trophy.vercel.app/?username=CornHaki&theme=algolia&no-frame=true&no-bg=true&column=6&row=2&margin-w=12&margin-h=12" alt="GitHub Profile Trophies" />
</a>

</div>

#### Contribution Activity

<div align="center">

<a href="https://github.com/CornHaki">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=CornHaki&bg_color=071F23&color=70DDC0&line=6ADFC1&point=BEF3DC&area=true&area_color=005352&hide_border=true&radius=12&custom_title=Dimpal%20Baishya%20%7C%20Contribution%20Activity" alt="GitHub Contribution Activity Graph" />
</a>

<br><br>

<a href="https://github.com/CornHaki?tab=repositories">
  <img src="https://img.shields.io/github/last-commit/CornHaki/CornHaki?style=flat-square&logo=github&logoColor=white&label=Profile%20Updated&color=006D62&labelColor=082F33" alt="Profile Last Updated" />
</a>
<a href="https://github.com/CornHaki?tab=followers">
  <img src="https://img.shields.io/github/followers/CornHaki?style=flat-square&logo=github&logoColor=white&label=Community&color=09685F&labelColor=082F33" alt="GitHub Community" />
</a>
<a href="https://github.com/CornHaki?tab=repositories">
  <img src="https://img.shields.io/github/stars/CornHaki?affiliations=OWNER&style=flat-square&logo=github&logoColor=white&label=Repository%20Stars&color=08776B&labelColor=082F33" alt="Repository Stars" />
</a>

</div>

#### Contribution Snake

<div align="center">

<a href="https://github.com/Platane/snk">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Platane/snk/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Platane/snk/output/github-contribution-grid-snake.svg" />
    <img width="100%" alt="Contribution snake animation demonstration by Platane" src="https://raw.githubusercontent.com/Platane/snk/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</a>

<sub>Contribution grid animation demonstration by <a href="https://github.com/Platane/snk">Platane/snk</a></sub>

</div>

</details>

## Contact

For internship opportunities, research collaborations or questions about my work, email **[baishyadimpal31@gmail.com](mailto:baishyadimpal31@gmail.com)**.

[Portfolio](https://dimpalbaishya.vercel.app) · [LinkedIn](https://www.linkedin.com/in/dimpal-baishya-a008a1249/) · [All repositories](https://github.com/CornHaki?tab=repositories)
