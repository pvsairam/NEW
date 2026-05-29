# QA Automation Platform (QAP) - Complete Architecture & Technical Deep Dive

This document serves as the comprehensive architectural blueprint for the QA Automation Platform. It details the core philosophy, the technology stack, the execution engines, and every minute technical decision that makes this platform work.

---

## 1. Executive Summary

The **QA Automation Platform (QAP)** is an enterprise-grade, localized web application designed to create, execute, and manage automated testing scenarios—specifically tailored (though not limited) to complex enterprise applications like Oracle Fusion. 

Rather than relying on clunky desktop software or heavily bloated cloud platforms, this application runs entirely locally, providing a **server-rendered web dashboard** connected to a robust, asynchronous **Python backend**. It uniquely combines **deterministic browser automation** with **autonomous AI execution**, allowing for both strict regression testing and self-healing, AI-driven exploration.

---

## 2. Core Technology Stack

The project is built on a modern, highly performant Python ecosystem. Here is every tool we use and *why* we use it:

### Backend & Web Server
* **Python 3.12+**: The foundation. Python provides the best ecosystem for both browser automation (Playwright) and AI integrations.
* **FastAPI (`fastapi==0.111.0`)**: Used to build the core web server and API. 
  * *Why?* FastAPI is incredibly fast, natively supports asynchronous programming (`async/await`), and handles concurrent long-running browser tests without blocking the web UI.
* **Uvicorn (`uvicorn[standard]==0.30.1`)**: The ASGI web server that runs the FastAPI application.
* **Jinja2 (`jinja2==3.1.4`)**: The templating engine used for the frontend.
  * *Why?* Instead of building a complex React/Vue Single Page Application (SPA), we use server-side rendering (SSR). This eliminates the need for node.js build pipelines (`npm run build`), keeping the application lightweight, fast, and easy to deploy as a standalone Python app.

### Database & Storage
* **SQLite (`qa_platform.db`)**: The relational database used to store Environments, Tests, Steps, and Run Histories.
  * *Why?* SQLite is serverless and stores data in a single local file. This is perfect for a local desktop QA tool as it requires zero configuration or database installation from the user.
* **AioSQLite (`aiosqlite==0.20.0`)**: 
  * *Why?* Native SQLite is synchronous. Because FastAPI is asynchronous, using `aiosqlite` prevents database queries from blocking the main event loop while tests are running.

### Security & Logging
* **Keyring (`keyring==25.2.1`)**: Used to interact with the host operating system's native secure credential vault (e.g., Windows Credential Locker).
  * *Why?* Passwords (like Oracle Fusion credentials) are **never** stored in plain text in the SQLite database or `.env` files. They are securely vaulted in the OS.
* **Loguru (`loguru==0.7.2`)**: Used for advanced, asynchronous logging.
  * *Why?* Standard Python logging is verbose to configure. Loguru provides beautiful, thread-safe logging out-of-the-box, allowing us to capture test execution logs directly to `run.log` files inside the output directories.

---

## 3. The Execution Engines

The true power of this platform lies in its dual-engine architecture located in the `engine/` directory.

### Engine A: Deterministic Execution (Microsoft Playwright)
Located in `engine/runner.py`.

* **Tool**: `playwright==1.44.0` (Microsoft's open-source browser automation library).
* **How it works**:
  * When a standard test is executed, the backend spins up a Playwright Chromium browser.
  * Playwright steps sequentially through the database commands (`navigate`, `click`, `fill`, etc.) using strict DOM selectors.
* **Why Playwright?**
  * **Auto-waiting**: Unlike Selenium, Playwright automatically waits for elements to be visible, attached, and actionable before interacting. This completely eliminates "flaky" tests caused by loading spinners in apps like Oracle Fusion.
  * **Deep Tracing**: Playwright generates `.zip` trace files containing DOM snapshots, network requests, and console logs for every step.
  * **Native Media**: We natively record WebM execution videos and high-res PNG screenshots without needing third-party screen recorders.
  * **Security Bypasses**: It allows us to inject custom headers, bypass CORS, and disable security flags to test complex enterprise identity providers (IDCS).

### Engine B: Autonomous AI Execution (Browser-Use & GPT-4o)
Located in `engine/agent.py`.

* **Tools**: `browser-use`, `langchain_openai`, `litellm`.
* **How it works**:
  * Instead of executing strict DOM selectors, the user simply provides a plain-English description of the test scenario (e.g., *"Navigate to procurement, create a new requisition for 5 laptops, and submit"*).
  * We inject the OpenAI API key and pass the task to the `browser-use` Agent.
  * The Agent uses **GPT-4o** to literally "look" at the DOM, decide what to click, and autonomously navigate the application to achieve the goal.
* **Why AI Execution?**
  * **Zero Maintenance**: If Oracle updates their UI and changes a button's `id` from `#submit_btn` to `#btn-submit`, a Playwright test will fail. The AI agent, however, simply "sees" the Submit button and clicks it anyway. It brings "self-healing" to test automation.

---

## 4. UI & Aesthetics Architecture

* **Framework-less UI**: The frontend uses raw HTML and custom inline CSS (with Tailwind-inspired utility class names).
* **Premium Dark Mode**: We explicitly designed the UI to mimic high-end enterprise workspaces (like Vercel, Linear, or native IDEs). We use dark graphite cards (`bg-elevated`), slate borders (`border-strong`), and muted blue action buttons to prevent eye strain during long QA review sessions.
* **In-Page Previews**: We utilize pure HTML/JS Lightbox Modals (`<dialog>` or fixed overlays) to preview high-res screenshots without forcing the browser to download files or open chaotic new tabs.

---

## 5. Directory Structure Breakdown

Every file has a distinct purpose:

* `main.py` & `web/app.py`: The entry points that boot the Uvicorn server and FastAPI application lifecycle.
* **`core/`**:
  * `database.py`: Contains all async SQLite CRUD operations for Tests, Steps, Runs, and Results.
  * `models.py`: Defines the Python Enums and Data Classes representing the database schema.
  * `config.py`: Handles loading environment variables from the `.env` file.
* **`engine/`**:
  * `runner.py`: The core Microsoft Playwright execution loop.
  * `agent.py`: The autonomous AI testing loop.
  * `reporter.py`: Handles writing step results, screenshots, and logs back to the database as the test progresses.
* **`fusion/`**:
  * Contains Page Object Models (POM) specifically built to handle the complexities of Oracle Fusion (e.g., `login_page.py` handles the multi-step IDCS auth flows).
* **`reports/`**:
  * Uses `python-docx` and `openpyxl` to take the SQLite database results and compile them into formal Word Documents and Excel spreadsheets required for compliance and enterprise sign-offs.
* **`web/routes/`**:
  * The API controllers. Separated by domain (`tests.py`, `runs.py`, `settings.py`) to keep the FastAPI router clean.
* **`web/templates/`**:
  * The Jinja2 HTML files that get rendered and served to the user's browser.

---

## 6. Security & Data Flow Summary

1. User creates an environment in UI. The URL is saved to SQLite, but the password is sent to Windows Credential Manager via `keyring`.
2. User runs a test. FastAPI receives the POST request and hands it to `runner.py` in a background thread to prevent UI freezing.
3. Playwright boots headlessly, retrieves the secure password, injects it into the browser, and executes steps.
4. Outputs (Screenshots, Trace zip, WebM video, and `.log` files) are saved locally to `output/{consultant}/{pod}/run_{id}`.
5. FastAPI serves these files back to the UI via `FileResponse` endpoints, actively configured to display inline rather than forcing downloads.
