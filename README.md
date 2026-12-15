# Nestlé HR Assistant

A chatbot that answers questions about *The Nestlé Human Resources Policy* (September 2012). It answers only from the policy PDF and shows the PDF pages it used.

Everything is in one notebook: `Nestle_HR_Assistant.ipynb`.

## How it works (RAG pipeline)

1. **Load** the PDF (`data/the_nestle_hr_policy_pdf_2012.pdf`) with `PyPDFLoader`.
2. **Clean** it: drop the empty cover and back pages, and remove the repeated page header.
3. **Split** the text into chunks of about 800 characters (150 overlap) with `RecursiveCharacterTextSplitter`.
4. **Embed** the chunks with OpenAI `text-embedding-3-small` and store them in a **Chroma** database (`chroma_db/`).
5. **Retrieve** the 8 most relevant and varied chunks for each question (MMR search).
6. **Answer** with a GPT chat model (temperature 0) and a prompt template. The prompt tells the model to:
   - use only the retrieved policy text,
   - be short and polite,
   - answer the covered parts of a question and say what the policy does not cover,
   - reply "I could not find that in the HR policy document." only if nothing is relevant.
7. **Chat** with it in a **Gradio** interface that shows the source pages.

## Setup

1. Create a file called `.env` in the project folder (copy `.env.example`) and add your OpenAI key:
   ```
   OPENAI_API_KEY=your-openai-key-here
   ```
   Never share or commit this file. It is already in `.gitignore`.
2. Install the packages:
   ```
   pip install -r requirements.txt
   ```
3. Open `Nestle_HR_Assistant.ipynb` and select the `.venv` Python (3.13) as the kernel.
4. Click **Run All**. The Gradio chat app appears at the end of the notebook (and at http://127.0.0.1:7860).

## Model note

The project brief asks for `gpt-3.5-turbo`, but OpenAI has retired it. The notebook tries it first and automatically falls back to **`gpt-4o-mini`**, a low-cost replacement. With my key, `gpt-4o-mini` was used.

## Limitations

- **Old source:** answers depend on a 2012 document. Policies may have changed since then.
- **Small, high-level document:** it describes principles, not details such as leave days or salary bands.
- **No memory between questions:** each question is answered on its own, so follow-up questions are not understood.
- **Retrieval can miss:** if the right passage is not among the 8 retrieved chunks, the assistant may say it found nothing.
- **Source pages are approximate:** they list the pages of all retrieved chunks, including pages that were not actually used.
- **Cost and privacy:** each question calls the OpenAI API, and questions are sent to OpenAI.
- **Page numbers** are PDF pages (1–8), not the numbers printed on the policy pages.
