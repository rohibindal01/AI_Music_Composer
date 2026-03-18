## 🎵 AI Music Composer

## 📌 1. Basic Flow of the Project

This project generates music using AI based on user input and selected style.

### 🔄 Workflow

1. User enters a description of the music.
2. Selects a style (Sad, Happy, Jazz, Romantic, Extreme).
3. MusicLLM generates melody, harmony, and rhythm.
4. Style adaptation is applied.
5. Notes are converted into frequencies.
6. Audio is generated in WAV format.
7. Output is played in the Streamlit app.

---

## 🛠️ 2. Technologies Used

- Python
- Streamlit
- Custom LLM (MusicLLM)
- dotenv
- BytesIO
- Audio processing (frequency + WAV synthesis)

---

## 🏗️ 3. Architecture of the Project

User → Streamlit UI → MusicLLM → Melody/Harmony/Rhythm → Style Adapter → Frequency Conversion → WAV Generator → Audio Output

---

## 📖 4. Information About the Project

The AI Music Composer converts text descriptions into music using AI and audio synthesis techniques.

### Key Features
- Text-to-music generation
- Style customization
- Real-time playback
- AI-generated compositions

### Run the Project

pip install -r requirements.txt
streamlit run app.py
