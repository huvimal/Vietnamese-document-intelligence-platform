# Vietnamese document OCR (early prototype)

A Streamlit page that reads the text in an uploaded document image with PaddleOCR.

This prototype is no longer developed. Its idea continues in [InvoiceFlow-VN](https://github.com/huvimal/InvoiceFlow-VN), which reads Vietnamese invoices and freight statements, checks the numbers and has measured results.

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

## What is here

| Part | State |
| --- | --- |
| `app.py`: upload an image and see its text | Complete page |
| `app/`: FastAPI route that stores an uploaded file | Upload only, not connected to OCR |
| `services/`: PDF pages, OCR, splitting, embeddings, Qdrant, invoice extraction, question answering | Separate building blocks, not connected to each other |
| `worker/`: Celery task | Placeholder |

## Limits

- `app.py` uses the English PaddleOCR model, so Vietnamese accents can be lost.
- `docker-compose.yml` needs a Dockerfile that has not been written.
- The upload route trusts the file name it receives, so do not expose it to the internet.
- There are no tests or accuracy measurements.
