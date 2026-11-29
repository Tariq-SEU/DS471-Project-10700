# DS471 Machine Learning Project
## Phishing Website Detection
This project compares Support Vector Machine (SVM), Random Forest, and Neural Network models for classifying phishing and legitimate websites using 30 pre-encoded website features from the UCI Phishing Websites dataset.
**Course:** DS471 - Machine Learning
**CRN:** 10700
## Final Submission
Use the following files to review and reproduce the final results:
| File | Purpose |
|---|---|
| `DS471 Project.docx` | Final project report in Word format |
| `DS471 Project.pdf` | Final project report in PDF format |
| `Jupyter Notebook - Final Update.ipynb` | Final notebook with code, saved outputs, and visualizations |
| `Python Code - Final Update.py` | Standalone Python version of the final workflow |
| `Training Dataset.arff` | Dataset used in the project |
| `requirements.txt` | Pinned library versions for the recorded training environment |
The two files containing **Final Update** are the versions that correspond to the final report and results below.
## Development History
Earlier files are retained to document the project's progress through data preparation, splitting, model development, training, and evaluation:
- `Phishing_Detection_Stages_1_to_1.ipynb`
- `Phishing_Detection_Stages_1_to_2 E.ipynb`
- `Phishing_Detection_Stages_1_to_3 E.ipynb`
- `Phishing_Detection_Stages_1_to_4 E.ipynb`
- `Phishing_Detection_Stages_1_to_5 (1).ipynb`
- `Phishing_Website_Detection_Project_FIXED (3).ipynb`
- `phishing_detection_stages_1_to_5.py`
These are historical development versions. Their methods and results may differ from the final submission.
The final update introduced group-based splitting to separate identical feature patterns, scaling within cross-validation pipelines, explicit data-quality and overlap checks, and updated training and evaluation results. It also corrected standalone Python output handling.
## Dataset and Methodology
**Source:** [UCI Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing)
- Records: **11,055**
- Input features: **30**
- Binary target used by the models: **1 = phishing**, **0 = legitimate**
- All original records are retained.
Groups are defined using the complete input feature pattern, excluding the target. `StratifiedGroupKFold` creates an approximately 60% training, 20% validation, and 20% testing split.
| Split | Records |
|---|---:|
| Training | 6,627 |
| Validation | 2,216 |
| Testing | 2,212 |
The final split has zero shared exact feature patterns between the three sets. Internal five-fold cross-validation also keeps these groups separate.
SVM and Random Forest use `StandardScaler` inside a `Pipeline`, so scaling is fitted separately within each cross-validation fold. The Neural Network uses a separate scaler fitted only on the training set and uses early stopping. Random Forest is selected using validation F1-score, with test results reported for final comparison.
## Final Test Results
The following results are reported for the held-out test set of **2,212 records**, with phishing as the positive class.
| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| SVM | 93.81% | 93.86% | 92.04% | 92.94% | 0.9835 |
| Random Forest | 95.48% | 94.90% | 94.90% | 94.90% | 0.9924 |
| Neural Network | 94.26% | 93.92% | 93.06% | 93.49% | 0.9879 |

**Selected model:** Random Forest with **300 trees** and **maximum depth 30**. It achieves the highest validation F1 and the best reported test metrics among the three models in this experiment.
## How to Run
The reported training environment is **Google Colab on CPU with Python 3.13.18**. Library versions are listed in `requirements.txt`. Results may vary across software and hardware environments.
### Standalone Python
To clone the repository and run the final Python script:
```bash
git clone https://github.com/Tariq-SEU/DS471-Project-10700.git
cd DS471-Project-10700
python -m pip install -r requirements.txt
python "Python Code - Final Update.py"
```
If you have already downloaded the repository, start with the installation command from its directory. Keep `Training Dataset.arff` beside the Python script with that exact filename.
### Jupyter Notebook or Google Colab
1. Open `Jupyter Notebook - Final Update.ipynb` in Jupyter or Google Colab.
2. Place `Training Dataset.arff` and `requirements.txt` in the notebook's working directory.
3. Install the dependencies in the active notebook environment using `%pip install -r requirements.txt`.
4. Restart the kernel or runtime after installation, then run all cells in order.
Each run creates a new `Results_<timestamp>` directory containing generated figures and CSV files for split audits, cross-validation results, training histories, metrics, and predictions.
## Limitations
- The dataset has no unique website identifiers. Separating exact feature patterns does not prove website-level independence.
- The data contain 64 feature patterns with conflicting target labels; original records and labels are retained.
- Results are based on one fixed group split and may differ on other splits or external datasets.
- SVM's internal probability calibration is not group-aware.
- The final 32-neuron Neural Network was selected among the simplified candidates. The initial larger network achieved a lower minimum validation loss; the final choice reflects a trade-off between complexity and validation performance.
The final report explains these limitations and the model comparisons in more detail.
## Team Members
- Tariq Al-Marawani
- Sultan Al-Thobaiti
- Abdulrahman Al-Hejaili
