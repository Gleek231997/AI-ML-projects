# Image → Text (Gemini)

## What this app does
- Lets you **upload an image**.
- Uses **Google Gemini** to:
  - **Extract a caption/description** from the image.
  - **Generate creative text** (story/blog) using **your prompt + the image**.
- Shows results in the UI and lets you **download a CSV**.

## How it’s structured
1. **Imports & config**
   - `streamlit` for UI, `google.generativeai` for Gemini API, `PIL.Image` to open images, `pandas` for CSV export.
   - Reads `GOOGLE_API_KEY` from environment and calls `genai.configure(api_key=...)`.

2. **Model init**
   - `model = genai.GenerativeModel("models/gemini-1.5-flash-latest")`
   - This model supports **multimodal inputs** (text + image).

3. **Core functions**
   - `image_to_text(img)`: sends only the image → returns a **caption/description**.
   - `image_and_query(img, query)`: sends `[query, img]` → returns **prompt-guided output** (story/blog).

4. **Streamlit UI**
   - Title + description.
   - `st.file_uploader(...)` for the image, `st.text_input(...)` for the prompt.
   - On **Generate**:
     - Open and preview the image.
     - Call `image_to_text(img)` → show **Extracted Details**.
     - Call `image_and_query(img, query)` → show **Generated Details**.
     - Save both into a small `DataFrame` → **Download as CSV** button.

## Minimal flow (pseudocode)
```text
read GOOGLE_API_KEY → genai.configure
init model → GenerativeModel("gemini-1.5-flash-latest")

if user clicks Generate:
  if image uploaded:
    show image preview
    extracted = image_to_text(image)
    generated = image_and_query(image, user_prompt or default)
    show extracted, generated
    allow CSV download
  else:
    warn to upload image
