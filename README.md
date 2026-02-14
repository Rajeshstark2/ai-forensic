# AI Forensics System - Hybrid Multi-Layer Detection

A full-stack application for detecting AI-generated, deepfake, and manipulated content across images, videos, and text using a hybrid multi-layer forensic analysis approach.

## 🏗️ Architecture

### System Overview

```
┌─────────────────┐
│   Frontend      │  React + TypeScript + TailwindCSS
│   (Port 3000)   │
└────────┬────────┘
         │ HTTP/REST API
         ▼
┌─────────────────┐
│   Backend       │  FastAPI + Python
│   (Port 8000)   │
└────────┬────────┘
         │
         ├─── Image Analysis (ViT + Forensic Features)
         ├─── Video Analysis (Frame Sampling + Aggregation)
         └─── Text Analysis (RoBERTa + Stylometric Features)
```

### Project Structure

```
ai-project/
├── backend/                    # Python backend
│   ├── main.py                 # FastAPI server entrypoint
│   ├── services/               # Analysis services
│   │   ├── image_analyzer.py   # Image analysis pipeline
│   │   ├── video_analyzer.py   # Video analysis pipeline
│   │   └── text_analyzer.py    # Text analysis pipeline
│   ├── utils/                  # Utility functions
│   │   ├── scoring.py          # Multi-layer consensus scoring
│   │   └── helpers.py          # Helper functions
│   ├── forensic_features/      # Image forensic modules
│   │   ├── noise.py            # PRNU noise analysis
│   │   ├── ela.py              # Error Level Analysis
│   │   ├── frequency.py        # FFT frequency analysis
│   │   ├── metadata.py         # EXIF metadata extraction
│   │   ├── fingerprint.py      # GAN fingerprint (stub)
│   │   └── face_deepfake.py    # Face deepfake detection (stub)
│   └── text_forensic_features/ # Text forensic modules
│       ├── stylometric.py      # Stylometric analysis
│       ├── repetition.py      # Repetition pattern analysis
│       └── entropy.py          # Entropy analysis
├── frontend/                    # React frontend
│   └── src/
│       ├── pages/              # Page components
│       ├── components/         # UI components
│       └── lib/                # Utilities & API client
│   │   ├── analyze_image.py   # Convenience wrapper
│   │   ├── analyze_video.py    # Convenience wrapper
│   │   └── analyze_text.py     # Convenience wrapper
└── requirements.txt            # Python dependencies
```

## 🚀 Quick Start

### Prerequisites

- Python 3.9+
- Node.js 18+ and npm/yarn
- Internet connection (for downloading Hugging Face models)

### Backend Setup

1. **Create virtual environment:**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # Linux/Mac
   source venv/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run backend server:**
   ```bash
   uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
   ```

   The API will be available at `http://localhost:8000`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start development server:**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

   The frontend will be available at `http://localhost:3000` (or the port shown in terminal)

4. **Configure API URL (optional):**
   
   Create `.env` file in `frontend/` directory:
   ```env
   VITE_API_URL=http://localhost:8000
   ```

## 📡 API Endpoints

### Health Check
- `GET /health` - Check API health status

### Image Analysis
- `POST /api/analyze/image` - Analyze uploaded image file
  - **Request**: `multipart/form-data` with `file` field
  - **Response**: 
    ```json
    {
      "image_type": "Real" | "AI Generated",
      "authenticity_score": 0-100,
      "evidence": ["evidence string 1", ...],
      "subscores": {
        "cnn_score": 0.0-1.0,
        "noise_score": 0.0-1.0,
        "ela_score": 0.0-1.0,
        "freq_score": 0.0-1.0,
        "metadata_score": 0.0-1.0,
        "fingerprint_score": 0.0-1.0,
        "deepfake_suspicion": 0.0-1.0
      }
    }
    ```

### Video Analysis
- `POST /api/analyze/video` - Analyze uploaded video file
  - **Request**: `multipart/form-data` with `file` field
  - **Response**:
    ```json
    {
      "video_type": "Likely AI Generated / Deepfake" | "Likely Real",
      "authenticity_score": 0-100,
      "evidence": ["evidence string 1", ...],
      "frame_results": [...],
      "frame_count_analyzed": 16,
      "dominant_frame_type": "AI Generated",
      "dominant_frame_type_count": 12
    }
    ```

