# MediInsight AI

AI-Powered Medical Report Analyzer and Intelligent Healthcare Assistant.

## Features
- User registration and login (JWT)
- PDF, image and text report upload
- Text extraction from PDFs and OCR for scanned documents/images
- Basic extraction of selected laboratory values
- Comparison only against reference ranges found in the uploaded report
- Optional local Ollama assistant
- Report history and PDF summary export

## Quick start
See `backend/README.md` and the setup instructions provided with this project.

### Backend
```powershell
cd backend
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
uvicorn app.main:app --reload
```

### Frontend (new terminal)
```powershell
cd frontend
npm install
npm run dev
```
Open http://localhost:5173

## Optional local LLM
Install Ollama, then:
```powershell
ollama pull gemma3:4b
ollama serve
```
Keep Ollama running. Configure `OLLAMA_MODEL` in `backend/.env` if you choose another installed model.

## OCR on Windows
Install Tesseract OCR and ensure `tesseract.exe` is available in PATH. Restart VS Code after changing PATH. Text-based PDFs and TXT files do not require Tesseract.

## Demo
Register an account and upload `sample_data/sample_report.txt`.

## Limitations and safety
This is an academic prototype, not a medical device or diagnostic system. The parser supports a small list of common lab names and simple text layouts. It is not a general medical-document understanding model. OCR, units, values and ranges can be misread. Verify every extracted field against the original report. No clinical interpretation, diagnosis, treatment or medication recommendations are provided.

Use synthetic or properly de-identified data only. Before any real-world deployment, add HTTPS, rate limiting, audit logs, secure secret management, encrypted storage, robust access controls, retention/deletion policies, malware scanning, input validation, clinical review and applicable legal/privacy compliance. The demo's local SQLite database and storage are not production-grade.
