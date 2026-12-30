<p align="center"><img src="./blue-observatory.svg" width="100%" alt="Vaishnavi Yadav | AI, machine learning and data science at UPES" /></p>

<p align="center"><a href="https://www.linkedin.com/in/vaishnaviyadav07/">LinkedIn</a> · <a href="#selected-work">Selected work</a> · <a href="#technical-stack">Technical Stack</a> · <a href="https://github.com/Vaishnavi-Yadav07?tab=repositories">Repositories</a></p>

I study Computer Science with a Data Science specialization at UPES. My projects focus on three retrieval problems: finding the passage behind an answer, the moment in a video that needs review, and the catalog item that looks most like a query image.

## Selected work

<table><tr>
<td width="33%" valign="top"><a href="https://github.com/Vaishnavi-Yadav07/ResearchLensAI"><img src="./blue-research.svg" alt="ResearchLens AI" width="100%"></a><p>Search a collection of papers by meaning and trace a local model’s answers back to PDF pages. Built as a CL-NLP team project.</p><a href="https://github.com/Vaishnavi-Yadav07/ResearchLensAI">Explore ResearchLens AI →</a></td>
<td width="33%" valign="top"><a href="https://github.com/Vaishnavi-Yadav07/SENTINEL-X"><img src="./blue-sentinel.svg" alt="Sentinel X" width="100%"></a><p>Review candidate events in prerecorded footage using timestamps and annotated frames. Built as a computer vision team project.</p><a href="https://github.com/Vaishnavi-Yadav07/SENTINEL-X">Explore Sentinel X →</a></td>
<td width="33%" valign="top"><a href="https://github.com/Vaishnavi-Yadav07/IntelliShop-Visual-Product-Search"><img src="./blue-visual.svg" alt="Visual Product Search System" width="100%"></a><p>Find the eight closest fashion items in a 6,000-image catalog. My IBM project internship work focused on embeddings and similarity matching.</p><a href="https://github.com/Vaishnavi-Yadav07/IntelliShop-Visual-Product-Search">Explore visual search →</a></td>
</tr></table>

## Technical Stack

| Domain | Technologies & expertise |
| --- | --- |
| **Generative AI & NLP** | RAG · Sentence-BERT · FAISS · Ollama · Qwen · Llama 3 · Prompt engineering · Semantic search |
| **Machine Learning** | scikit-learn · Classification · Regression · Feature engineering · Model evaluation |
| **Deep Learning & Computer Vision** | ResNet50 · CNNs · LSTMs · YOLOv8 · OpenCV · Image embeddings · Object tracking |
| **Data Analytics & Visualization** | Pandas · NumPy · Matplotlib · Seaborn · Power BI · Tableau · EDA |
| **Programming** | Python · Java · SQL |
| **Application Development** | FastAPI · REST APIs · Streamlit · React · TypeScript |
| **Databases & Developer Tools** | SQLite · MySQL · SQLAlchemy · Git · GitHub |

## Inside the build

<img src="./blue-paper-flow.svg" width="100%" alt="ResearchLens AI: PDF pages are embedded with Sentence-BERT, retrieved through FAISS and passed to a local Qwen model with evidence IDs." />

**Why keep the page number?** A reader can open the cited passage and check whether it supports the answer. The knowledge graph gives a separate view of how concepts appear across the paper collection.

<details><summary><strong>Inside Sentinel X</strong></summary>

A detector locates objects in sampled frames. The tracker links observations over time, and event rules flag candidates for human review. Each alert carries a timestamp so the reviewer can return to the relevant footage.

[See the video analysis diagram and evaluation notes →](https://github.com/Vaishnavi-Yadav07/SENTINEL-X#system-architecture)
</details>

<details><summary><strong>Inside Visual Product Search System</strong></summary>

Catalog images are encoded in advance as 2,048-dimensional ResNet50 vectors. At search time the query image goes through the same preprocessing and encoder. Cosine similarity ranks catalog vectors, and the FastAPI service sends the top eight matches to the React interface.

[Read the visual search case study →](https://github.com/Vaishnavi-Yadav07/IntelliShop-Visual-Product-Search)
</details>

## Experience

**IBM project internship** · AI/ML engineering on a visual product search team.  
**Aspire Hub** · Web development internship focused on debugging and documentation.  
**Deloitte Data Analytics virtual experience** · Data cleaning, visualization and communicating findings.

<details><summary><strong>More projects and interests</strong></summary>

- [ArthSaarthi AI](https://github.com/Vaishnavi-Yadav07/ArthSaarthi-AI-Intelligent-Financial-Planning-Advisory-Platform) — financial scenario analysis and local language-model explanations.
- [Tata EV data visualization](https://github.com/Vaishnavi-Yadav07/Data-visualisation-and-interpretation) — Power BI analysis of vehicle sales and battery lifecycle.
- [NLP coursework](https://github.com/Vaishnavi-Yadav07/CL-NLP_LSTM) · [Data structures and algorithms in Java](https://github.com/Vaishnavi-Yadav07/DSA).
- Shortlisted in the Smart India Hackathon internal round with Team Algorangers. Outside computing, I train in Bharatanatyam and earned a national-level Taekwondo silver medal.

</details>
