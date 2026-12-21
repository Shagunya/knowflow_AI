KnowFlow AI

AI-Powered Organizational Memory and Knowledge Management System

1. Project Overview

KnowFlow AI is an AI-powered organizational memory and knowledge management system developed using Python and Django. It helps organizations preserve, manage, and retrieve valuable institutional knowledge contributed by experienced employees.

Employees can upload organizational documents, Standard Operating Procedures (SOPs), company policies, process instructions, meeting summaries, decisions, and FAQs. Other employees can retrieve this information by asking questions in natural language through an AI-powered assistant.

The system uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from approved organizational knowledge and generate answers with source references.

The main objective of KnowFlow AI is to prevent organizational knowledge loss and make previously documented employee knowledge accessible to everyone with the appropriate permissions.

2. Project Objectives

- Preserve valuable knowledge contributed by experienced employees.
- Provide centralized organizational knowledge storage.
- Enable natural-language knowledge retrieval.
- Reduce knowledge loss when experienced employees leave.
- Improve employee onboarding and knowledge sharing.
- Provide accurate answers with document references.
- Ensure secure, department-based knowledge access.
- Prevent AI-generated answers from containing unsupported organizational information.

3. Technology Stack

Component| Technology
Backend| Python, Django
Frontend| HTML5, CSS3, JavaScript
UI Framework| Bootstrap 5
Database| SQLite
Database Management| Django ORM
AI Provider| OpenRouter API
AI Model| openai/gpt-oss-120b:free
AI Architecture| Retrieval-Augmented Generation (RAG)
Semantic Search| Embeddings and Cosine Similarity
Fallback Search| Keyword-Based Retrieval
PDF Processing| pypdf
DOCX Processing| python-docx
Authentication| Django Authentication

4. Main Features

4.1 Authentication and User Management

- Secure employee login and logout.
- Administrator-controlled employee registration.
- User profiles.
- Department management.
- Role-based access control.
- Password management.

4.2 Employee Dashboard

- Personalized welcome dashboard.
- Total knowledge documents.
- Approved knowledge statistics.
- Recent contributions.
- Recent AI questions.
- Frequently accessed documents.
- Unanswered questions.
- Quick access to the AI assistant.

4.3 Knowledge Contribution

Employees can contribute organizational knowledge through:

- PDF documents.
- DOCX documents.
- TXT documents.
- Text-based knowledge.
- Standard Operating Procedures (SOPs).
- Process instructions.
- Organizational decisions.
- Meeting summaries.
- Frequently Asked Questions (FAQs).

Each knowledge submission includes a title, description, category, department, knowledge type, content, contributor, creation date, and approval status.

4.4 Document Processing

- PDF, DOCX, and TXT text extraction.
- Document validation.
- Text cleaning and processing.
- Intelligent text chunking.
- Embedding generation when configured.
- Knowledge chunk storage.
- Document processing status tracking.
- Processing error handling and retry functionality.

4.5 Knowledge Approval

Administrators can:

- View pending submissions.
- Review document contents.
- Approve or reject submissions.
- Provide rejection reasons.
- Review contributor information.
- View approval history.
- Archive outdated knowledge.

Only approved knowledge is available for general organizational search and AI-generated answers.

4.6 AI Knowledge Assistant

- Natural-language question answering.
- OpenRouter API integration.
- Retrieval-Augmented Generation (RAG).
- Source document references.
- Relevant section references.
- Follow-up conversations.
- Conversation history.
- Unanswered question tracking.
- Answer feedback.

4.7 Knowledge Library

- Search organizational knowledge.
- Filter by category.
- Filter by department.
- Filter by knowledge type.
- Sort and paginate results.
- View document details.
- View contributor information.
- Access document version history.
- Archive knowledge.

4.8 Analytics

Administrator analytics include:

- Total employees.
- Total knowledge submissions.
- Approved documents.
- Pending documents.
- Total AI questions.
- Most searched categories.
- Most accessed knowledge.
- Unanswered questions.
- Poorly rated answers.
- Department contribution statistics.

4.9 Notifications

- Submission received.
- Knowledge approved.
- Knowledge rejected.
- Knowledge updated.
- Administrative announcements.

4.10 Feedback System

Employees can provide feedback on AI-generated answers:

- Helpful.
- Not helpful.
- Report incorrect answer.
- Suggest improvement.

5. AI Integration – OpenRouter

KnowFlow AI uses OpenRouter as its external AI provider.

Configured AI Model: "openai/gpt-oss-120b:free"

