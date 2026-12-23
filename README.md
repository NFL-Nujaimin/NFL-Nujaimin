<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark-v2.svg">
  <img alt="Naufal Nujaimin · ML Engineer & AI Researcher · Full-Stack Developer" src="assets/banner-light-v2.svg" width="100%">
</picture>

<p align="center">
  🎓 <b>Master’s student in Information Sciences</b> at Tohoku University<br>
  💼 Open to <b>ML Engineer</b>, <b>Research Engineer</b> and <b>AI Research Intern</b> roles · Japan · Malaysia · Remote
</p>

<p align="center">
  <a href="mailto:naufal.bin.nujaimin.r1@dc.tohoku.ac.jp"><img alt="Email" src="https://img.shields.io/badge/Email-0F172A?style=flat-square"></a>
  <a href="https://nfl-nujaimin.github.io"><img alt="Website" src="https://img.shields.io/badge/Website-nfl--nujaimin.github.io-0D9488?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/naufalnujaimin"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
</p>

## About me

- 🔬 **Research at Tohoku University:** the intersection of *Federated Learning* and *Explainable AI (XAI)* for the medical industry.
- 💻 **1.5 years as a full-stack web developer** at Willowglen, building and extending industrial software products (Sep 2024 – Mar 2026).
- 🤖 **AI software engineer (freelance)** at IntelliLabs AI, building AI-powered software for clients (2024 – 2025).
- 🔧 **Software engineering intern** at NXP Malaysia, where I led an internal calibration system and equipment monitoring dashboards.
- 🏆 **Champion, ImagineHack 2024** ("Gen-AI for Global Goals"): an AI-assisted project management system.

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/NFL-Nujaimin/arxiv-recommender">📚 arXiv paper recommender</a></h3>
      Two-stage recommender over all 3.28M arXiv papers: semantic (MiniLM + FAISS) and citation-graph retrieval, a LightGBM LambdaMART ranker and SHAP "why" explanations. nDCG@10 0.251 on 4,008 held-out researchers (7× semantic search alone), 28 ms per recommendation. <a href="https://nfl-nujaimin.github.io/arxiv-recommender/">Live demo</a><br><br>
      <code>FAISS</code> <code>LightGBM</code> <code>Sentence Transformers</code> <code>SHAP</code> <code>Recommender Systems</code>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/NFL-Nujaimin/federated-learning-medmnist">🏥 Federated learning on medical images</a></h3>
      FedAvg vs FedProx across 10 simulated hospitals on PathMNIST, under IID and non-IID (Dirichlet) splits. Non-IID data cuts accuracy from 85.9% to 81.7%, and in the most skewed case FedProx recovers 1.3 points and halves the variance.<br><br>
      <code>Flower</code> <code>PyTorch</code> <code>Federated Learning</code> <code>MedMNIST</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/NFL-Nujaimin/explainable-pneumonia-classifier">🩻 Explainable pneumonia classifier</a></h3>
      ResNet-18 on chest X-rays (PneumoniaMNIST, test AUC 0.976), with Grad-CAM and Integrated Gradients compared by a deletion-curve faithfulness test: Grad-CAM wins clearly (0.390 vs 0.533). <a href="https://huggingface.co/spaces/NFL-Nujaimin/explainable-pneumonia-classifier">Live demo</a><br><br>
      <code>PyTorch</code> <code>Captum</code> <code>Grad-CAM</code> <code>ONNX</code> <code>Hugging Face</code>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/NFL-Nujaimin/clinicconnect">🩺 ClinicConnect</a></h3>
      Patient booking app and clinic web system for private clinics in Malaysia, covering queues, consultations, prescriptions and billing. Tested Firestore security rules protect medical records, and transactions prevent double bookings. Final-year project at UNITEN.<br><br>
      <code>Flutter</code> <code>Dart</code> <code>Firebase</code> <code>Firestore</code> <code>Full-Stack</code>
    </td>
  </tr>
</table>

## Tech stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tech-stack-dark-v2.svg">
  <img alt="Tech stack: Python, PyTorch, TensorFlow, Keras, scikit-learn, pandas, NumPy, Jupyter, Flower, FedAvg/FedProx, Captum, Grad-CAM, Integrated Gradients, SHAP, TypeScript, JavaScript, React, Next.js, Node.js, Express, Laravel, PHP, Flutter, REST APIs, MySQL, MongoDB, Firebase, Git, Docker, Linux, Power BI" src="assets/tech-stack-light-v2.svg" width="100%">
</picture>
