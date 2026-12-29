# AI-Generated Text Detector

A web app that estimates whether Korean text was written by a person or by an AI. It scores the whole text and each paragraph separately, so you can see which parts drive the result.

The classifier is [Kanana 1.5 8B](https://huggingface.co/kakaocorp/kanana-1.5-8b-instruct-2505) with a LoRA adapter. The API uses FastAPI and the interface uses React and TypeScript.

The trained LoRA adapter is not included. To run predictions you need to train your own or supply a compatible one.

![Text analyzer page with a Korean sample pasted in](assets/analyze.png)

*Paste a text of up to 2,000 characters and start the analysis. The interface is in Korean.*

![Data page showing the 11:1 imbalance between human and AI texts](assets/data.png)

*The data page explains how the training set was built, starting from 11 human texts for every AI text.*

## Training setup

| Setting | Value |
|---|---|
| Unit | Paragraphs, each labelled with its document's label |
| LoRA rank / alpha / dropout | 32 / 16 / 0.1 |
| Learning rate | 2e-5 |
| Max length | 512 tokens |
| Quantization | 4-bit NF4 |

Labels come from whole documents, so some paragraphs are mislabelled. Treat scores as a hint, not as proof of who wrote a text.

## Run locally

Backend, from the repository root:

```sh
git clone https://github.com/offbyfox/ai-generated-text-detector.git
cd ai-generated-text-detector
pip install -r requirements.txt
cd backend
cp .env.example .env     # set LORA_ADAPTER_PATH
uvicorn main:app --port 8000
```

Frontend, in a second terminal:

```sh
cd frontend
cp .env.example .env
npm install
npm run dev
```

## API

| Method | Path | Result |
|---|---|---|
| GET | `/api/health` | Model and GPU status |
| POST | `/api/predict` | AI probability for the whole text |
| POST | `/api/analyze-sentences` | Whole-text score plus a score for each paragraph |
