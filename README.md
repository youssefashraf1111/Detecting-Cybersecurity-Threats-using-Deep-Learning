\# Detecting Cybersecurity Threats using Deep Learning


![Cybersecurity Threat Detection](cyber_photo.jpg)


\## Project Overview



Cybersecurity threats are becoming more difficult to detect as the amount and complexity of system activity continues to grow. In this project, I built a deep learning model using PyTorch to detect potentially malicious events from system logs.



The project uses the BETH dataset, which contains simulated real-world system logs. The target variable, `sus\_label`, indicates whether an event is benign (`0`) or suspicious/malicious (`1`).



The main goal of the project was to build a deep learning model that can learn patterns from these logs and classify new events as either benign or malicious.



\## Dataset



The dataset was already preprocessed and divided into three sets:



\* `labelled\_train.csv` — Training data

\* `labelled\_validation.csv` — Validation data

\* `labelled\_test.csv` — Test data



The target column is:



```text

sus\_label

```



where:



\* `0` → Benign event

\* `1` → Malicious/Suspicious event



\## Technologies Used



\* Python

\* PyTorch

\* Pandas

\* NumPy

\* Scikit-learn

\* Jupyter Notebook



\## Model



I implemented the deep learning model using \*\*PyTorch\*\*.



The training process uses:



\* `DataLoader` for loading the data in batches

\* `TensorDataset` for creating PyTorch datasets

\* An optimizer to update the model parameters

\* `BCEWithLogitsLoss` as the loss function

\* Validation during training to monitor the model's performance



The data was divided into training, validation, and test sets to evaluate the model properly and monitor its performance during training.



\## Results



The model achieved approximately \*\*99.6% validation accuracy\*\* during training.



The validation loss also decreased as training progressed, indicating that the model was learning useful patterns from the training data.



> Note: The reported accuracy is the validation accuracy observed during training. The final test-set evaluation can be added separately.



\## Project Structure



```text

Detecting-Cybersecurity-Threats-using-Deep-Learning/

│

├── accreditation.md

├── cyber\_photo.jpg

├── labelled\_train.csv

├── labelled\_validation.csv

├── labelled\_test.csv

├── notebook.ipynb

└── README.md

```



\## How to Run



1\. Clone the repository:



```bash

git clone https://github.com/youssefashraf1111/Detecting-Cybersecurity-Threats-using-Deep-Learning.git

```



2\. Open the project folder.



3\. Install the required Python libraries:



```bash

pip install torch pandas numpy scikit-learn jupyter

```



4\. Open the notebook:



```bash

jupyter notebook

```



5\. Run the cells in `notebook.ipynb`.



\## What I Learned



Working on this project helped me practice the complete deep learning workflow, from loading and preparing the data to creating PyTorch datasets and dataloaders, training the model, validating its performance, and evaluating the results.



It also gave me practical experience applying deep learning to a cybersecurity-related classification problem rather than working only with theoretical examples.



\## Future Improvements



Some possible improvements for the project include:



\* Performing a final evaluation on the test dataset

\* Adding more evaluation metrics such as Precision, Recall, and F1-score

\* Investigating the class distribution in the dataset

\* Experimenting with different model architectures

\* Comparing the deep learning model with traditional machine learning models

\* Adding visualizations for training and validation loss and accuracy



\## Dataset



This project uses the BETH dataset for cybersecurity threat detection.



