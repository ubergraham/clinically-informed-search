# Clinically informed chart search

If I search a patient’s chart for “colonoscopy,” I’d like to see the actual colonoscopy report before the 47 notes reminding the patient they’re due for one.

I made this demo in 2024 to play around with combining plain old text search and retrieval-augmented generation (RAG). Text search is fast and cheap. Asking an LLM to read a bunch of notes can be slow and expensive. So which notes do we give it?

[Watch the original screencast on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7189986670551658496/)

## What makes the search “clinically informed”?

I gave the folders numbers. Seriously.

The app looks for the text you typed in the `.txt` files under the working directory, ignoring capitalization. It ranks matching documents by where they live in the chart.

| Priority | Note type |
| --- | --- |
| 1 | Procedure report |
| 2 | Discharge summary |
| 3 | Admission note |
| 4 | Progress note |

You can expand the top three matches to see the text around your search term. The model gets the **entire text of each of those notes**, one at a time, and I ask it to summarize what it found in five bullets or fewer.

Now say I’m trying to figure out *why* the patient never got the colonoscopy. I’d probably want to read the progress notes first. Try changing `rank_config` in [app.py](app.py) and see what falls out of the top three. The LLM never sees those notes.

## Run the demo

**Use synthetic notes only.** The Anthropic and Groq options send the full matching notes selected for summarization to an external service. The app also prints summaries to the terminal.

From the repository root, install the Python dependencies.

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows use .venv\Scripts\activate
python -m pip install streamlit anthropic groq ollama requests
```

Check the client setup at the top of [app.py](app.py) before launching. Both hosted clients are initialized at startup, even if you plan to use Ollama. For hosted use, supply your own keys via environment variables (e.g., `os.environ["ANTHROPIC_API_KEY"]` and `os.environ["GROQ_API_KEY"]`) in place of the hard-coded values. Keep keys out of git. For local-only use, skip the hosted client initialization and run Ollama with the `mistral` model installed.

This is the original demo. The hosted model IDs are from 2024, so check which models your account can use and update the IDs as needed.

```bash
streamlit run app.py
```

Enter a search term, choose **Anthropic**, **Mistral (Local)** or **Groq**, and click **Search and Summarize**.

[Graham Walker, MD](https://www.drgrahamwalker.com/) · [MDCalc](https://www.mdcalc.com/) · [The Physicians’ Charter for Responsible AI](https://physicianscharter.ai/)
