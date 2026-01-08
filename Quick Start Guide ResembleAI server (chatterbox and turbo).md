## 📋 Prerequisites

- Python 3.12: `python3.12 --version`
- Hugging Face account: https://huggingface.co
- Mac M4 (or M1/M2/M3)

# Directory
mkdir -p ~/local_server_tts && cd ~/local_server_tts

# Clone
git clone https://github.com/devnen/Chatterbox-TTS-Server.git
cd Chatterbox-TTS-Server

# venv
python3.12 -m venv venv
source venv/bin/activate

# pip
pip install --upgrade pip

# PyTorch
pip install torch==2.9.1 torchaudio==2.9.1

# NumPy
pip uninstall numpy -y
pip install "numpy<2"

# Chatterbox
pip install --no-deps git+https://github.com/resemble-ai/chatterbox.git
pip install conformer==0.3.2 diffusers==0.29.0 resemble-perth==1.0.1 transformers==4.46.3 safetensors==0.5.3 onnx==1.16.0

# Server
pip install fastapi 'uvicorn[standard]' librosa soundfile pydub audiotsm praat-parselmouth python-multipart requests aiofiles PyYAML watchdog unidecode inflect tqdm omegaconf pyloudnorm peft
pip install --no-deps s3tokenizer

# Getting Hugging Face Token
# Step 1: Create Hugging Face Account
Go to https://huggingface.co

# Click "Sign up"
# Fill form with Email, Password, Username
# Confirm email

# Step 2: Create Token
Go to https://huggingface.co/settings/tokens

# Click "New token"
# Fill: Name: chatterbox-tts, Type: Read, Access: All
# Click "Create token"

# Token
huggingface-cli login

# Input token (CMD + V)
# Your token has been saved to /Users/username/.huggingface/token

# Configuration (replace)
# tts_engine:
#    device: cpu 
tts_engine:
  device: mps

# Run
python server.py

# Other Start Server 

cd ~/work/git/Chatterbox-TTS-Server
source venv/bin/activate
python server.py


# Quick Commands
Activate venv: source venv/bin/activate

Run server: python server.py

Check token: cat ~/.huggingface/token

Access: http://localhost:8004

# Local Path Models ResembleAI
~/.cache/huggingface/hub/