API Endpoint: "https://openrouter.ai/api/v1/chat/completions"

API Configuration

Create an OpenRouter API key:

https://openrouter.ai/keys

Add the following configuration to your ".env" file:

OPENROUTER_API_KEY=your_openrouter_api_key
OPENROUTER_MODEL=openai/gpt-oss-120b:free
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1

The API key must be stored securely in environment variables and must never be hardcoded into the application source code.

AI Knowledge Retrieval Workflow

1. The employee submits a question.
2. The system identifies the employee's department and access permissions.
3. The system searches approved organizational knowledge.
4. Relevant document chunks are retrieved.
5. Retrieval relevance is calculated.
6. The system checks whether sufficient supporting information exists.
7. Retrieved context is sent to OpenRouter.
8. The configured AI model generates an answer using the retrieved knowledge.
9. The answer is displayed with relevant source references.
10. Follow-up questions trigger knowledge retrieval again.

Strict Organizational Knowledge Policy

The AI assistant must answer exclusively using approved organizational knowledge contributed by employees and stored in the database.

The AI must not:

- Use general pretrained knowledge to fill missing organizational information.
- Invent company policies or procedures.
- Guess employee responsibilities or approval authorities.
- Use external websites to answer organizational questions.
- Present unsupported assumptions as documented facts.
- Treat previous AI-generated answers as independent knowledge sources.

If the approved knowledge base does not contain sufficient information, the assistant must respond:

"I couldn't find this information in the approved organizational knowledge base. Please contact the relevant department or ask a knowledge administrator to provide the required information."

Every factual organizational answer must be supported by retrieved knowledge.

Core Principle: NO APPROVED SOURCE = NO ORGANIZATIONAL ANSWER.

Source References

AI-generated answers should display:

- Source document title.
- Relevant document section.
- Supporting information.
- Knowledge category.
- Department, where the employee is authorized to view it.

Follow-up Questions

The system maintains conversation history to understand follow-up questions.

However, every new question must retrieve supporting information from approved organizational knowledge again.

Previous AI-generated responses must never become independent sources of organizational truth.

Fallback Mode

If the OpenRouter API key is unavailable:

- The application continues running.
- Keyword-based retrieval searches actual approved database records.
- Relevant organizational information is displayed.
- Source references remain available.
- The system explains that OpenRouter configuration is required for AI-generated answers.
- No fabricated AI responses are provided.

6. User Roles

KnowFlow AI supports three primary roles:

Role| Responsibilities
Administrator| Manage employees, departments, knowledge approvals, analytics, and notifications.
Knowledge Contributor| Submit organizational knowledge and manage permitted contributions.
Knowledge Seeker| Search approved knowledge and interact with the AI assistant.

Employees can have both contributor and seeker permissions.

Department-based permissions are enforced through Django backend logic.

7. Database Models

The application uses SQLite and Django ORM.

The main database models include:

1. User/Profile
2. Department
3. KnowledgeCategory
4. KnowledgeDocument
5. KnowledgeChunk
6. KnowledgeVersion
7. AIConversation
8. ChatMessage
9. KnowledgeFeedback
10. ApprovalRecord
11. Notification
12. SearchLog

The models include appropriate relationships, primary keys, foreign keys, timestamps, status fields, validation, and database constraints.

Document embeddings are stored in SQLite when configured. No separate vector database is required.

8. Security

The application implements:

- Django authentication.
- Role-based access control.
- CSRF protection.
- Secure password storage.
- File validation.
- Restricted document access.
- User-specific conversation ownership.
- Environment-based API credentials.
- Input validation.
- Administrative audit records.
- Department-based knowledge restrictions.

Confidential knowledge is filtered according to employee permissions before retrieval and AI processing.

Uploaded documents are treated as reference data and cannot override the AI system instructions.

API keys are never exposed to frontend JavaScript.

9. Project Structure

knowflow_ai/
│
├── manage.py
├── requirements.txt
├── .env.example
├── README.md
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── accounts/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── admin.py
│
├── knowledge/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   ├── document_processor.py
│   └── services.py
│
├── assistant/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── ai_service.py
│   ├── retrieval.py
│   └── embeddings.py
│
├── analytics/
│   ├── views.py
│   ├── urls.py
│   └── services.py
│
├── notifications/
│   ├── models.py
│   ├── views.py
│   └── urls.py
│
├── templates/
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── media/
└── tests/

Additional files and modules may be included when required.

10. Installation and Setup

