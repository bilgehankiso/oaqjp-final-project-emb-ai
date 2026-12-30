# Final Project: Emotion Detector

A Python Flask application that sends text to an IBM Watson EmotionPredict HTTP endpoint and returns five
emotion scores plus the dominant emotion.

## Overview

The Flask application forwards submitted text to a hosted IBM Watson NLP endpoint, then returns the five emotion
scores and the dominant emotion reported by that service:
- **Anger**
- **Disgust**
- **Fear**
- **Joy**
- **Sadness**

## Features

- **Emotion Detection**: Forwards text to the configured Watson endpoint and returns its emotion scores.
- **Dominant Emotion**: Includes the highest-scoring emotion in the response.
- **HTTP endpoint**: `GET /emotionDetector?textToAnalyze=...`
- **Error Handling**: Empty input is rejected; service/transport failures depend on the external endpoint.
- **Unit Tests**: Tests cover emotion labels, empty input, response shape, and score ranges.
- **Code Quality**: Static code analysis with Pylint

## Project Structure

```
emotion-detector/
├── EmotionDetection/
│   ├── __init__.py          # Package initialization
│   └── emotion_detection.py # Core emotion detection module
├── server.py                 # Flask HTTP endpoint
├── test_emotion_detection.py # Unit tests
├── requirements.txt          # Pinned Python dependencies
└── README.md                 # This file
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/bilgehankiso/oaqjp-final-project-emb-ai.git
cd oaqjp-final-project-emb-ai
```

2. Create a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Configuration

The checked-in implementation calls the configured Skills Network Watson endpoint directly with `requests`;
it does not read an API key or instance ID from configuration. Internet access to that endpoint is required.

## Usage

### Running the Web Server

```bash
python server.py
```

The server listens on Flask's default development address, `http://127.0.0.1:5000`.

### HTTP Endpoint

The endpoint uses a query parameter and returns a plain-text summary:

```bash
curl --get 'http://127.0.0.1:5000/emotionDetector' \
  --data-urlencode 'textToAnalyze=I love this so much'
```

## Running Tests

Run the tests:

```bash
python -m pytest test_emotion_detection.py -v
```

The test module also uses the standard `unittest` API:

```bash
python -m unittest test_emotion_detection -v
```

## Static Code Analysis

Run Pylint for code quality checks:

```bash
pylint EmotionDetection/ server.py
```

For a specific score:

```bash
pylint EmotionDetection/ server.py --score=yes
```

## Error Handling

The route returns HTTP 400 when the detector reports empty/invalid input. The detector handles the upstream
service's 400 response, but network errors and unexpected response formats are not documented as graceful
fallbacks.

## API Response Codes

- `200`: A text summary was returned.
- `400`: The detector returned no dominant emotion for the supplied text.
- `500`: Flask's default error response if an unhandled exception occurs.

## Technology Stack

- Python; the repository does not pin a Python runtime version.
- Flask `2.3.3`, requests `2.31.0`, IBM Watson SDK `7.0.0` (declared dependency), pylint `2.17.5`, and
  pytest `7.4.0`, as pinned in `requirements.txt`.
- The current detector makes its upstream request with `requests`.

## Architecture and Integrations

`server.py` reads `textToAnalyze`, calls `EmotionDetection.emotion_detection.emotion_detector`, and formats the
returned anger, disgust, fear, joy, sadness, and dominant-emotion values as text. The detector makes an
outbound HTTP request to the hosted Watson NLP endpoint; analysis is not performed locally.

## Roadmap and Known Limitations

- The service endpoint is fixed in the Python module and requires network access.
- Tests call the external detector rather than a local mock, so results and availability can depend on that
  service.
- No TODO/FIXME markers were found in the reviewed application code.
-

## Verification Required

- The Python version is not pinned by a project manifest.
- The repository has no `LICENSE` file; its license status needs confirmation.
- Confirm that the hosted Watson endpoint and its data handling are acceptable for submitted text.
