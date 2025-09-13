# Face & Hand Detection with Conditions 🎥✋

An AI project using **MediaPipe** + **OpenCV** to detect faces and hands in videos.  
Includes **custom conditions** such as:
- ✅ Both hands up
- 👍 Thumbs up  

This project is **Google Colab-ready** and easy to run on **laptops** and **mobile-uploaded videos**.  
Perfect as a demo or portfolio project.

---

## 🚀 Features
- Detects **faces** (MediaPipe Face Detection)
- Detects **hands** with landmarks (MediaPipe Hands)
- Adds **custom hand conditions**
- Processes uploaded video and outputs an **annotated video**
- Ready for **Colab & GitHub**

---

## 📦 Requirements
Install dependencies (for local run):

```bash
pip install mediapipe opencv-python imageio ffmpeg-python

> In Google Colab, dependencies are installed automatically in the notebook.




---

▶️ Usage in Google Colab

1. Open the notebook colab_notebook.ipynb in Colab.


2. Run the setup cells to install dependencies.


3. Upload your video file (mp4, mov, avi).


4. Select condition (both_hands_up or thumbs_up) inside the code.


5. Run the processing cell.


6. Download your annotated video 🎬.




---

▶️ Usage Locally

1. Clone this repository:

git clone https://github.com/USERNAME/face-hands-conditional.git
cd face-hands-conditional


2. Install dependencies:

pip install -r requirements.txt


3. Run the script with your video:

python src/detect.py --input video.mp4 --output result.mp4 --condition both_hands_up




---

📂 Project Structure

face-hands-conditional/
├─ README.md
├─ requirements.txt
├─ colab_notebook.ipynb
├─ src/
│  └─ detect.py
├─ demo_video.mp4        # (optional demo input)
└─ output_example.mp4    # (optional demo output)


---

🎯 Example Output




---

📌 Notes

Works best with videos recorded in good light.

For live webcam usage, run locally with cv2.VideoCapture(0).

Conditions can be extended (e.g., open palm, number of fingers).



---

📜 License

This project is open-source under the MIT License.

---

این فایل رو به اسم `README.md` تو مخزن بذار.  
من می‌تونم همینو برات تنظیم کنم که مستقیم آماده آپلود تو GitHub باشه (همراه با `requirements.txt` و `detect.py`).  

می‌خوای برات اون دوتا فایل دیگه (`requirements.txt` و `detect.py`) هم آماده کنم تا ریپوت کامل و حرفه‌ای بشه؟

