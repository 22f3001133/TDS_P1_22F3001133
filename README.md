# 🚀 LLM Code Deployment

This project enables **automated build, deployment, and evaluation** of student applications using **Large Language Models (LLMs)**.  
It is part of the *LLM Code Deployment Project*, where students develop a system that can **build, deploy, update, and re-evaluate** web applications automatically.

---

## 📘 Overview

The project workflow follows three key phases:

### 🧱 1. Build
- Receive & verify incoming JSON requests containing an application brief.
- Use an **LLM-assisted generator** to create the required app.
- Deploy the generated app to **GitHub Pages** automatically.
- Notify the **evaluation API** with repository details (URL, commit, and Pages link).

### 🧪 2. Evaluate
- Instructors run automated evaluations:
  - **Static checks:** License, README quality, etc.
  - **Dynamic checks:** Functional behavior using Playwright.
  - **LLM-based checks:** Code and documentation quality.
- Evaluation results are logged and stored for each round.

### 🔁 3. Revise
- Receive a follow-up request to **update or extend** the application.
- Verify the secret and modify the app accordingly.
- Redeploy GitHub Pages and re-notify the evaluation API.

---

## ⚙️ Project Structure

```
TDS_P1_22F3001133/
│
├── Dockerfile
├── .env
├── main.py
└── requirements.txt
```

---

## 🧩 Key Files

| File | Description |
|------|--------------|
| `main.py` | Main backend script for receiving, verifying, and processing JSON requests. |
| `requirements.txt` | Python dependencies for the project. |
| `.env` | Environment variable configuration file. |
| `Dockerfile` | Containerization setup for deployment. |

---

## 🧠 Example JSON Request

```json
{
  "email": "student@example.com",
  "secret": "my_secret_token",
  "task": "captcha-solver-123",
  "round": 1,
  "nonce": "ab12-xyz",
  "brief": "Create a captcha solver that handles ?url=https://.../image.png",
  "checks": [
    "Repo has MIT license",
    "README.md is professional",
    "Page displays captcha URL passed at ?url=...",
    "Page displays solved captcha text within 15 seconds"
  ],
  "evaluation_url": "https://example.com/notify",
  "attachments": [{ "name": "sample.png", "url": "data:image/png;base64,iVBORw..." }]
}
```

---

## 🧰 Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/22f3001133/TDS_P1_22F3001133.git
cd TDS_P1_22F3001133
```

### 2. Create a Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create or edit `env.txt`:
```
SECRET_KEY=your_secret_key
GITHUB_TOKEN=your_github_token
EVALUATION_URL=https://example.com/notify
```

---

## 🐳 Docker Setup

### Build the Image
```bash
docker build -t llm-code-deployment .
```

### Run the Container
```bash
docker run -p 8000:8000 --env-file env.txt llm-code-deployment
```

---

## 🔄 Usage

### Send a Test Request
```bash
curl -X POST http://localhost:8000/api-endpoint      -H "Content-Type: application/json"      -d @json-post-requests.txt
```

### Expected Response
```json
{
  "status": "success",
  "message": "App built and deployed successfully",
  "repo_url": "https://github.com/user/repo",
  "pages_url": "https://user.github.io/repo/"
}
```

---

## 🧪 Evaluation Flow

1. **Round 1:** Initial build and deployment  
2. **Round 2:** Receive modification request and redeploy  
3. **Automated Checks:**  
   - Repo validity and license  
   - README.md and code quality via LLM  
   - Functional correctness via Playwright tests  

---

## 🔒 Security Notes

- Secrets (e.g., tokens, credentials) must **never be committed** to the repository.  
- Use `.gitignore` to exclude sensitive files.  
- Use `trufflehog` or `gitleaks` for secret scanning before every commit.

---

## 🧾 License

This project is licensed under the **MIT License** — see the `LICENSE` file for details.

---

## 👨‍💻 Author

**Sweta Priya**  
BS in Data Science & Applications, IIT Madras

---

## 🌟 Acknowledgments

- IIT Madras BS Degree Program – *Tools in Data Science*  
- LLM-assisted automation frameworks  
- GitHub API, Playwright, and OpenAI technologies

---

> 💡 *This project demonstrates an end-to-end automated development pipeline combining LLMs, CI/CD, and evaluation systems — bridging human creativity with AI-driven automation.*
