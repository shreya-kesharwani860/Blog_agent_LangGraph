Agentic Blog Generator 2026
An Autonomous, Multi-Model Research & Content Pipeline powered by LangGraph

This repository contains a state-of-the-art agentic workflow designed to transform a simple topic into a comprehensive, researched, and visually enhanced technical blog post.

Overview
Unlike linear scripts, this system utilizes a Graph-based Architecture to manage state, handle parallel processing (fan-out), and integrate real-time web research with high-fidelity image generation.

Key Capabilities:
Intelligent Routing: Automatically decides if a topic is "Evergreen" (Closed-Book) or "Trending" (Open-Book/Research-required).

Parallel Content Generation: Scales horizontally by spinning up multiple worker nodes to write sections simultaneously.

Visual Synthesis: An editor node identifies key technical concepts and generates diagrams via FLUX.1-schnell to insert into the final Markdown.

Evidence-Backed: Integrates Tavily Search to ground technical claims in real-world data from the last 7–45 days.

The Tech Stack
Orchestration: LangGraph (State Management & Cycles)

Reasoning LLMs: Mistral Small & Llama 3.1 8B (via Groq)

Search Engine: Tavily API

Image Generation: FLUX.1-schnell (via Hugging Face Inference API)

Environment: Python 3.11+ / Hugging Face Spaces

Setup & Installation
1. Clone the Repository
Bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd langchain-agent-2026
2. Configure Environment Variables
Create a .env file in the root directory. Note: This file is listed in .gitignore and will not be pushed to GitHub.

Code snippet
# .env
Mistral_api_key=your_mistral_key
groq_api_key=your_groq_key
TAVILY_API_KEY=your_tavily_key
HF_TOKEN=your_huggingface_token
3. Install Dependencies
Bash
pip install -r requirements.txt
🧠 System Architecture
The agent follows a rigorous 4-stage lifecycle:

Planning Phase: The Router and Orchestrator nodes analyze the topic and build a structured Plan.

Research Phase: If needed, the Research node fetches high-signal snippets from the web.

Writing Phase (Parallel): The graph triggers a fan-out, assigning each blog section to an independent Worker node.

Enrichment Phase: The Reducer merges the text, while the Image Generator creates custom visuals for technical clarity.
