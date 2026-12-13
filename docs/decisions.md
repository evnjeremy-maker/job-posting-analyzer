# Decisions

- The Python CLI uses argparse, Pydantic, and the Google GenAI SDK. FastAPI serves the local React frontend. The app does not require a storage service.
- One provider/model: Gemini Free tier and `gemini-3.1-flash-lite`. US$0 spending; no billing or paid fallback. Provider access must be verified with an actual local key before claiming live success.
- All development data is fictional because hosted processing sends content to Google and free-tier data can be used to improve products.
- Strict JSON plus exact quotes avoids presenting malformed or unsupported source evidence as successful extraction. It does not prove interpretation is correct.
- Separate extraction/comparison makes stage failures traceable. Omission from a self-reported profile cannot establish lack of a qualification.
- The first release is an English terminal application. Unicode is preserved, but other-language semantic quality is not measured. No scraping, database, website, automatic applications, RAG, model training, or hiring predictions.
- Three development, three validation, and three holdout fixtures keep examples separate from evaluation. The reference labels are AI-generated and AI-reviewed. Human validation is still pending.
