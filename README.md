# 🌊 AI-Based-Ocean-Intelligence-Platform-for-Illegal-Fishing-Detection
### An AI + Machine Learning + GIS-Based Maritime Monitoring System

The ocean is vast, and monitoring activity across it is not easy.
Fishing vessels travel across large geographical areas, AIS data can be
incomplete, and identifying unusual vessel behaviour requires more than
simply looking at location records.

This project brings together Machine Learning, anomaly detection,
geospatial analysis, live maritime event data, and Generative AI in one
platform. It is designed to help analysts explore vessel behaviour,
identify potentially relevant activity, understand fishing hotspots, and
prioritize records for further investigation.

> **Important:** This is a decision-support research prototype. A
> fishing-activity prediction, anomaly flag, AIS gap, or risk score does
> not prove that a vessel has committed an offence. Findings require
> independent human verification.

## 🚀 Project Overview

The platform analyses historical vessel movement data and retrieves
maritime events through the Global Fishing Watch (GFW) API. It combines
multiple analytical techniques to provide a broader view of maritime
activity rather than relying on a single machine learning model.

The application is built with Python and Streamlit and includes
interactive visualizations, vessel-level risk indicators, and
AI-assisted investigation report generation.

## ✨ Key Features

### 1. Historical Vessel Behaviour Analysis

-   Cleans and analyses historical AIS vessel records.
-   Performs feature engineering to describe vessel movement patterns.
-   Explores fishing-activity labels and behavioural indicators.

### 2. Machine Learning-Based Fishing Activity Classification

Three algorithms are compared: - Logistic Regression - Random Forest -
XGBoost

XGBoost achieved the strongest overall balance across the recorded
accuracy, precision, F1-score, and ROC-AUC metrics in the documented
experiment.

### 3. Anomaly Detection

-   Uses Isolation Forest to flag observations that differ from the
    analysed data pattern.
-   Provides an additional screening signal for analyst review.
-   Treats anomalies as indicators for investigation, not proof of
    wrongdoing.

### 4. Live Maritime Event Monitoring

Integrates the Global Fishing Watch API to retrieve event information,
including: - Fishing events - Loitering events - AIS-gap events

Live event availability depends on API access, query parameters, and the
data provider's coverage.

### 5. GIS-Based Spatial Intelligence

-   Visualizes vessel locations on interactive maps.
-   Explores fishing-activity hotspots.
-   Displays geographic context, including Marine Protected Area (MPA)
    boundaries where available.
-   Supports spatial risk assessment.

### 6. Vessel Risk Assessment

The historical risk assessment combines configured indicators: - Fishing
probability: 40% - Suspicious behaviour score: 30% - Spatial score: 30%

These weights are the project's configured scoring method. They should
be validated against independently reviewed cases before operational
use. Historical and live risk scores may use different methods and
should not automatically be compared as equivalent measurements.

### 7. AI-Assisted Investigation Reports

Uses the OpenAI API to generate structured summaries from selected
vessel evidence. Reports are intended to help organize information for
human review and should always be checked against the original records.

## 🧠 Machine Learning Results

The following results were recorded for the historical fishing-activity
classification experiment.

  Model                     Accuracy
  --------------------- ------------
  Logistic Regression         80.30%
  Random Forest               92.35%
  XGBoost                 **92.68%**

### XGBoost Performance

  Metric        Result
  ----------- --------
  Accuracy      92.68%
  Precision     91.24%
  Recall        89.54%
  F1-score      90.38%
  ROC-AUC       97.64%

These figures describe the documented labelled dataset and test
configuration. The target represents fishing activity in the source
data, not independently verified illegal fishing. Further evaluation
using vessel-separated and time-based test sets is needed to assess
generalization to unseen vessels and later observations.

