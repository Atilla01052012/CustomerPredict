# Customer Churn Prediction using Random Forest

## Overview

This project uses a **Random Forest Classifier** to predict whether a customer is likely to churn (leave a service) based on customer-related information.

The model is trained using the dataset `customer_churn_dataset-testing-master.csv` and saved as a pickle file (`churn_rf_model.pkl`) for future use in applications such as web apps, dashboards, or prediction systems.

---

## Technologies Used

* Python
* Pandas
* Scikit-learn
* Pickle

---

## Dataset Features

The dataset contains customer information such as:

* Gender
* Age
* Subscription Type
* Contract Length
* Usage Statistics
* Other customer-related attributes

### Target Variable

* **Churn**

  * 0 = Customer stays
  * 1 = Customer leaves

---

## Data Preprocessing

The following preprocessing steps are performed:

1. Remove the `CustomerID` column.
2. Convert categorical values into numerical values:

   * Gender:

     * Male → 0
     * Female → 1
   * Subscription Type:

     * Basic → 0
     * Standard → 1
     * Premium → 2
   * Contract Length:

     * Monthly → 0
     * Annual → 1
     * Quarterly → 2
3. Split the dataset into training and testing sets.

---

## Model Training

A **Random Forest Classifier** is used to train the model.

```python
rf = RandomForestClassifier()
rf.fit(x_train, y_train)
```

The trained model is then saved using Pickle:

```python
with open('churn_rf_model.pkl', 'wb') as file:
    pickle.dump(rf, file)
```

---

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd <repository-name>
```

Install dependencies:

```bash
pip install pandas scikit-learn
```

---

## Running the Project

Place the dataset file in the project directory:

```text
customer_churn_dataset-testing-master.csv
```

Run the training script:

```bash
python train.py
```

After successful training, the following file will be created:

```text
churn_rf_model.pkl
```

---



## Output

After training:

```text
✅ Model uğurla öyrədildi və 'churn_rf_model.pkl' olaraq yadda saxlanıldı!
```

---

## Author

Atilla Abbaszade
Full Stack Developer & Machine Learning Enthusiast
