KnowFlow AI

An AI-Powered Organizational Memory and Knowledge Management System

KnowFlow AI is a Django-based organizational memory and knowledge management platform designed to capture, organize, preserve, and share institutional knowledge. It helps employees access valuable information contributed by experienced team members through a centralized, searchable knowledge base.

The AI assistant provides answers exclusively from approved organizational knowledge, helping employees find reliable information while reducing knowledge loss and repeated queries.

---

📥 Download the Project

The complete project is available directly in this repository as "NextGenAI.zip".

You do not need to download or clone the entire repository.

Follow these steps:

1. Open this GitHub repository.
2. Locate the "NextGenAI.zip" file.
3. Click the ZIP file.
4. Click the Download option.
5. Extract the downloaded ZIP file on your computer.
6. Open the extracted project folder in Visual Studio Code.

You can then follow the installation instructions below to run the project locally.

---

🎯 Project Objectives

- Preserve valuable organizational knowledge and employee experience.
- Provide a centralized platform for storing and managing knowledge.
- Help new employees learn from experienced employees.
- Make organizational information easy to search and access.
- Ensure that only approved and authorized information is used by the AI assistant.
- Reduce dependency on individual employees for repeated information.
- Improve knowledge sharing and organizational productivity.

---

🛠️ Technology Stack

Component| Technology
Backend| Python, Django
Frontend| HTML, CSS, JavaScript
Database| SQLite
AI Integration| OpenRouter API
AI Model| "openai/gpt-oss-120b:free"
Document Processing| PDF, DOCX, TXT
Knowledge Retrieval| Keyword Search and Semantic Retrieval
Development Environment| Visual Studio Code

---

✨ Main Features

1. User Authentication and Role Management

- Secure user registration and login.
- Role-based access control.
- Different permissions for administrators, experienced employees, and new employees.

2. Knowledge Contribution

- Employees can contribute organizational knowledge.
- Upload documents and share important information.
- Organize knowledge by department and category.
- Maintain a structured knowledge repository.

3. Document Management

- Support for PDF, DOCX, and TXT documents.
- Extract text from uploaded documents.
- Store and organize document content.
- Manage document approval status.

4. Knowledge Approval Workflow

- Administrators can review submitted knowledge.
- Approve or reject knowledge contributions.
- Only approved knowledge is available to the AI assistant.
- Maintain reliable and controlled organizational information.

5. AI-Powered Knowledge Assistant

- Employees can ask questions in natural language.
- Retrieve relevant information from approved organizational knowledge.
- Generate responses using the configured OpenRouter model when available.
- Display relevant source document references.
- Support follow-up questions through fresh knowledge retrieval.
- Avoid generating unsupported or fabricated information.

6. Knowledge Library

- Browse approved organizational knowledge.
- Search documents and information.
- Access relevant knowledge based on user permissions.

7. Dashboard and Analytics

- View knowledge contributions and approval activity.
- Monitor knowledge usage.
- Display relevant organizational statistics.

8. Notifications and Feedback

- Notify users about relevant knowledge activities.
- Collect feedback on AI-generated answers.
- Help administrators monitor knowledge quality.

---

🤖 AI Integration – OpenRouter

KnowFlow AI uses OpenRouter to connect to the configured language model.

Configured model: "openai/gpt-oss-120b:free"

API endpoint:
"https://openrouter.ai/api/v1/chat/completions"

Environment Configuration

Create a ".env" file in the project root directory and add:

OPENROUTER_API_KEY=your_openrouter_api_key
OPENROUTER_MODEL=openai/gpt-oss-120b:free
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1

Replace "your_openrouter_api_key" with your own OpenRouter API key.

Important: Never hardcode your API key in the source code or upload it to GitHub.

Strict Organizational Knowledge Policy

The AI assistant is designed to answer questions using only approved organizational knowledge contributed by employees.

The following rules apply:

1. Only approved knowledge and documents can be used as answer sources.
2. Pending, rejected, and archived knowledge must not be used.
3. User permissions and department-level access restrictions must be respected.
4. Every new question, including follow-up questions, must retrieve relevant approved knowledge again.
5. Previous AI-generated answers must not be treated as independent knowledge sources.
6. Answers should include references to the relevant source documents and sections.
7. Conflicting information must be identified and presented transparently.
8. The assistant must not invent information or use unrelated external knowledge to fill gaps.

Response When Information Is Unavailable

If the approved organizational knowledge base does not contain sufficient information, the assistant must respond with:

«I couldn't find this information in the approved organizational knowledge base. Please contact the relevant department or ask a knowledge administrator to provide the required information.»

The system should not generate an unsupported answer simply because a user asks a question.

Retrieval Without API Credentials

OpenRouter credentials are required for AI-generated responses.

