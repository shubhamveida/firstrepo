Act as an expert Python developer using the Google Agent Development Kit (ADK). 
I want to build a "News Intelligence Agent" designed to run via the 'adk web' interface.

Please create a clean project structure with the following files:

1. '.env': Create this file with:
   - GOOGLE_API_KEY=YOUR_API_KEY_HERE
   - # Optional: Set to TRUE if using Vertex AI instead of AI Studio
   - GOOGLE_GENAI_USE_VERTEXAI=FALSE 

2. 'agent.py': Define the agent logic.
   - Use 'from dotenv import load_dotenv' and 'load_dotenv()' at the top.
   - Define a 'root_agent' using the 'Agent' class.
   - IMPORTANT: Set the model to 'gemini-3.1-pro-preview' (the 2026 flagship).
   - Equip it with the 'google_search' tool from 'google.adk.tools'.
   - System instruction: "You are an elite News Intelligence Agent. Your goal is to provide deep-dive summaries of current events. Use the google_search tool to find the 5 most recent and authoritative sources. Format your output with a 'Key Takeaways' section, followed by a 'Context & Background' section, and include all source links."

3. 'requirements.txt': Include:
   - google-adk
   - python-dotenv
   - certifi

4. 'README.md': Provide terminal commands to:
   - Install dependencies.
   - Set the SSL_CERT_FILE (export SSL_CERT_FILE=$(python -m certifi)).
   - Launch the agent using the command: 'adk web'