Follow these steps to run KnowFlow AI locally using Visual Studio Code.

Prerequisites

- Python 3.10 or newer, compatible with project dependencies.
- Visual Studio Code.
- Git (optional).

Step 1: Open the Project

Open the KnowFlow AI project folder in Visual Studio Code.

Open the integrated terminal:

"Terminal → New Terminal"

Step 2: Create a Virtual Environment

python -m venv .venv

Step 3: Activate the Virtual Environment

Windows:

.venv\Scripts\activate

macOS/Linux:

source .venv/bin/activate

Step 4: Install Dependencies

pip install -r requirements.txt

Step 5: Configure Environment Variables

Copy the example environment file.

Windows:

copy .env.example .env

macOS/Linux:

cp .env.example .env

Add your OpenRouter API key to ".env":

OPENROUTER_API_KEY=your_openrouter_api_key
OPENROUTER_MODEL=openai/gpt-oss-120b:free
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1

Step 6: Create Database Migrations

python manage.py makemigrations

Step 7: Apply Database Migrations

python manage.py migrate

Step 8: Create an Administrator Account

python manage.py createsuperuser

Follow the instructions to create your administrator account.

Step 9: Load Demonstration Data

python manage.py seed_demo

This command loads demonstration departments, employee accounts, and organizational knowledge records if the seed command is included in the project.

Step 10: Start the Development Server

python manage.py runserver

Step 11: Open the Application

Visit:

http://127.0.0.1:8000/

11. Demonstration Credentials

The following credentials are configured for the demonstration environment:

User Role| Username| Password
Administrator| admin| Admin123!
Experienced Employee| employee| Employee123!
New Employee| newemployee| NewEmployee123!

These credentials are intended for local demonstration only.

Change demonstration passwords before using the application in a shared or production environment.

12. Hackathon Demonstration Workflow

The following scenario demonstrates the main purpose of KnowFlow AI:

1. An experienced employee logs in.
2. The employee uploads an onboarding document.
3. The administrator reviews the submission.
4. The administrator approves the document.
5. A new employee logs in.
6. The new employee asks: "How do I complete my onboarding process?"
7. KnowFlow AI searches the approved organizational knowledge base.
8. Relevant document sections are retrieved.
9. OpenRouter generates an answer using the retrieved information.
10. The answer displays the source document and relevant section.
11. The employee asks a follow-up question.
12. The system retrieves supporting knowledge again.
13. The administrator reviews contributions and AI question analytics.

All demonstration answers must be generated dynamically from actual approved database records rather than hardcoded chatbot responses.

13. Testing

Run the following commands to verify the application.

Django System Check

python manage.py check

Create Migrations

python manage.py makemigrations

Apply Migrations

python manage.py migrate

Run Automated Tests

python manage.py test

Testing Coverage

The application should be tested for:

- Authentication and user permissions.
- Document uploads.
- PDF, DOCX, and TXT processing.
- Knowledge approval and rejection.
- Exclusion of pending, rejected, and archived documents.
- Database storage.
- Keyword retrieval.
- Semantic retrieval.
- Source citations.
- OpenRouter configuration.
- Exact AI model selection.
- API key loading.
- Unsupported question handling.
- Follow-up conversation grounding.
- Department restrictions.
- Conversation history.
- Feedback.
- Analytics.
- Notifications.
- API failure handling.
- Missing API fallback.

External API calls should be mocked during automated testing so the test suite does not require a real OpenRouter API key.

Only report tests as successful after actually executing them.

14. Important Project Principles

1. Organizational knowledge is the single source of truth.
2. Only approved knowledge is available for general retrieval.
3. Every factual AI answer must be supported by retrieved evidence.
4. Confidential knowledge must respect department permissions.
5. Previous AI responses cannot replace original organizational sources.
6. Unsupported questions must be acknowledged rather than guessed.
7. Original uploaded documents must be preserved.
8. Employee conversations must remain private.
9. Administrative actions must be recorded.
10. AI-generated answers must include source references.

15. Conclusion

KnowFlow AI transforms organizational knowledge into a centralized, searchable, and intelligent memory system.

It enables experienced employees to preserve their knowledge and helps other employees retrieve important organizational information through natural-language questions.

By combining Django, SQLite, document processing, Retrieval-Augmented Generation, and OpenRouter AI, KnowFlow AI provides a practical solution for organizational knowledge preservation and sharing.

KnowFlow AI – Preserve Knowledge. Connect Employees. Eliminate Knowledge Loss.
