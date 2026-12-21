
# Blood Group Prediction Using Fingerprint Map Reading

## Project Overview

An experimental academic project that explores blood group
classification using fingerprint images, image processing,
and Convolutional Neural Networks (CNN).

The project integrates a deep learning model with a Django
web application to provide an image-based prediction interface.

## Objectives

- Explore fingerprint-based image classification.
- Extract image features using Gabor filters.
- Develop a CNN-based classification model.
- Evaluate model performance using classification metrics.
- Integrate the model with a web-based user interface.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Django | Web application framework |
| TensorFlow | Deep learning backend |
| Keras | CNN model development |
| OpenCV | Image processing |
| NumPy | Numerical computations |
| Scikit-learn | Model evaluation |
| Matplotlib | Performance visualization |
| HTML and CSS | User interface |

## Project Workflow

```mermaid
graph TD
    A[Fingerprint Image] --> B[Gabor Filtering]
    B --> C[Image Resizing - 32x32]
    C --> D[Image Normalization]
    D --> E[CNN Model]
    E --> F[Class Prediction]
    F --> G[Django Web Interface]
```

## CNN Architecture

| Component | Configuration |
|---|---|
| Prediction Input | 32 x 32 x 3 |
| Convolution Layer 1 | 32 filters, 3 x 3, ReLU |
| Max Pooling | 2 x 2 |
| Convolution Layer 2 | 32 filters, 3 x 3, ReLU |
| Max Pooling | 2 x 2 |
| Flatten | Feature vector |
| Dense Layer | 256 neurons, ReLU |
| Output Layer | Softmax |
| Optimizer | Adam |
| Loss Function | Categorical Cross-Entropy |
| Epochs | 40 |
| Batch Size | 32 |
| Train-Test Split | 80:20 |

## Features

- Web-based user interface
- Fingerprint image upload
- Gabor filter-based image processing
- CNN-based classification
- Model performance evaluation
- Training accuracy and loss visualization


## Application Screenshots

The following screenshots demonstrate the original academic prototype.

### 1. Application Homepage

![Homepage](screenshots/homepage.png)

### 2. User Login

![Login](screenshots/login.png)

### 3. User Dashboard

![Dashboard](screenshots/dashboard.png)

### 4. CNN Model Evaluation

![Model Evaluation](screenshots/model%20evaluation.png)

The original experiment reported approximately 97% accuracy.
This historical result has not been independently validated
and may be affected by data leakage.

### 5. Prediction Output

![Prediction Result](screenshots/prediction-result.png)

The input image has been hidden for biometric privacy.
This prediction is for academic demonstration only
and must not be used for medical decisions.



## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score

Independent model validation is required before making
reliable claims about prediction accuracy.

## Project Structure

```text
blood-group-prediction-using-fingerprint/
├── Blood/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── BloodApp/
│   ├── migrations/
│   ├── static/
│   ├── templates/
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── manage.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Security and Data Privacy

- Sensitive fingerprint datasets are excluded.
- Processed training data and model files are excluded.
- Credentials are configured using environment variables.
- Local database and cache files are excluded.

## Installation and Project Status

This repository currently serves as a source-code portfolio.

The original implementation uses legacy versions of Django,
TensorFlow and Keras. Dependency compatibility must be
resolved before running the application.

The required dataset and trained model files are not included.

## Future Enhancements

- Upgrade legacy dependencies.
- Improve model evaluation and reproducibility.
- Implement Django authentication.
- Process uploaded images without permanent storage.
- Improve the user interface.
- Perform independent model validation.


## Project Limitations

- This project is an experimental academic prototype.
- The original implementation uses legacy versions of
  Python, TensorFlow, Keras and Django.
- Compatibility with modern Python versions has not
  been verified.
- Datasets, processed biometric data and trained model
  files are excluded for privacy reasons.
- The repository is intended for source-code review
  and academic demonstration and is not independently
  runnable in its current state.
- The reported accuracy of approximately 97% is a
  historical experimental result that has not been
  independently validated and may be affected by
  data leakage.
- Authentication and image handling require further
  improvements before production deployment.

## Medical Disclaimer

This project is intended solely for educational and
research purposes. Fingerprint-based blood group
prediction is not a clinically validated method of
blood typing.

The predicted results must not be used for medical
diagnosis, blood transfusion or clinical decisions.

## Author


## Project Team

- Kata Thanishka
- Hindhu
- Vignesh
- Dinesh

## Project Guide

-Associate Professor- N. Parvathi

## Academic Information

- Department: Computer Science and Engineering (AI & ML)
- College: Kasireddy Narayan Reddy College of Engineering and Research

Developed as part of an academic team project.
