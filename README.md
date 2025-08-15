# text-to-speech-tts.py-README.md
import pyttsx3

def text_to_speech(text, filename="output.mp3"):
    engine = pyttsx3.init()
    engine.save_to_file(text, filename)
    engine.runAndWait()
    print(f"Audio saved as {filename}")

if __name__ == "__main__":
    user_text = input("Enter text to convert to speech: ")
    text_to_speech(user_text)