## 🛠️ Technology Stack

  Category                   Technologies
  -------------------------- --------------------------
  Programming                Python
  Machine Learning           Scikit-learn, XGBoost
  Anomaly Detection          Isolation Forest
  Data Processing            Pandas, NumPy
  Visualization              Matplotlib, Plotly
  GIS and Spatial Analysis   GeoPandas, PyDeck
  Dashboard                  Streamlit
  Maritime Data              Global Fishing Watch API
  Generative AI              OpenAI API
  Reporting                  PDF and Excel exports

## 🏗️ System Workflow

1.  Load historical AIS and maritime event data.
2.  Clean and preprocess vessel records.
3.  Engineer vessel-behaviour features.
4.  Train and evaluate classification models.
5.  Apply anomaly detection to identify unusual observations.
6.  Retrieve live maritime events through the GFW API.
7.  Perform GIS-based spatial analysis.
8.  Calculate configured vessel risk indicators.
9.  Display historical and live results in the Streamlit dashboard.
10. Generate AI-assisted investigation summaries for human review.

## 📊 Project Outputs

The platform is designed to provide: - Historical model-performance
comparisons. - Confusion matrices and evaluation metrics. - Vessel
behaviour analysis. - Fishing hotspot maps. - Live maritime event
monitoring. - Vessel-level risk indicators. - AI-assisted investigation
reports. - PDF and Excel exports.

## ⚙️ Installation and Setup

### 1. Clone the repository

``` bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` with your GitHub username
and repository name.

### 2. Create a virtual environment

``` bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows:**

``` bash
venv\Scripts\activate
```

**macOS / Linux:**

``` bash
source venv/bin/activate
```

### 4. Install dependencies

``` bash
pip install -r requirements.txt
```

### 5. Configure API credentials

Create a `.env` file in the project directory:

``` env
GFW_API_TOKEN=your_gfw_api_token
OPENAI_API_KEY=your_openai_api_key
```

Keep the actual credentials private. Do not commit `.env` to GitHub. If
the application uses Streamlit secrets or environment variables instead,
follow the configuration expected by your code.

### 6. Run the application

``` bash
streamlit run live.py
```

If your project has a separate historical dashboard, run it using the
corresponding entry-point file.

## 🔐 Security and Data Notes

-   Never publish API tokens, passwords, private datasets, or personal
    information.
-   Add `.env` and other secret files to `.gitignore`.
-   Check the usage terms and attribution requirements for external
    datasets and APIs.
-   Live event availability depends on the external provider.
-   A missing AIS transmission can have several explanations and should
    not automatically be interpreted as intentional concealment.
-   AI-generated summaries may contain errors and must be checked
    against source evidence.

## 🔬 Limitations and Future Improvements

Potential next steps include: - Vessel-separated and time-based model
validation. - Evaluation on independently labelled vessel records. -
Explainable AI for individual vessel predictions. - Uncertainty-aware
risk assessment and clearer handling of missing evidence. - Evidence
traceability from dashboard indicators to source records. - Repeated
live API reliability and latency testing. - Evaluation of AI-generated
report consistency. - Integration of Sentinel-1 SAR imagery. -
Satellite-based oil-spill segmentation and vessel detection. - SAR--AIS
data fusion.

Satellite-based oil-spill segmentation, YOLO-based satellite vessel
detection, and SAR--AIS fusion are future extensions, not part of the
reported model-performance results in the current implementation.

## 👩‍💻 About the Project

This project was developed as part of my M.Tech Artificial Intelligence
research. I wanted to explore how Machine Learning, geospatial
technologies, live maritime data, and Generative AI could work together
to support a real-world maritime monitoring challenge.

Building this platform has given me practical experience in data
preprocessing, feature engineering, model development and evaluation,
anomaly detection, API integration, GIS analysis, dashboard development,
and AI-assisted reporting.

The project is a research and learning journey, and I look forward to
improving its validation, reliability, and real-world usefulness.

**Built with Python, curiosity, and a passion for solving real-world
problems. 🌊**

------------------------------------------------------------------------

⭐ If you find this project interesting, feel free to explore the
repository and share your feedback.
