## About me

I'm a Data & Business Analyst holding an **MS in Computer Science from Boston University**. I focus on the practical middle of the analytics stack: turning raw operational records into trustworthy data models, writing automated validation checks that catch anomalies early, and building decision-ready dashboards that teams rely on every day.

Most of my work sits across **operations, people analytics, and business intelligence**—including previous roles as a **Data Analyst & Project Coordinator** at **Community Dreams Foundation** and an **Operations Analyst** at **Boston University**—with projects in flight pricing, healthcare ETL, and real-time geospatial risk modeling.

```yaml
based_in:    Boston, MA (open to relocating anywhere in the US)
looking_for: Full-time Data Analyst / Business Analyst roles
strongest:   SQL (window functions, CTEs), Python (Pandas), Power BI, Excel, Streamlit
learning:    Snowflake, Microsoft Fabric, experimentation & A/B testing
fun_fact:    Trekking, traveling, exploring new places, and night-sky astrophotography
```

---

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="[https://github.com/Avinash-1902/people-analytics-platform](https://github.com/Avinash-1902/people-analytics-platform)" target="_blank">People Analytics Platform</a></h3>
      <p>Full-cycle recruiting analytics warehouse and Streamlit dashboard built to diagnose funnel drop-offs, stage latency, and SLA bottlenecks from raw ATS logs.</p>
      <ul>
        <li><b>Data Model:</b> Structured a normalized SQLite warehouse using SQL window functions and CTEs to track stage-to-stage conversion</li>
        <li><b>Data Quality:</b> Enforced automated <code>pytest</code> validation suites and a full data dictionary to catch anomalous timestamps before load</li>
        <li><b>Decision Output:</b> Built interactive Plotly funnel charts and automated time-in-stage SLA alerts to flag recruiting bottlenecks</li>
      </ul>
      <p><b>Tech Stack:</b> Python · SQL (SQLite, CTEs, Window Functions) · Streamlit · Plotly · pytest</p>
      <p>
        <img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)" />
        <img src="[https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)" />
        <img src="[https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)" />
        <img src="[https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)" />
        <img src="[https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="[https://github.com/Avinash-1902/flight-price-analysis-boston-florida-](https://github.com/Avinash-1902/flight-price-analysis-boston-florida-)" target="_blank">Flight Price Analysis (Boston → Florida)</a></h3>
      <p>Automated fare-tracking ETL pipeline and Power BI dashboard evaluating airline pricing spreads, carrier competitiveness, and route volatility across 4 major corridors.</p>
      <ul>
        <li><b>Ingestion:</b> Built a dynamic Python web-scraping pipeline to extract commercial airfare snapshots across 4 Boston-to-Florida routes</li>
        <li><b>Transformation:</b> Standardized carrier, fare-class, and departure-window series in Pandas to compute route-level price volatility</li>
        <li><b>Decision Output:</b> Delivered an interactive Power BI dashboard comparing carrier spreads and optimal booking windows</li>
      </ul>
      <p><b>Tech Stack:</b> Python · Pandas · Power BI · Jupyter Notebook · Web Scraping ETL</p>
      <p>
        <img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)" />
        <img src="[https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)" />
        <img src="[https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)" />
        <img src="[https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="[https://github.com/Avinash-1902/seismic-risk-pipeline](https://github.com/Avinash-1902/seismic-risk-pipeline)" target="_blank">Real-Time Seismic Risk Pipeline</a></h3>
      <p>Streaming Python geospatial pipeline that ingests live USGS seismic feeds and scores regional hazard severity in real time.</p>
      <ul>
        <li><b>Ingestion:</b> Parsed 1,500+ live GeoJSON event records from the USGS API into structured Pandas DataFrames</li>
        <li><b>Risk Modeling:</b> Engineered a quantile-based <i>Surface Risk Score</i> combining magnitude, depth, and spatial clustering</li>
        <li><b>Decision Output:</b> Isolated the top 10% highest-threat seismic anomalies for automated geospatial risk mapping</li>
      </ul>
      <p><b>Tech Stack:</b> Python · Pandas · USGS REST API · GeoJSON · Statistical Modeling</p>
      <p>
        <img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)" />
        <img src="[https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)" />
        <img src="[https://img.shields.io/badge/GeoJSON-0F766E?style=for-the-badge](https://img.shields.io/badge/GeoJSON-0F766E?style=for-the-badge)" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="[https://github.com/Avinash-1902/healthdata-pipeline-engine](https://github.com/Avinash-1902/healthdata-pipeline-engine)" target="_blank">HealthData Pipeline Engine</a></h3>
      <p>Automated browser-extraction and ETL engine built to turn unstructured web health records into clean, analysis-ready tables.</p>
      <ul>
        <li><b>Extraction:</b> Engineered a headless Playwright scraper to reliably capture dynamic, multi-page health records</li>
        <li><b>Validation:</b> Implemented Pandas schema normalization, deduplication, and null-handling rules across raw extracts</li>
        <li><b>Decision Output:</b> Exported standardized, query-ready datasets designed for immediate downstream BI and statistical analysis</li>
      </ul>
      <p><b>Tech Stack:</b> Python · Playwright · Pandas · ETL Automation · Data Validation</p>
      <p>
        <img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)" />
        <img src="[https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)" />
        <img src="[https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)" />
      </p>
    </td>
  </tr>
</table>

<details>
  <summary><b>More projects &amp; research</b></summary>
  <br/>
  <ul>
    <li><b><a href="[https://github.com/artisticdrake/UNIGUIDE](https://github.com/artisticdrake/UNIGUIDE)">UniGuide — AI Campus Chatbot</a>:</b> 9-stage NLP and RAG pipeline (<code>spaCy</code>, <code>SentenceTransformers</code>, <code>SQLite</code>) resolving natural-language queries on university courses, schedules, and instructors.</li>
    <li><b><a href="[https://github.com/Avinash-1902/SafeLink](https://github.com/Avinash-1902/SafeLink)">SafeLink</a>:</b> Python link-inspection and security validation utility.</li>
    <li><b><a href="[https://github.com/Avinash-1902/Offline-Writer-Identification-Using-Handwriting-Samples-in-MATLAB](https://github.com/Avinash-1902/Offline-Writer-Identification-Using-Handwriting-Samples-in-MATLAB)">Offline Writer Identification (MATLAB)</a>:</b> Computer vision pipeline applying binarization, noise removal, edge detection, and GLCM/Gabor feature extraction to scanned handwriting samples.</li>
  </ul>
</details>

---

## Toolbox

**Data & analytics**

![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Excel](https://img.shields.io/badge/Excel%20(Power%20Query%2C%20DAX)-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

**Languages, cloud & tools**

<p>
  <img src="[https://skillicons.dev/icons?i=py,postgres,mysql,sqlite,mongodb,aws,azure,gcp,git,github,vscode,linux&theme=dark](https://skillicons.dev/icons?i=py,postgres,mysql,sqlite,mongodb,aws,azure,gcp,git,github,vscode,linux&theme=dark)" />
</p>

<!-- Bottom Animated Wave Footer -->
<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f2933,100:134e5e&height=100&section=footer](https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f2933,100:134e5e&height=100&section=footer)" width="100%" />

