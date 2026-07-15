# Celine Esthetique — AI Nail Design Generator

A FastAPI-based AI nail art generation module developed during my AI Developer internship at TechNexus Virtual University.

This repository contains only my individual contribution to the Celine Esthetique team project.

## My Contribution

I developed the AI Nail Design Generator module, which accepts the user's preferred:

- Nail colour
- Occasion
- Design style
- Nail length

The system generates a detailed AI image prompt, creates a nail-art image, and returns a creative design name with the generated image URL.

## Main Features

- Preference-based nail design generation
- FastAPI REST API
- Input validation
- Prompt sanitisation
- Creative design-name generation
- AI-generated image download and local storage
- Firebase Storage integration
- Firestore metadata storage
- Local JSON database fallback
- Generated-design gallery
- Responsive demonstration interface
- Health-check endpoint

## API Endpoints

### Generate Nail Design

```http
POST /api/ai/generate-nail-design
```

Example request:

```json
{
  "color": "pastel pink",
  "occasion": "wedding",
  "style": "elegant",
  "length": "medium"
}
```

Example response:

```json
{
  "imageUrl": "generated-image-url",
  "prompt": "Professional nail art photography...",
  "designName": "Pastel Pink Bridal Elegance"
}
```

### View Generated Designs

```http
GET /api/ai/gallery
```

### Test Service

```http
GET /api/ai/test-nail
```

## Technologies

- Python
- FastAPI
- Pydantic
- AI Image Generation
- Pollinations.ai
- Firebase Storage
- Cloud Firestore
- REST APIs
- HTML
- CSS
- JavaScript
- HTTPX

## Project Structure

```text
├── main.py
├── config.py
├── requirements.txt
├── routers/
│   └── nail_design.py
├── services/
│   └── firebase_service.py
├── static/
│   ├── index.html
│   └── images/
└── README.md
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/MuhammadTalha-pk/celine-esthetique-ai-nail-design-generator.git
cd celine-esthetique-ai-nail-design-generator
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
uvicorn main:app --reload
```

Open:

```text
http://127.0.0.1:8000
```

Swagger documentation:

```text
http://127.0.0.1:8000/docs
```

## Internship Context

This module was developed as my individual contribution to the Celine Esthetique Luxury Beauty and Nail Salon Platform during my internship at TechNexus Virtual University.

The complete platform was a collaborative team project. This repository contains only the AI Nail Design Generator work completed by me.

### Full Team Project

- **TechNexus-VU Organization:** [github.com/TechNexus-VU](https://github.com/TechNexus-VU)
- **Complete Celine Esthetique Repository:** [TechNexus-VU/celine-esthetique](https://github.com/TechNexus-VU/celine-esthetique)

## Developer

**Muhammad Talha**

- GitHub: [MuhammadTalha-pk](https://github.com/MuhammadTalha-pk)
- LinkedIn: [muhammadtalha-pk](https://www.linkedin.com/in/muhammadtalha-pk/)
