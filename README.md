# MedX

**This is an earlier version.** The latest code is not in this repo yet. The [case study](https://darshthakkar.tech/medx) describes the latest version, and this page describes the code here.

A web demo that predicts diabetes, heart attack risk, Parkinson's disease, brain tumors and skin cancer. Five trained models run behind one Django API. Yash Joshi and I built it for a GeeksforGeeks and Vultr hackathon in late 2024. I led the project and built the backend.

**MedX is an AI demo, not a medical device.** Do not use it to make health decisions, and do not enter real health data. The page currently sends the values and images you submit to a hosted copy, even when you run it on your own computer, because `script.js` has a fixed address.

## What it does

You pick a condition, fill in the values or upload an image, and get a prediction. Each condition has its own POST endpoint:

| Condition | Endpoint | Input | Model | Reply |
| --- | --- | --- | --- | --- |
| Diabetes | `/diabetes-prediction/` | 8 values | SVM | 0 or 1 (1 means diabetes) |
| Heart attack risk | `/heart-attack-prediction/` | 13 values | KNN | true or false (true means at risk) |
| Parkinson's disease | `/parkinson-disease/` | 20 voice measures | SVM | "Parkinson's Disease" or "No Parkinson's Disease" |
| Brain tumor | `/brain-tumour/` | JPG or PNG image | Keras image model | one of 3 tumor types or no tumor, with confidence |
| Skin cancer | `/skin-cancer/` | image | ResNet50 | benign or malignant, with confidence |

The page also has a small chatbot. It gives fixed replies to a few keywords and does not use AI.

## How it works

1. The Django backend loads all five models when it starts.
2. Each endpoint checks its input. Images are resized, and the diabetes and Parkinson's values are scaled.
3. The model runs and the API returns the prediction as JSON. The prediction endpoints do not save anything to the database.
4. The front end is one Laravel page with plain JavaScript. It builds the form for the condition you pick and shows the reply.

Our October 2025 paper on ResearchGate reports 76.5 to 93.8 percent accuracy on public datasets. This repo has no training or test code, so those numbers cannot be checked for this earlier version. The paper is called "MedX: An Integrated Multi-Disease Prediction System Combining Machine Learning and Deep Learning for Healthcare Applications".

## Tech

Python, Django REST Framework, TensorFlow and Keras, scikit-learn, OpenCV, Pillow, Laravel 11 and JavaScript.

## Run the API

You need Python 3.10 to 3.12. The model files are in the repo and take about 210 MB. The code does not load about half of that.

There is no `requirements.txt` yet, so install the packages by name. Keep scikit-learn at 1.4.2, because the server log shows the models were saved with that version.

```bash
git clone https://github.com/Darsh-8/MedX.git
cd MedX/Backend
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install "django==5.1.*" djangorestframework django-cors-headers numpy pillow opencv-python "scikit-learn==1.4.2" tensorflow
python manage.py runserver
```

Start it from the `Backend` folder, because the model paths depend on it. Then try it from a second terminal (Git Bash on Windows) with made-up values and an image of your own:

```bash
curl -X POST http://127.0.0.1:8000/diabetes-prediction/ \
  -H "Content-Type: application/json" \
  -d '{"Pregnancies": 2, "Glucose": 120, "BloodPressure": 70, "SkinThickness": 20, "Insulin": 80, "BMI": 28.5, "DiabetesPedigreeFunction": 0.4, "Age": 35}'

curl -X POST http://127.0.0.1:8000/skin-cancer/ -F "image=@photo.jpg"
```

## Run the page

You need PHP 8.2 or newer with SQLite support, and Composer. Open another terminal in the `MedX` folder:

```bash
cd Frontend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate        # say yes if it asks to create the SQLite file
php artisan serve --port=8001
```

Then open `http://127.0.0.1:8001`. The page still calls the hosted copy, not your local API, and shows only an error if that copy is offline. To use your local API, change both `fetch` addresses in `Frontend/public/script.js` to `http://127.0.0.1:8000/${selectedDisease}/`. The local paths have no `/api` part.

## Limits and known problems

- **Parkinson's results are not reliable.** The form sends 20 values and the backend adds two zeros at the end to reach 22. In the standard public dataset the two missing values sit in the middle, so the ten values after them probably reach the model in the wrong place.
- **Heart attack results may be wrong.** The form sends 0 for male and 1 for female. The usual public dataset does the opposite.
- If the brain tumor model is less than 50 percent sure, the page shows a general error instead of saying so.
- The page calls itself MedAI and mentions X-rays and drag and drop. There is no X-ray model, and you have to click to pick a file.
- Do not set the `MODEL_PATH` environment variable. The brain tumor, diabetes and heart attack models all read it, so one value cannot suit all three.
- There are no user accounts. The settings in this repo are for running it on your own computer.
- We wrote no automated tests, and the repo has no record of testing with doctors or patients.

## Credits

- [Yash Joshi](https://github.com/ironmark72): front end developer and AI specialist.
- [Darsh Thakkar](https://github.com/Darsh-8): project lead and backend developer.
- The front end started from the standard Laravel template. The page's stylesheet includes Webflow code, and its fonts and images load from a Webflow site. Those parts are not our work.

Our own code is under the [MIT License](LICENSE).
