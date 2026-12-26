# TrackMyClass

A face recognition attendance project that records classroom attendance by matching consented, registered students against camera frames. The application includes a React dashboard and a FastAPI backend for managing attendance, registrations and reports.

---

## ✨ Features

- **🧠 Deep Learning Core**: Powered by **PyTorch**, utilizing **MTCNN** for robust face detection and **FaceNet (InceptionResnetV1)** for generating high-accuracy facial embeddings.
- **⚡ Fast & Async Backend**: Built on **FastAPI** with asynchronous request handling. 
- **🎥 Real-Time Monitoring**: Process camera feeds locally using **OpenCV** with a temporal stability tracker that prevents duplicate marks and false positives.
- **📊 Interactive Admin Dashboard**: React UI for tracking active sessions, registering students, viewing attendance history, and filtering records by date and subject.
- **🗄️ Dual Database Support**: Seamlessly switch between local **SQLite** for rapid testing or cloud-based **Firebase Firestore** for production deployments.
- **📄 Extensible Exports**: Instantly download professional attendance reports in **Excel (.xlsx)** and **PDF** formats directly from the dashboard.
- **🐳 Docker Ready**: Easily containerized for cloud deployment (Azure, AWS, GCP) using the provided `Dockerfile`.

---

## 🛠️ Technology Stack

| Component         | Technology Used                                                                 |
| ----------------- | ------------------------------------------------------------------------------- |
| **Backend API**   | Python, FastAPI, Uvicorn                                                        |
| **AI Models**     | PyTorch, facenet-pytorch (MTCNN / InceptionResnetV1), OpenCV                    |
| **Databases**     | Firebase Admin SDK (Firestore), SQLite3                                         |
| **Data Export**   | Pandas, OpenPyXL (Excel), FPDF (PDF)                                            |
| **Frontend UI**   | React, TypeScript, Vite, Tailwind CSS                               |
| **Deployment**    | Docker                                                                          |
| **Shared state**  | Redis                                                                            |

---

## 🚀 Getting Started (Local Development)

### 1. Prerequisites
- **Python 3.10+**
- **Git**
- A webcam (for registering students and scanning attendance).

### 2. Installation Setup

Clone the repository and install the dependencies within a virtual environment.

```bash
git clone https://github.com/Pruthviraj141/TrackMyClass.git
cd TrackMyClass

# Create and activate virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Linux/Mac:
source venv/bin/activate

# Install requirements
pip install -r requirements.txt
```

### 3. Environment Variables
Create a `.env` file in the root directory (use `.env.example` as a template). 

```ini
DATABASE_MODE=sqlite # Change to 'firebase' for cloud syncing
ADMIN_USERNAME=admin
ADMIN_PASSWORD=replace_with_a_unique_password
SESSION_SECRET_KEY=generate_a_secure_random_string

# Only required if using Firebase
FIREBASE_CREDENTIALS_PATH=firebase.json 
```

### 4. Run the Server
Start the FastAPI server locally:

```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```
This starts the API on `http://localhost:8000`. In another terminal, start the current frontend:

```bash
cd frontend
npm install
npm run dev
```

Open the Vite URL (`http://localhost:5173`). The project also includes a Docker Compose configuration for React, FastAPI and Redis. The old frontend is retained under `legacy_frontend/`. See the [architecture notes](docs/ARCHITECTURE_CURRENT.md) and [biometric data lifecycle](docs/BIOMETRIC_DATA_LIFECYCLE.md). Use test data and consented participants; do not expose biometric or attendance records publicly.

---

## ☁️ Deployment (AWS EC2)

This application can easily be deployed on an **AWS EC2** instance using Docker or systemd. Due to PyTorch and OpenCV's memory footprint, a **t3.large** instance (or larger) is recommended.

### Prerequisites
- An EC2 instance running Ubuntu 22.04+ (t3.large minimum).
- Security Group rules: Allow inbound on ports **22 (SSH)**, **80 (HTTP)**, and **443 (HTTPS)**. Do **not** expose port 8000 externally.
- A domain name pointing to your EC2 public IP.

### Deployment Steps (via Docker)

1. SSH into your EC2 instance and clone the repository.
2. Install Docker and Docker Compose.
3. Copy `.env.example` to `.env` and fill in your secrets.
4. Run the application:
   ```bash
   docker-compose up -d --build
   ```
5. Install **Nginx** and configure the reverse proxy using the provided `nginx.conf`.
6. (Crucial for Mobile) Run **Certbot** to provision an SSL certificate. Mobile browsers require HTTPS to allow camera access via `getUserMedia`.

*Note: Avoid committing `.env` or `firebase.json` text files. Use secure secret management or environment variables.*

---

## 🤝 Contributing
Contributions, issues, and feature requests are always welcome! Feel free to check the issues page.

## 📝 License
This project is licensed under the MIT License.
