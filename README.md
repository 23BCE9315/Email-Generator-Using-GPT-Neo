# Email Generator using GPT-Neo

A smart AI-powered web application that generates professional and personalized emails based on user-provided details. Built with **Python, Streamlit, Hugging Face Transformers, and GPT-Neo 1.3B**.

The application simplifies email writing by turning basic event details and instructions into structured, context-aware email drafts.

---

## Features

- **AI-Powered Email Generation** – Generates personalized email drafts using GPT-Neo 1.3B.
- **Context-Aware Content** – Produces emails based on recipient details, event information, and user instructions.
- **Customizable Inputs** – Supports recipient name, event details, date, time, location, and additional instructions.
- **Interactive Web Interface** – Simple and user-friendly UI built with Streamlit.
- **Model Caching** – Avoids repeated model loading to improve performance.
- **Professional Email Drafts** – Suitable for formal invitations, announcements, and follow-up emails.

---

## Screenshots

### Home Page

![Home](https://github.com/user-attachments/assets/5034db24-5a0d-452e-98a0-15b68af9a2b7)

### Email Generation Interface

![Home2](https://github.com/user-attachments/assets/cc985177-13ea-4621-8d03-07c430c9ad7c)

### Generated Email

![Output](https://github.com/user-attachments/assets/dfdae363-214f-4ffc-af3c-fdad2952aea9)

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Streamlit | Web interface |
| GPT-Neo 1.3B | Email text generation |
| Hugging Face Transformers | Model loading and inference |
| PyTorch | Deep learning framework |

---

## How It Works

1. The user enters recipient details, event information, and additional instructions.
2. The application prepares a prompt using the provided inputs.
3. GPT-Neo 1.3B processes the prompt and generates email content.
4. The generated email is displayed in the Streamlit interface.

---

## System Architecture

The application follows a simple model-driven architecture where Streamlit handles user interaction, Python processes the inputs, and GPT-Neo generates personalized email content.

```mermaid
flowchart TD
    A["User<br/>Email Details · Instructions"]
    B["Streamlit Frontend<br/>Input Form · Generated Email Display"]
    C["Python Application<br/>Input Processing · Prompt Construction"]
    D["Hugging Face Transformers<br/>GPT-Neo 1.3B"]
    E["Email Generation<br/>Context-Aware Text Output"]
    F["Generated Email<br/>Displayed to User"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    classDef user fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef frontend fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef backend fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef model fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef output fill:#cffafe,stroke:#0891b2,color:#164e63

    class A user
    class B frontend
    class C backend
    class D,E model
    class F output
```

### Workflow

1. The user enters recipient details, event information, and instructions through Streamlit.
2. Python processes the inputs and constructs a prompt.
3. GPT-Neo 1.3B generates email content using Hugging Face Transformers.
4. The generated email is displayed in the Streamlit interface.


## Getting Started

### Prerequisites

- Python 3.10 or newer
- pip
- Internet connection for the initial model download

### Installation

Clone the repository:

```bash
git clone https://github.com/23BCE9315/Email-Generator-Using-GPT-Neo.git
cd Email-Generator-Using-GPT-Neo
```

Install dependencies:

```bash
pip install streamlit transformers torch
```

### Run the Application

```bash
streamlit run app.py
```

Open the local URL provided by Streamlit in your browser.

---

## Model

- **Model:** GPT-Neo 1.3B
- **Provider:** Hugging Face
- **Model ID:** `EleutherAI/gpt-neo-1.3B`

The model is loaded using Hugging Face Transformers and cached to avoid unnecessary reloading during application use.

---

## Limitations

- Generated emails may require manual review and editing.
- Output quality depends on the clarity and completeness of user input.
- Model inference requires sufficient memory and computational resources.
- The model may occasionally generate repetitive or irrelevant text.

---

## Future Improvements

- Add email tone selection (formal, friendly, professional).
- Support multiple email templates and use cases.
- Add email export and copy-to-clipboard functionality.
- Improve generation quality through prompt optimization.

---

## Author

**Durga Purini**

- GitHub: [23BCE9315](https://github.com/23BCE9315)
- LinkedIn: [Purini Durgamma](https://linkedin.com/in/purini-durgamma-a70510298)
