# CivicAI – Community Complaint Priority Predictor

CivicAI is a Community Service Project (CSP) developed for hostel and community complaint management. It combines a structured reporting workflow with machine-learning-based priority recommendations to help residents report issues and administrators review them.

**Live application:** [CivicAI](https://civicai-community-complaint.vercel.app/)

**Backend:** [FastAPI service](https://civicai-community-complaint.onrender.com/)

## Features

- Resident registration, login, email-based password recovery and profile management.
- Complaint submission, ID generation, history and status tracking.
- ML-assisted assignment of High, Medium or Low priority from structured complaint features.
- Separate administrator portal with complaint review, status and priority updates, registered-user view and analytics.
- Responsive web interface for laptop and mobile browsers.

The prediction is a recommendation, not a replacement for staff judgement or emergency reporting.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, CSS, Framer Motion, Lucide |
| Backend | FastAPI, Uvicorn, Python, Pydantic |
| Database and authentication | Supabase |
| Machine learning | pandas, NumPy, scikit-learn, XGBoost, joblib |
| Dataset preparation | SDV (Synthetic Data Vault) |
| Deployment | Vercel (frontend), Render (backend) |

## Project structure

```text
civicai-community-complaint/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── routes/
│   │   └── ml/
│   │       ├── predictor.py
│   │       └── community_priority_logistic_regression.pkl
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── supabaseClient.js
│   └── package.json
├── csp_final.ipynb
└── README.md
```

## Local installation (Windows / PowerShell)

Prerequisites: Git, Python 3.12, a compatible Node.js version for the installed Vite release, npm, and access to a configured Supabase project with the required tables, authentication settings and permissions.

### 1. Clone the repository

```powershell
git clone https://github.com/syamkumar81/civicai-community-complaint.git
cd civicai-community-complaint
```

### 2. Configure and run the backend

```powershell
cd backend
py -3.12 -m venv venv312
.\venv312\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create a local `backend/.env` file with your authorized Supabase configuration:

```dotenv
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_authorized_backend_key
```

The current repository expects an existing compatible Supabase schema. A clean database project must be configured before running the application. Do not commit environment files, private keys or account credentials.

Start the backend:

```powershell
uvicorn app.main:app --reload
```

- Local API: http://127.0.0.1:8000
- Interactive API documentation: http://127.0.0.1:8000/docs

### 3. Run the frontend

Open a second terminal at the repository root:

```powershell
cd frontend
npm install
npm run dev
```

Open the development URL printed by Vite (normally http://localhost:5173).

The checked-in frontend currently references the hosted backend and initializes its Supabase client in `frontend/src/supabaseClient.js`. To use a separate local environment, configure the appropriate API endpoints and client-side Supabase project URL/public key for that environment. Never place a service-role key in frontend code. Check CORS and authentication redirect URLs when changing origins.

To generate the frontend production build:

```powershell
npm run build
```

## Machine-learning dataset and evaluation

The project uses SDV-generated synthetic data, not verified historical hostel complaint records.

- Dataset: `community-SDV-v2-improved.csv`
- 20,000 records and 16 columns
- Priority distribution: High (7,000), Medium (6,500), Low (6,500)
- 13 input features: seven categorical and six numeric
- Stratified 80:20 training/test split and five-fold stratified cross-validation

The [model-development notebook](csp_final.ipynb) contains the training workflow, preprocessing, classifier evaluation and model export. The CSV itself is supplied separately by the project team and is not currently included in this repository. Place it in the notebook's working directory to rerun the experiment.

Recorded holdout results (percent):

| Classifier | Accuracy | Weighted precision | Weighted recall | Weighted F1 |
| --- | ---: | ---: | ---: | ---: |
| Decision Tree | 94.90 | 94.96 | 94.90 | 94.92 |
| Random Forest | 96.43 | 96.44 | 96.43 | 96.43 |
| Logistic Regression | 96.62 | 96.64 | 96.62 | 96.63 |
| XGBoost | 96.75 | 96.76 | 96.75 | 96.76 |

Logistic Regression was selected for deployment because of its strong holdout performance, highest recorded mean five-fold weighted F1 (96.36%) and low fold-to-fold variation. The complete preprocessing and classifier pipeline is saved in `backend/app/ml/community_priority_logistic_regression.pkl`.

These results apply to the synthetic dataset only. Real-world priority accuracy requires independent evaluation using appropriately authorized and reviewed complaint records.

## Complaint workflow

1. A resident signs in and submits a structured complaint.
2. The backend validates and maps the inputs into the trained model's feature schema.
3. The model predicts a recommended priority.
4. The complaint and priority are stored with a generated complaint identifier.
5. The resident tracks the record while an administrator reviews and updates its status or priority.

## Community Service Project team

B.Tech Computer Science and Engineering (AI & ML), Kalasalingam Academy of Research and Education.

| Member | Assigned responsibilities |
| --- | --- |
| Kummari Shyam Kumar (Team Lead) | Planning, ML evaluation, model integration and deployment |
| Vishnu Vardhan Sudarshi | Frontend interface, component design and responsiveness |
| Kamatham Venkata Charan Teja | Backend API, database integration and service workflow |
| Veduru Mohan Krishna | Dataset preparation, functional testing, field study and documentation |

**Project guide:** Dr. Bharath Singh J, Assistant Professor.

## Project status and responsible use

CivicAI is an academic prototype. The team reports successful representative functional testing of the user and administrative workflows. Independent security, real-world model validation and community-impact evaluation are not yet complete. Before handling real institutional records, strengthen authorization, database row-level security, credential handling, debug endpoint restrictions and privacy safeguards.