When API credentials are unavailable, the application should still support keyword-based retrieval and display relevant approved knowledge rather than pretending to generate an AI response.

Semantic retrieval and embeddings can be used when configured, with keyword retrieval available as a fallback.

---

👥 User Roles

Role| Responsibilities
Administrator| Manage users, review contributions, approve or reject knowledge, and monitor the system.
Experienced Employee| Contribute organizational knowledge, documents, and practical experience.
New Employee| Search approved knowledge and ask questions using the AI assistant.

---

🗄️ Database and Core Modules

The application uses SQLite as its default database.

Core data modules include:

- User: User accounts, roles, and permissions.
- Department: Organizational department information.
- Knowledge: Employee-contributed organizational knowledge.
- Document: Uploaded documents and extracted content.
- Approval: Knowledge review and approval status.
- Chat History: User questions and assistant responses.
- Feedback: User feedback on generated answers.
- Notification: Relevant system notifications.

---

🔐 Security and Access Control

KnowFlow AI follows essential security practices:

- Authentication for protected application features.
- Role-based access permissions.
- Department-level knowledge access restrictions.
- Controlled knowledge approval workflows.
- Secure handling of API credentials through environment variables.
- Restriction of AI retrieval to approved and authorized knowledge.

---

📁 Project Structure

The project follows a Django application structure. The main components include:

KnowFlow-AI/
│
├── manage.py
├── requirements.txt
├── .env.example
├── README.md
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── ...
│
├── apps/
│   ├── accounts/
│   ├── knowledge/
│   ├── documents/
│   ├── chatbot/
│   ├── analytics/
│   └── notifications/
│
├── templates/
├── static/
├── media/
└── ...

Note: The structure above illustrates the main project components. Actual folder names may vary depending on the project implementation.

---

⚙️ Installation and Setup

Follow these steps to run KnowFlow AI locally.

Step 1: Download and Extract

Download "NextGenAI.zip" directly from this GitHub repository and extract it.

Open the extracted project folder in Visual Studio Code.

Step 2: Open the Terminal

Open the VS Code terminal:

Terminal → New Terminal

Step 3: Create a Virtual Environment

python -m venv .venv

Step 4: Activate the Virtual Environment

Windows:

.venv\Scripts\activate

Step 5: Install Dependencies

pip install -r requirements.txt

Step 6: Configure Environment Variables

Copy ".env.example" to ".env":

copy .env.example .env

Add your OpenRouter API key and configuration to the ".env" file.

Step 7: Apply Database Migrations

python manage.py makemigrations
python manage.py migrate

Step 8: Create Demo Data

python manage.py seed_demo

If you prefer to create an administrator account manually, run:

python manage.py createsuperuser

Step 9: Start the Development Server

python manage.py runserver

Step 10: Open the Application

Visit the following URL in your browser:

http://127.0.0.1:8000/

---

🔑 Demonstration Login Credentials

The following demonstration credentials are listed in the original project README:

Role| Username| Password
Administrator| "admin"| "Admin123!"
Experienced Employee| "employee"| "Employee123!"
New Employee| "newemployee"| "NewEmployee123!"

These credentials are intended for local demonstration. Change default passwords before using the application in a real environment.

---

🧪 Testing

Run the following commands to check the Django application and execute its tests:

Check project configuration:

python manage.py check

Check migrations:

python manage.py makemigrations

Apply migrations:

python manage.py migrate

Run application tests:

python manage.py test

---

🔄 Typical Application Workflow

1. An employee logs into KnowFlow AI.
2. An experienced employee contributes organizational knowledge or uploads a document.
3. An administrator reviews the contribution.
4. The administrator approves or rejects the submitted knowledge.
5. Approved knowledge becomes available for authorized retrieval.
6. A new employee asks a question through the AI assistant.
7. The system retrieves relevant approved knowledge.
8. The assistant responds using the retrieved evidence and provides source references.
9. If sufficient evidence is unavailable, the assistant displays the predefined unavailable-information response.

---

🌟 Key Project Principles

- Knowledge Preservation: Capture and retain valuable employee experience.
- Knowledge Sharing: Make organizational knowledge accessible to authorized employees.
- Reliability: Use approved organizational information as the basis for answers.
- Transparency: Provide references to supporting knowledge sources.
- Security: Respect user roles and department permissions.
- Accuracy: Avoid unsupported answers and fabricated information.
- Scalability: Provide a foundation for expanding organizational knowledge management.

---

📌 Conclusion

KnowFlow AI aims to transform individual employee experience into accessible organizational knowledge.

By combining structured knowledge management, document processing, approval workflows, and AI-powered retrieval, the platform helps organizations preserve valuable information and make it available to employees when they need it.

KnowFlow AI – Turning Organizational Knowledge into Collective Intelligence.
