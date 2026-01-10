# Chatterbox TTS Server - Complete Installation & Setup Guide

A comprehensive guide to install and configure Chatterbox TTS Server on Mac (M1/M2/M3/M4) with optional watermark removal.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation Steps](#installation-steps)
3. [Hugging Face Configuration](#hugging-face-configuration)
4. [Server Configuration](#server-configuration)
5. [Running the Server](#running-the-server)
6. [Remove Audio Watermarks](#remove-audio-watermarks)
7. [Quick Commands Reference](#quick-commands-reference)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, ensure you have:

- **Python 3.12** installed
  ```bash
  python3.12 --version
  ```
  
- **Hugging Face account** (required for model weights)
  - Sign up at: https://huggingface.co
  
- **Mac with Apple Silicon** (M1, M2, M3, or M4 processor)

- **Git** installed
  ```bash
  git --version
  ```

---

## Installation Steps

### Step 1: Create Project Directory

```bash
# Create and navigate to project directory
mkdir -p ~/local_server_tts
cd ~/local_server_tts

# Verify location
pwd
# Output: /Users/username/local_server_tts
```

### Step 2: Clone Repository

```bash
# Clone the Chatterbox TTS Server repository
git clone https://github.com/devnen/Chatterbox-TTS-Server.git
cd Chatterbox-TTS-Server

# Verify clone
ls -la
# You should see: server.py, config.yaml, requirements.txt, etc.
```

### Step 3: Create Virtual Environment

```bash
# Create Python 3.12 virtual environment
python3.12 -m venv venv

# Activate virtual environment (Mac/Linux)
source venv/bin/activate

# Verify activation - prompt should show (venv) prefix
# Example: (venv) user@MacBook-Air:~/local_server_tts/Chatterbox-TTS-Server $
```

### Step 4: Upgrade pip

```bash
# Upgrade pip to latest version
pip install --upgrade pip

# Verify pip version
pip --version
# Should show Python 3.12
```

### Step 5: Install PyTorch with MPS Support

```bash
# Install PyTorch 2.9.1 with audio support
# MPS (Metal Performance Shaders) enables GPU acceleration on Apple Silicon
pip install torch==2.9.1 torchaudio==2.9.1
```

**Why MPS?** Metal Performance Shaders accelerates PyTorch operations on Mac GPUs (3-5x faster than CPU)

### Step 6: Fix NumPy Compatibility

```bash
# Remove NumPy 2.x (incompatible with current setup)
pip uninstall numpy -y

# Install NumPy 1.x (compatible)
pip install "numpy<2"
```

### Step 7: Install Chatterbox Core

```bash
# Install Chatterbox TTS from ResembleAI repository
pip install --no-deps git+https://github.com/resemble-ai/chatterbox.git

# Install required dependencies
pip install \
  conformer==0.3.2 \
  diffusers==0.29.0 \
  resemble-perth==1.0.1 \
  transformers==4.46.3 \
  safetensors==0.5.3 \
  onnx==1.16.0
```

**Package Breakdown:**
- `conformer` - Convolutional speech model
- `diffusers` - Diffusion models for speech synthesis
- `resemble-perth` - Audio watermarking library (Perth)
- `transformers` - HuggingFace transformer models
- `safetensors` - Safe model serialization
- `onnx` - Model format support

### Step 8: Install Server Dependencies

```bash
# Install FastAPI server and utilities
pip install \
  fastapi \
  'uvicorn[standard]' \
  librosa \
  soundfile \
  pydub \
  audiotsm \
  praat-parselmouth \
  python-multipart \
  requests \
  aiofiles \
  PyYAML \
  watchdog \
  unidecode \
  inflect \
  tqdm \
  omegaconf \
  pyloudnorm \
  peft

# Install S3 tokenizer (no dependencies)
pip install --no-deps s3tokenizer
```

**What These Do:**
- `fastapi` / `uvicorn` - Web server framework
- `librosa` / `soundfile` - Audio processing
- `pydub` - Audio format conversion
- `praat-parselmouth` - Speech processing
- `python-multipart` - File upload handling
- `PyYAML` - Configuration file parsing
- `watchdog` - File monitoring
- `tqdm` - Progress bars

---

## Hugging Face Configuration

### Step 1: Create Hugging Face Account

If you don't have an account:

1. Go to https://huggingface.co
2. Click **"Sign up"**
3. Fill in the registration form:
   - Email
   - Password
   - Username
4. Confirm your email address

### Step 2: Generate API Token

1. Go to https://huggingface.co/settings/tokens
2. Click **"New token"**
3. Fill in the token details:
   - **Name:** `chatterbox-tts`
   - **Type:** Read
   - **Access:** All
4. Click **"Create token"**
5. Copy the token (you won't see it again!)

### Step 3: Login to Hugging Face CLI

```bash
# Login to HuggingFace
huggingface-cli login

# Paste your token when prompted (Cmd + V)
# Token will be saved to: ~/.huggingface/token
```

### Step 4: Verify Token

```bash
# Check that token is saved
cat ~/.huggingface/token

# Should output your token (long string)
```

**Note:** The token grants access to download model weights. Keep it secure!

---

## Server Configuration

### Edit Configuration File

```bash
# Open config file in your editor
nano config.yaml
# or
code config.yaml
```

### Change Device to MPS

Find the `tts_engine` section and update:

**BEFORE:**
```yaml
tts_engine:
  device: cpu
```

**AFTER:**
```yaml
tts_engine:
  device: mps
```

**Why MPS?**
- `cpu`: Slow (8-15 seconds per synthesis)
- `mps`: Fast (3-5 seconds per synthesis) - **Recommended for Mac**

Save the file (Cmd+S or Ctrl+S).

---

## Running the Server

### Start the Server

```bash
# Make sure you're in the correct directory
cd ~/local_server_tts/Chatterbox-TTS-Server

# Activate virtual environment (if not already active)
source venv/bin/activate

# Start the server
python server.py
```

### Expected Output

```
INFO:     Uvicorn running on http://0.0.0.0:8004
INFO:     Application startup complete
```

### Access the Web Interface

Open your browser and go to:
```
http://localhost:8004
```

You should see the Chatterbox TTS web interface with:
- Text input field
- Voice selection
- Emotion/exaggeration controls
- Generate button

### Stop the Server

Press `Ctrl+C` in the terminal to stop.

---

## Remove Audio Watermarks

**Note:** Chatterbox includes Perth watermarks by default. If you want to remove them, follow these steps.

### Why Remove Watermarks?

- **Watermark Impact:** Embedded in audio (imperceptible but detectable)
- **Use Cases:** Commercial projects, privacy-focused applications
- **Legal Note:** Watermarks help identify AI-generated content. Consider the ethical implications.

### Location of Watermark Code

Watermarks are applied in two places:

1. **Watermark Application** (where audio is processed)
   - File: `~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/vc.py` or similar
   - File: `~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/tts.py` or similar
   - File: `~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/tts_turbo.py` or similar
   - File: `~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/mtl_tts.py` or similar


### Modification 1: Remove Watermark Application

**BEFORE:**
```python
wav = wav.squeeze(0).detach().cpu().numpy()
watermarked_wav = self.watermarker.apply_watermark(wav, sample_rate=self.sr)
return torch.from_numpy(watermarked_wav).unsqueeze(0)
```

**AFTER:**
```python
wav = wav.squeeze(0).detach().cpu().numpy()
# watermarked_wav = self.watermarker.apply_watermark(wav, sample_rate=self.sr)
return torch.from_numpy(wav).unsqueeze(0)
```

**Changes:**
- Add `#` at the start of the `apply_watermark` line (comment it out)
- Change return value from `watermarked_wav` to `wav`

### Modification 2: Disable Watermarker Initialization

**BEFORE:**
```python
self.watermarker = perth.PerthImplicitWatermarker()
```

**AFTER:**
```python
# self.watermarker = perth.PerthImplicitWatermarker()
self.watermarker = None
```

**Changes:**
- Add `#` at the start to comment out initialization
- Set `self.watermarker = None` explicitly

### How to Find and Edit

#### Option A: Using VS Code or PyCharm

1. Press `Ctrl+G` (Go to Line)
2. Enter `watermarker`  
3. Make the edits as shown above
4. Save file (`Cmd+S`)

#### Option B: Using Command Line

```bash
# Find all watermark-related code
grep -n "watermark" ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/vc.py
grep -n "watermark" ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/tts.py
grep -n "watermark" ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/tts_turbo.py
grep -n "watermark" ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/mtl_tts.py


# The output will show line numbers for each match
```

#### Option C: Using sed (automated)

```bash
# Backup original files
cp chatterbox/tts.py chatterbox/tts.py.backup

# Comment out watermark application
sed -i '' 's/watermarked_wav = self.watermarker.apply_watermark/# watermarked_wav = self.watermarker.apply_watermark/g' ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/vc.py
sed -i '' 's/watermarked_wav = self.watermarker.apply_watermark/# watermarked_wav = self.watermarker.apply_watermark/g' ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/tts.py
sed -i '' 's/watermarked_wav = self.watermarker.apply_watermark/# watermarked_wav = self.watermarker.apply_watermark/g' ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/tt_turbo.py
sed -i '' 's/watermarked_wav = self.watermarker.apply_watermark/# watermarked_wav = self.watermarker.apply_watermark/g' ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/mtl_tts.py

# Fix the return statement
sed -i '' 's/return torch.from_numpy(watermarked_wav)/return torch.from_numpy(wav)/g' ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/vc.py
sed -i '' 's/return torch.from_numpy(watermarked_wav)/return torch.from_numpy(wav)/g' ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/tts.py
sed -i '' 's/return torch.from_numpy(watermarked_wav)/return torch.from_numpy(wav)/g' ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/tts_turbo.py
sed -i '' 's/return torch.from_numpy(watermarked_wav)/return torch.from_numpy(wav)/g' ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/mtl_tts.py
```

### Verify Changes

```bash
# Check that modifications were applied
grep -A2 "apply_watermark" ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/vc.py | head -5
grep -A2 "apply_watermark" ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/tts.py | head -5
grep -A2 "apply_watermark" ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/tts_turbo.py | head -5
grep -A2 "apply_watermark" ~/local_server_tts/venv/lib/python3.12/site-packages/chatterbox/mtl_tts.py | head -5
# Should show commented line

# Restart server
python server.py
```

---

## Quick Commands Reference

### Essential Commands

```bash
# Activate virtual environment
source venv/bin/activate

# Deactivate virtual environment
deactivate

# Run server
python server.py

# Check Hugging Face token
cat ~/.huggingface/token

# Update pip
pip install --upgrade pip

# List installed packages
pip list
```

### Useful Locations

```bash
# Project root
~/local_server_tts/Chatterbox-TTS-Server

# Virtual environment
~/local_server_tts/Chatterbox-TTS-Server/venv

# Hugging Face token
~/.huggingface/token

# Cached models directory
~/.cache/huggingface/hub/

# Config file
~/local_server_tts/Chatterbox-TTS-Server/config.yaml

# Server logs
# Check terminal output where you ran `python server.py`
```

### Model Management

```bash
# View downloaded models
ls -la ~/.cache/huggingface/hub/

# Clear cache (warning: will re-download models on next run)
rm -rf ~/.cache/huggingface/hub/models--*

# Check disk usage of models
du -sh ~/.cache/huggingface/hub/
```

---

## Troubleshooting

### Issue 1: "Python 3.12 not found"

**Solution:**
```bash
# Install Python 3.12 via Homebrew
brew install python@3.12

# Verify installation
python3.12 --version

# Create venv with explicit path
python3.12 -m venv venv
```

### Issue 2: "ModuleNotFoundError: No module named 'torch'"

**Solution:**
```bash
# Make sure virtual environment is activated
source venv/bin/activate

# Reinstall PyTorch
pip install torch==2.9.1 torchaudio==2.9.1
```

### Issue 3: "Hugging Face token not found"

**Solution:**
```bash
# Login again
huggingface-cli login

# Paste token when prompted
# Verify it's saved
cat ~/.huggingface/token
```

### Issue 4: Server runs slow (CPU instead of MPS)

**Check configuration:**
```bash
# Verify device setting
grep "device:" config.yaml

# Should show: device: mps (not cpu)

# If not, edit it
nano config.yaml
```

### Issue 5: "Port 8004 already in use"

**Solution:**
```bash
# Find process using port 8004
lsof -i :8004

# Kill the process (replace PID with actual process ID)
kill -9 <PID>

# Or start server on different port
# Edit config.yaml and change port setting
```

### Issue 6: Models won't download

**Check:**
```bash
# Verify token is valid
huggingface-cli whoami

# Check internet connection
ping huggingface.co

# Try logging in again
huggingface-cli login
```

### Issue 7: "ImportError" or "Missing dependencies"

**Solution:**
```bash
# Reinstall all dependencies
pip install -r requirements.txt

# Or reinstall manually
pip install --upgrade pip
pip install torch==2.9.1 torchaudio==2.9.1
pip install "numpy<2"
# ... etc
```

---

## Performance Tips

### For Mac M4 (Best Performance)

1. **Use MPS device** in config.yaml
   ```yaml
   device: mps
   ```

2. **Allocate enough memory**
   ```bash
   # Check available RAM
   top -l 1 | grep "PhysMem"
   ```

3. **Monitor temperature**
   ```bash
   # Install stats (via Homebrew)
   brew install stats
   ```

4. **Optimal settings for fast synthesis**
   ```yaml
   # In config.yaml
   chunk_size: 512
   num_workers: 4
   ```

### Expected Performance

| Device | Speed | Memory |
|--------|-------|--------|
| CPU    | 8-15s | 2GB    |
| MPS    | 3-5s  | 4GB    |
| GPU    | 1-2s  | 6GB    |

**MPS is recommended** for Mac with sufficient performance improvement.

---

## Next Steps

After successful installation:

1. **Generate Audio:**
   - Open http://localhost:8004
   - Enter text
   - Adjust voice and emotions
   - Click "Generate"

2. **API Usage:**
   - POST request to `http://localhost:8004/api/tts`
   - Send JSON: `{"text": "Hello world", "voice": "default"}`

3. **Advanced Configuration:**
   - Edit `config.yaml` for more options
   - Explore voice cloning features
   - Set up custom voice profiles

---

## Support & Resources

- **GitHub:** https://github.com/devnen/Chatterbox-TTS-Server
- **Chatterbox TTS:** https://github.com/resemble-ai/chatterbox
- **Hugging Face:** https://huggingface.co
- **Discussions:** Check GitHub Issues section

---

## License

This setup guide covers:
- Chatterbox TTS (MIT License)
- ResembleAI Perth Watermarker (MIT License)
- Related open-source dependencies

Review individual package licenses for details.

---

**Last Updated:** January 2026  
**Compatible With:** Mac M1/M2/M3/M4, Python 3.12, Chatterbox v0.1.2+