### Text Analysis
- `POST /api/analyze/text` - Analyze text content
  - **Request**: `application/json`
    ```json
    {
      "text": "text content to analyze"
    }
    ```
  - **Response**:
    ```json
    {
      "text_type": "Human" | "AI Generated",
      "authenticity_score": 0-100,
      "evidence": ["evidence string 1", ...],
      "subscores": {
        "cnn_score": 0.0-1.0,
        "stylometric_score": 0.0-1.0,
        "repetition_score": 0.0-1.0,
        "entropy_score": 0.0-1.0
      }
    }
    ```

## 🔬 Analysis Layers

### Image Analysis

1. **Deep Learning Layer** (35% weight)
   - Vision Transformer (ViT) model: `dima806/ai_vs_real_image_detection`
   - Pre-trained on CIFAKE dataset

2. **Pixel-Level Forensics** (40% combined weight)
   - **PRNU Noise Analysis** (20%): Detects camera sensor noise patterns
   - **Error Level Analysis (ELA)** (20%): Detects recompression artifacts
   - **Frequency Domain Analysis** (20%): FFT-based anomaly detection

3. **Metadata Analysis** (15% weight)
   - EXIF data extraction and integrity checking

4. **GAN Fingerprint Detection** (10% weight)
   - Placeholder for GAN-specific pattern detection

### Video Analysis

- Samples frames uniformly from video
- Applies image analysis pipeline to each frame
- Aggregates scores and evidence across frames
- Produces video-level authenticity assessment

### Text Analysis

1. **Deep Learning Layer** (35% weight)
   - RoBERTa-based text classifier

2. **Stylometric Analysis** (25% weight)
   - Sentence length variance
   - Vocabulary diversity
   - Punctuation patterns

3. **Repetition Analysis** (20% weight)
   - N-gram repetition detection
   - Word repetition patterns

4. **Entropy Analysis** (20% weight)
   - Character/word entropy
   - Perplexity approximation

## 🧪 CLI Usage

### Image Analysis
```bash
# Using module execution (recommended)
python -m backend.cli.image_cli path/to/image.jpg

# Or using convenience wrapper
python backend/cli/analyze_image.py path/to/image.jpg
```

### Video Analysis
```bash
# Using module execution (recommended)
python -m backend.cli.video_cli path/to/video.mp4 --frames 16

# Or using convenience wrapper
python backend/cli/analyze_video.py path/to/video.mp4 --frames 16
```

### Text Analysis
```bash
# Using module execution (recommended)
python -m backend.cli.text_cli "Your text here"
python -m backend.cli.text_cli --file path/to/document.txt

# Or using convenience wrapper
python backend/cli/analyze_text.py "Your text here"
python backend/cli/analyze_text.py --file path/to/document.txt
```

## 📦 Dependencies

### Backend
- `fastapi` - Web framework
- `uvicorn` - ASGI server
- `transformers` - Hugging Face models
- `torch` - PyTorch
- `opencv-python` - Video processing
- `pillow` - Image processing
- `numpy<2.0.0` - Numerical operations
- `datasets` - Hugging Face datasets

### Frontend
- React 18+
- TypeScript
- TailwindCSS
- Vite
- Lucide React (icons)

## 🎯 Features

- ✅ Multi-modal analysis (Image, Video, Text)
- ✅ Hybrid multi-layer forensic approach
- ✅ Evidence-based reporting
- ✅ Real-time analysis via web UI
- ✅ RESTful API for integration
- ✅ CORS-enabled for frontend connectivity
- ✅ Error handling and retry logic
- ✅ Modern, responsive UI

## 🔧 Development

### Running Backend Tests
```bash
# Test image analysis
python -c "from backend.services.image_analyzer import analyze_image; print(analyze_image('test.jpg'))"
```

### Running Frontend Tests
```bash
cd frontend
npm test
```

## 📝 Notes

- Models are downloaded automatically on first use
- First analysis may take longer due to model loading
- Large videos may take time to process (frame sampling helps)
- Text analysis uses base RoBERTa model (fine-tuning recommended for production)

## 🤝 Contributing

This is a research/educational project. Contributions welcome!

## 📄 License

See LICENSE file for details.
#   a i - f o r e n s i c  
 