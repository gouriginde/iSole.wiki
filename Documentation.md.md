Here’s the documentation in Markdown format:

```markdown
# I-Sole Application Documentation

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Codebase Structure](#codebase-structure)
3. [Setting Up the Backend](#setting-up-the-backend)
   - [Installing Dependencies](#installing-dependencies)
   - [Running the Backend](#running-the-backend)
4. [Setting Up the Frontend](#setting-up-the-frontend)
   - [Installing Dependencies](#installing-dependencies-1)
   - [Running the Frontend](#running-the-frontend-1)

## Prerequisites
Before setting up the codebase, ensure you have the following installed on your machine:
- **Python 3.10.12** (required for compatibility with TensorFlow)
- Node.js and npm (Node Package Manager)
- pip (Python package installer)

## Codebase Structure
The application is structured as follows:
```
I-Sole/
│
├── I-Sole-Backend/
│   ├── app.py
│   ├── requirements.txt
│   └── ... (other backend files)
│
└── I-Sole-Frontend/
    ├── package.json
    └── ... (other frontend files)
```

## Setting Up the Backend

### Installing Dependencies
1. Navigate to the backend directory:
   ```bash
   cd I-Sole/I-Sole-Backend
   ```

2. **Create a new virtual environment** to manage dependencies:
   ```bash
   python -m venv myenv
   source myenv/bin/activate  # On Windows use `myenv\Scripts\activate`
   ```

3. **Install the required Python packages**:
   ```bash
   pip install -r requirements.txt
   ```

### Running the Backend
1. Start the Flask server:
   ```bash
   python app.py
   ```

2. By default, the backend will run on `http://localhost:5000`. Ensure this port is open and accessible.

## Setting Up the Frontend

### Installing Dependencies
1. Navigate to the frontend directory:
   ```bash
   cd I-Sole/I-Sole-Frontend
   ```

2. Install the required Node.js packages:
   ```bash
   npm install
   ```

### Running the Frontend
1. Start the React application:
   ```bash
   npm start
   ```

2. The frontend will be available at `http://localhost:3000`. Open this URL in your web browser to access the application.
```