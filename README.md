# Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Landmark-Classification-Tagging-for-SM-2.0
PyTorch landmark classification and social media tagging project for the Udacity / AWS AI &amp; ML Scholarship AWS ML Fundamentals Nanodegree, covering CNNs from scratch, transfer learning, and app inference.

# Landmark Classification & Tagging for Social Media 2.0

A project submission for the **Udacity / AWS AI & ML Scholarship Program — AWS Machine Learning Fundamentals Nanodegree**, focused on building, training, and deploying PyTorch image classification models to recognize landmarks and generate social media tags.

## Project Structure

Based on the contents of `Udacity-AWS-ML-Fundamentals-Project-3-Landmark-Classification-Tagging-for-Social-Media-Project-main/`:

```text
Udacity-AWS-ML-Fundamentals-Project-3-Landmark-Classification-Tagging-for-Social-Media-Project-main/
├── LICENSE
├── README.md
├── app.ipynb
├── app.html
├── cnn_from_scratch.ipynb
├── cnn_from_scratch.html
├── transfer_learning.ipynb
├── transfer_learning.html
├── mean_and_std.pt
├── requirements.txt
├── submission_2024-07-10T08h32m.tar.gz
├── src/
│   ├── __init__.py
│   ├── create_submit_pkg.py
│   ├── data.py
│   ├── helpers.py
│   ├── model.py
│   ├── optimization.py
│   ├── predictor.py
│   ├── train.py
│   └── transfer.py
└── static_images/
    ├── sample_landmark_output.png
    ├── icons/
    │   ├── noun-advance-2109145.png
    │   ├── noun-answer-3361020.png
    │   ├── noun-info-2558213.png
    │   └── noun-question-mark-869751.png
    └── train/
        └── 00.Haleakala_National_Park/
            ├── 084c2aa50d0a9249.jpg
            └── l
```

## Included Files

- **`cnn_from_scratch.ipynb` & `cnn_from_scratch.html`**: Notebook and exported HTML for building, training, and evaluating a convolutional neural network from scratch.
- **`transfer_learning.ipynb` & `transfer_learning.html`**: Notebook and exported HTML for applying transfer learning to landmark classification.
- **`app.ipynb` & `app.html`**: Application workflow for landmark prediction and social media tagging.
- **`src/`**: Modular Python scripts for data handling (`data.py`), model definitions (`model.py`, `transfer.py`), training and optimization (`train.py`, `optimization.py`), inference (`predictor.py`), helper utilities (`helpers.py`), and submission packaging (`create_submit_pkg.py`).
- **`mean_and_std.pt`**: Saved tensor statistics for dataset normalization.
- **`requirements.txt`**: Python package dependencies for the project.
- **`static_images/`**: Sample training image, UI icon assets, and sample landmark prediction output (`sample_landmark_output.png`).
- **`submission_2024-07-10T08h32m.tar.gz`**: Packaged submission archive.[cite: 3]

## Getting Started

1. **Clone the repository and navigate to the project subfolder**
   Clone the repository and enter the `Udacity-AWS-ML-Fundamentals-Project-3-Landmark-Classification-Tagging-for-Social-Media-Project-main` directory:
   ```bash
   git clone [https://github.com/hasiniliyanawadu/Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Landmark-Classification-Tagging-for-SM-2.0.git](https://github.com/hasiniliyanawadu/Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Landmark-Classification-Tagging-for-SM-2.0.git)
   cd "Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Landmark-Classification-Tagging-for-SM-2.0/Udacity-AWS-ML-Fundamentals-Project-3-Landmark-Classification-Tagging-for-Social-Media-Project-main"
   ```

2. **Install dependencies and open the notebooks**
   Install the packages listed in `requirements.txt` and launch Jupyter:
   ```bash
   pip install -r requirements.txt
   jupyter notebook
   ```

## Upload to GitHub

Inside your project folder, initialize Git and push to your repository:

```bash
git init
git add .
git commit -m "Add Landmark Classification and Tagging for Social Media 2.0 project"
git branch -M main
git remote add origin [https://github.com/hasiniliyanawadu/Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Landmark-Classification-Tagging-for-SM-2.0.git](https://github.com/hasiniliyanawadu/Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Landmark-Classification-Tagging-for-SM-2.0.git)
git push -u origin main
```

## Acknowledgments

- **AWS AI & ML Scholarship Program** and **Udacity** (*AWS Machine Learning Fundamentals Nanodegree*) for the project starter code, notebooks, and guidelines.
