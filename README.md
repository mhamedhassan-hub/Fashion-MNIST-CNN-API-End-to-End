# Fashion-MNIST CNN Classifier

A small image-classification project that trains a convolutional neural network (CNN) on Fashion-MNIST and serves predictions through a FastAPI web API.

The API loads the model at `src/assets/model.keras` when the application starts. The repository also includes that trained model and three sample images, so you can try inference without training first.

## What it predicts

Fashion-MNIST contains 28 × 28 grayscale images of clothing and footwear in these ten classes:

| Index | Class |
| ---: | --- |
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

The notebook trains a CNN with three convolutional layers and a dense classification head. It uses a 54,000-image training split, a 6,000-image validation split, and the standard 10,000-image test set. Training runs for up to 10 epochs with early stopping.

Uploaded images are converted to grayscale, resized to 28 × 28 pixels, and scaled to the range 0–1 before prediction. The model is intended for Fashion-MNIST-like images; it is not a general-purpose image recognizer.

## Project layout

```text
.
├── main.py                         # FastAPI application
├── requirements.txt                # API/runtime dependencies
├── src/
│   ├── inference.py                 # Image preprocessing and prediction
│   ├── assets/
│   │   ├── model.keras              # Trained model loaded by the API
│   │   └── test_image_0.png         # Sample Fashion-MNIST images
│   ├── notebooks/
│   │   └── 01_CNN_MNIST.ipynb       # Training and evaluation notebook
│   └── utils/
│       ├── config.py                # Environment and model configuration
│       └── response.py              # Prediction response schema
└── .env.example                     # Environment variable template
```

## Run the API

Use Python 3.10 or newer. From the project directory, create and activate a virtual environment, then install the dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create your local environment file from the template:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and set a private, non-empty `API_SECRET_KEY`. For example:

```dotenv
APP_NAME="Fashion-MNIST-Classification"
VERSION="1.0.0"
API_SECRET_KEY=replace-with-your-own-secret
```

Do not commit `.env` or share its key. Start the development server from the project directory:

```powershell
python -m uvicorn main:app --reload
```

The interactive API documentation is available at <http://127.0.0.1:8000/docs>.

## API

All API routes require the `X-API-Key` header, including the status route.

### `GET /`

Returns the application name, version, and status.

### `POST /classify`

Upload an image as multipart form data using the field name `file`. The response contains the predicted class index, class name, and confidence percentage.

Example using Windows PowerShell's `curl.exe`:

```powershell
curl.exe -X POST "http://127.0.0.1:8000/classify" `
  -H "X-API-Key: replace-with-your-own-secret" `
  -F "file=@src/assets/test_image_0.png;type=image/png"
```

Example response (the values depend on the uploaded image):

```json
{
  "class_index": 9,
  "class_name": "Ankle_Boot",
  "confidence": 98.7
}
```

`confidence` is expressed as a percentage from 0 to 100.

## Train or evaluate the model

Open `src/notebooks/01_CNN_MNIST.ipynb` in Jupyter and run its cells to load Fashion-MNIST, train the CNN, and evaluate it on the test set. The notebook imports additional analysis libraries not listed in `requirements.txt`; install them in the same environment if needed:

```powershell
python -m pip install jupyter matplotlib pandas scikit-learn opencv-python joblib
```

The notebook saves its model to an `assets` directory under its current working directory. For the API to use a newly trained model, save it to `src/assets/model.keras` (the path loaded by `src/utils/config.py`). Restart the API after replacing the model.

## Course

This project is part of the [AI Engineering Bootcamp: From Beginner to Expert (Arabic)](https://www.udemy.com/course/ai-engineering-bootcamp-from-beginner-to-expert-arabic/learn/lecture/49256053#overview) online course on Udemy.