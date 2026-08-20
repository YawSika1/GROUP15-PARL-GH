# OpenParl GH

OpenParl GH is a Django web application for organizing, searching, and analyzing Ghanaian parliamentary Hansard debates. It converts parliamentary debate records into structured data and provides tools for exploring sessions, speakers, topics, summaries, and debate analytics.

# GROUP MEMEBERS 
- OWUSU FOSU CLIFFORD 
- AMPAABENG DEGRAFT 
- ANTWI OSEI EMMANUEL 


## Project Goals

- Make parliamentary debate records easier to search and reuse.
- Structure Hansard records by session, speaker, topic, and debate segment.
- Provide speaker, constituency, party, and parliamentary leadership information.
- Support summaries and analysis of parliamentary contributions.
- Present results through searchable pages and analytical dashboards.

## Features

- Browse parliamentary sessions and Hansard files.
- Search debates by date, subject, speaker, and text.
- View individual debate segments and speaker contributions.
- Generate summaries for custom text, sessions, topics, and debate segments.
- Extract or display speakers, motions, outcomes, and action items in summaries.
- Review summary history and summary details.
- Explore analytical dashboards for parliamentary data.
- Use the Django admin site to manage imported records and generated summaries.

## Technology Stack

- Python 3
- Django 5.2
- SQLite for the included development database
- PostgreSQL support for production deployments
- Django REST Framework
- Transformers and PyTorch for text summarization
- NLTK, spaCy, scikit-learn, and pandas for text processing and analysis
- Chart.js and Plotly for visualization
- PDFMiner and pdfplumber for document processing

## Project Structure

```text
backend/
├── app/
│   ├── management/commands/   # Data collection commands
│   ├── migrations/            # Database migrations
│   ├── scheduler/             # Scheduled jobs
│   ├── templates/             # Django templates
│   ├── utils/                 # Downloading, parsing, analysis, and summarization
│   ├── models.py              # Application data models
│   ├── urls.py                # Application routes
│   └── views.py               # Web views and API handlers
├── backend/                   # Django project configuration
├── ghana_hansards/            # Hansard PDF files
├── media/                     # Uploaded media and leadership images
├── manage.py
├── requirements.txt
└── db.sqlite3
```

## Installation

Open a terminal in the project directory and create a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The summarization feature also requires Transformers and PyTorch if they are not already installed:

```powershell
pip install transformers torch
```

## Database Setup

Apply the database migrations:

```powershell
python manage.py migrate
```

To create an administrator account:

```powershell
python manage.py createsuperuser
```

## Run the Application

Start the development server:

```powershell
python manage.py runserver
```

Open the application at <http://127.0.0.1:8000/>.

The Django admin site is available at <http://127.0.0.1:8000/admin/>.

## Summarization

The summarization interface is available at:

- <http://127.0.0.1:8000/summarize/> for custom text
- <http://127.0.0.1:8000/summaries/> for summary history
- <http://127.0.0.1:8000/admin/app/summary/> for summaries in the admin site

The API endpoint is:

```text
POST /api/summarize/
```

Example request:

```powershell
curl -X POST http://127.0.0.1:8000/api/summarize/ `
  -d "text=The House discussed the motion and approved the proposal."
```

On the first summarization request, the application may download the BART model. The download can be large and may take several minutes. The summarizer automatically uses an available GPU when configured, otherwise it runs on the CPU.

## Hansard Data

Hansard files are the primary source for parliamentary debate records. The project includes utilities for downloading and processing Hansard documents. Data collection commands can be run through Django management commands, for example:

```powershell
python manage.py help
python manage.py download_hansards --help
```

Review the command help before downloading new records so that date ranges and output locations are configured correctly.

## Development Checks

Run Django's system checks and tests with:

```powershell
python manage.py check
python manage.py test
```

## Production Notes

For deployment, use PostgreSQL or another supported production database instead of the included SQLite database. Configure secret settings through environment variables, set `DEBUG=False`, configure allowed hosts, and serve static and media files through the deployment platform or a web server.

## Documentation

- `SETUP_SUMMARIZATION.md` contains the summarization setup guide.
- `SUMMARIZATION_FEATURE.md` contains additional details about the summarization feature.