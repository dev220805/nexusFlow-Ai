# JIRA Integration API

A FastAPI-based REST API that integrates with JIRA to retrieve, manage, and organize project data. It provides endpoints for working with boards, epics, stories, tasks, issues, comments, attachments, and project users.

## Features

- **Hierarchical Data Retrieval:** Fetch boards, epics, stories, tasks, and subtasks in a structured format.
- **Issue Management:** Create, retrieve, update, and delete JIRA issues.
- **Description Management:** Read and update issue descriptions.
- **Comments:** Retrieve existing comments and add new comments to issues.
- **Attachments:** List and upload issue attachments.
- **Project Users:** Retrieve users associated with a JIRA project.
- **Data Export:** Export complete JIRA project hierarchies into JSON files.
- **Error Handling:** Handle API errors and authentication failures with proper responses.

## Tech Stack

- Python
- FastAPI
- JIRA REST API v3
- Requests
- Pydantic
- Uvicorn
- Python-dotenv

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/boards` | Retrieve JIRA boards |
| GET | `/hierarchy` | Fetch complete project hierarchy |
| GET | `/issues/{issue_key}` | Get issue details |
| POST | `/issues` | Create a new issue |
| PUT | `/issues/{issue_id}` | Update an issue |
| DELETE | `/issues/{issue_id}` | Delete an issue |
| GET | `/issues/{issue_key}/comments` | Retrieve comments |
| POST | `/issues/{issue_key}/comments` | Add a comment |
| GET | `/issues/{issue_key}/attachments` | Retrieve attachments |
| POST | `/issues/{issue_key}/attachments` | Upload an attachment |

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd jira-fastapi-api
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory:

```env
JIRA_EMAIL=your-email@example.com
JIRA_API_TOKEN=your-api-token
JIRA_DOMAIN=your-domain.atlassian.net
```

You can generate a JIRA API token from the [Atlassian API Token Settings](https://id.atlassian.com/manage-profile/security/api-tokens).

### 4. Run the Application

```bash
uvicorn main:app --reload
```

The API will run at:

`http://localhost:8000`

## API Documentation

FastAPI automatically generates interactive API documentation.

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Key Highlights

- Integration with Atlassian JIRA REST API
- RESTful API development using FastAPI
- Hierarchical project data handling
- JSON data export
- Pydantic data validation
- Secure credential management using environment variables
- Atlassian Document Format (ADF) parsing

