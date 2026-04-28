# AI-agent-hub

## Purpose

The purpose of this repo is to set up and contain an evironment for me which hosts a set of AI agents

## Set up

I have chosen to do this in a wsl environment, if you chose a differrent one you may need to adapt.

### Pre-requisites

To run this environment, you will need:

1.  **Ollama**: For running local LLMs. [Download here](https://ollama.com/).
2.  **Python 3.10+**: The core language for the agents.
3.  **Git**: For version control.
4.  **VS Code**: (Recommended) For development.

### Setup

1.  **Clone the repository**:
    ```bash
    git clone <your-repo-url>
    cd ai-agent-hub
    ```

2.  **Install Ollama models**:
    For example, to use Llama 3:
    ```bash
    ollama run llama3
    ```

3.  **Create and activate a virtual environment**:
    ```bash
    python3 -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```

4.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

5.  **Configure Environment Variables**:
    Create a `.env` file in the root directory and add your keys (if using external providers):
    ```env
    GITHUB_TOKEN=your_github_token_here
    DISCORD_TOKEN=your_discord_token_here
    ```