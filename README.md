# Hi, I'm Deepankar 👋

**B.Tech student at SRM Institute of Science and Technology** · I build data and AI projects that solve real problems in India: legal help for migrant workers, climate risk maps, AI-image forensics and big-data pipelines.

- 🔭 Working on **[Sadak Check](https://github.com/deepankarkumar1310/sadak-check)**, checking PMGSY rural roads against satellite images to help pick which ones need a ground check
- 🌱 Interested in **machine learning, data engineering and AI for social good**
- 💼 Open to **internships** in ML, data or backend engineering

---

## 🚀 Featured projects

| Project | What it does | Built with |
|---|---|---|
| ⚖️ **[NyayMitra](https://github.com/deepankarkumar1310/NyayMitra)** · [**try it →**](https://nyaymitra-cox5.onrender.com/) | Workers **speak** their problem or **photograph a document** and get step-by-step guidance in Hindi, Bengali, Tamil, Telugu, Marathi or English, grounded only in verified government sources. Flags illegal clauses in contracts and wage slips, checks pay against the minimum wage, reads answers aloud and shares them on WhatsApp. | FastAPI · React · Gemini (RAG) · Whisper · Postgres · Docker |
| 🌧️ **[India Weather Risk](https://github.com/deepankarkumar1310/india-weather-risk)** · [**live map →**](https://deepankarkumar1310.github.io/india-weather-risk/) | Scores 7-day **flood and heatwave risk for all 640 districts**, combining live forecasts with IMD thresholds and the NITI Aayog climate vulnerability index. Refreshes itself twice a day with GitHub Actions. | Python · FastAPI · Leaflet · GitHub Actions/Pages |
| 🔍 **[FakeScope](https://github.com/deepankarkumar1310/fakescope)** · [**live demo →**](https://deepankarkumar1310.github.io/fakescope/) | Detects **AI-generated images** with a dual-stream network that looks at pixels and the Fourier spectrum, explains each prediction with Grad-CAM and is stress-tested against JPEG, blur and noise. The live demo runs the model **in your browser** with ONNX. | PyTorch · ResNet-18 · Grad-CAM · FFT · ONNX |
| 🐘 **[Climate Resilience with Big Data](https://github.com/deepankarkumar1310/hadoop-ml-algorithm-)** · [**demo →**](https://deepankarkumar1310.github.io/hadoop-ml-algorithm-/) | Team project asking why some developed districts stay climate-vulnerable: **7 million district-day weather rows** processed with MapReduce, joined in Hive and modelled with Spark ML. | Hadoop · MapReduce · Hive · Spark |
| 🛰️ **[Sadak Check](https://github.com/deepankarkumar1310/sadak-check)** · *in progress* | Checks whether **PMGSY rural roads** show up in free **Sentinel-2 satellite images** the way government records say they should, road by road and year by year, to help pick which roads are worth a ground check. First test: 10 of 12 roads in Begusarai, Bihar matched to the map and visible from space. | Python · Sentinel-2 · rasterio · DuckDB · Shapely · Playwright |

---

## 🛠️ Tech stack

- **Languages:** Python · JavaScript · SQL
- **Machine learning:** PyTorch · scikit-learn · Spark MLlib · transfer learning · Grad-CAM (explainability) · model robustness testing
- **Generative AI:** Gemini API · RAG with embeddings · Whisper (speech-to-text) · browser text-to-speech
- **Model deployment:** ONNX · ONNX Runtime Web (in-browser inference) · Gradio
- **Big data:** Hadoop (HDFS, MapReduce) · Hive · Spark / PySpark · DuckDB
- **Data & geospatial:** pandas · NumPy · SciPy · Shapely · pyproj · rasterio · Sentinel-2 satellite imagery · matplotlib
- **Web:** FastAPI · React · Vite · Leaflet · REST APIs
- **Databases:** PostgreSQL (Neon) · SQLite
- **DevOps & tools:** Git · Docker (multi-stage builds) · GitHub Actions (CI and scheduled jobs) · GitHub Pages · Render · pytest · Playwright · Google Colab

---

<sub>NyayMitra, India Weather Risk and FakeScope run their test suites in GitHub Actions on every push.</sub>
