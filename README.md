# Applied AI Solutions for Business and Technology<br>

**Student Name: Saikrishna Madala**<br>
**University: Southwest Baptist University**<br>
**Professor: Hoiwah Fong**<br>

## Portfolio Overview<br>

Welcome to my Applied AI Solutions for Business and Technology portfolio. This repository presents seven hands-on projects covering machine learning, predictive analytics, deep learning, and natural language processing. Through these assignments, I gained practical experience preparing datasets, developing models, evaluating predictions, and interpreting experimental results.<br>

The portfolio demonstrates how different AI techniques can support business decisions, automate classification tasks, and uncover useful patterns in data. The completed assignments, including code, visualizations, and saved experimental outputs, are available in my Google Drive folder.<br>

## Table of Contents<br>

- [Module 1: Machine Learning Review](#module-1-machine-learning-review)<br>
- [Module 2: Classification](#module-2-classification)<br>
- [Module 3: Support Vector Machines](#module-3-support-vector-machines)<br>
- [Module 4: Decision Trees](#module-4-decision-trees)<br>
- [Module 5: Dimensionality Reduction](#module-5-dimensionality-reduction)<br>
- [Module 6: Artificial Neural Networks](#module-6-artificial-neural-networks)<br>
- [Module 7: Natural Language Processing](#module-7-natural-language-processing)<br>
- [Technical Skills Developed](#technical-skills-developed)<br>
- [Technologies and Libraries](#technologies-and-libraries)<br>
- [Real-World Business Applications](#real-world-business-applications)<br>
- [AI Usage Statement](#ai-usage-statement)<br>
- [Projects Completed in This Course](#projects-completed-in-this-course)<br>
- [Link to the Project Notebooks](#link-to-the-project-notebooks)<br>
- [Final Reflection](#final-reflection)<br>

## Reflection on My Learning Experience<br>

Throughout this course, I learned that building a machine learning solution involves much more than selecting an algorithm and training a model. Data quality, feature preparation, evaluation metrics, model complexity, and computational efficiency all affect the usefulness of a prediction. Working through seven modules helped me connect these concepts to practical Python implementations.<br>

One of the most important lessons was that a higher accuracy score does not necessarily mean a better model. For imbalanced classification problems, precision and recall can reveal limitations that overall accuracy hides. Similarly, dimensionality reduction can improve one algorithm while making another slower or less accurate. These experiences taught me to compare alternatives and use experimental evidence when making technical decisions.<br>

## Module 1: Machine Learning Review<br>

The California housing prediction assignment introduced me to an end-to-end regression workflow. I explored geographical housing distributions, visualized relationships between median income and house values, and examined cluster centers. These visualizations helped me understand the importance of exploratory data analysis before model development.<br>

I compared Linear Regression, Decision Tree Regression, and Random Forest Regression using Root Mean Squared Error (RMSE). I also explored cross-validation and hyperparameter optimization through GridSearchCV and RandomizedSearchCV.<br>

| Model or optimization method | Reported RMSE |
| --- | ---: |
| Linear Regression | 68,647.96 |
| Decision Tree (cross-validation mean) | 66,366.98 |
| Random Forest (cross-validation mean) | 46,938.21 |
| GridSearchCV (best mean) | 43,616 |
| RandomizedSearchCV (best mean) | 42,107 |

The reported results illustrate the benefits of exploring ensemble models and tuning hyperparameters. Since the evaluation procedures are not identical for all rows, these values should not be interpreted as a controlled comparison on a common held-out test set. The project taught me how regression and model optimization can support real estate valuation and business forecasting.<br>

## Module 2: Classification<br>

In this assignment, I used the MNIST handwritten digit dataset to explore binary classification. I examined classifiers that distinguish a selected digit from all other digits, including an additional implementation for identifying digit 3. I learned how class imbalance can make accuracy misleading when most observations belong to the negative class.<br>

The digit-3 classifier produced the following results using cross-validation predictions:<br>

| Evaluation metric | Result |
| --- | ---: |
| Accuracy | 95.83% |
| Precision | 91.11% |
| Recall | 65.54% |
| F1-score | 76.24% |
| ROC-AUC | 0.9599 |
| True negatives | 53,477 |
| False positives | 392 |
| False negatives | 2,113 |
| True positives | 4,018 |

Although precision and overall accuracy were high, recall showed that the classifier missed a substantial proportion of actual positive examples. This helped me understand why confusion matrices, ROC curves, and multiple evaluation metrics are necessary when developing classification systems for applications such as fraud detection and automated screening.<br>

## Module 3: Support Vector Machines<br>

The Support Vector Machines (SVM) project focused on classifying wines using chemical measurements from the Wine dataset. I explored maximum-margin classification, LinearSVC, feature scaling, and kernelized SVM models. Working with features that have different numerical ranges helped me understand why standardization is important for SVM training and convergence.<br>

I investigated hyperparameters such as C and gamma and examined how kernel functions can help model nonlinear decision boundaries. Randomized hyperparameter search provided a way to evaluate alternative model configurations.<br>

| Evaluation | Accuracy |
| --- | ---: |
| Best cross-validation score | 99.26% |
| Held-out test score | 97.78% |
| Correct test predictions | 44 of 45 |

The difference between validation and test performance reinforced the importance of evaluating a tuned model on unseen data. I also explored predicted-versus-actual class visualization to examine individual classification outcomes. Potential applications include quality-control screening, product classification, and email filtering.<br>

## Module 4: Decision Trees<br>

This assignment introduced me to hierarchical decision rules using the nonlinear Moons dataset. I explored decision boundaries, model complexity, and hyperparameter tuning with GridSearchCV. I learned that trees can overfit when they grow too complex and that parameters such as maximum depth and maximum leaf nodes help control this behavior.<br>

I also trained 1,000 decision trees using small randomly selected training subsets of 100 observations each. Individual trees had less information to learn from, but combining their predictions through majority voting improved the overall classification result.<br>

| Classification approach | Test accuracy |
| --- | ---: |
| Individual subset-trained trees (mean) | 80.57% |
| Tuned tree trained on full training set | 85.95% |
| Majority-voting ensemble | 87.30% |

The ensemble improved accuracy by 1.35 percentage points compared with the tuned single tree. This experiment helped me understand how combining multiple models can reduce the effects of individual prediction errors. Decision trees and ensembles can support customer churn prediction, risk assessment, and interpretable business classification.<br>

## Module 5: Dimensionality Reduction<br>

The dimensionality reduction assignment helped me understand how high-dimensional data can be transformed into simpler representations. I explored Principal Component Analysis (PCA) and visualization techniques such as t-SNE, LLE, MDS, and LDA in the context of handwritten digit data.<br>

I compared RandomForestClassifier and SGDClassifier before and after applying PCA while retaining 95% of the data variance. The experiments demonstrated that dimensionality reduction does not automatically improve every model.<br>

| Classifier | Original features | PCA-reduced features |
| --- | ---: | ---: |
| Random Forest | 97.05% | 94.88% |
| SGDClassifier | 87.40% | 89.59% |

PCA led to an approximately fivefold training speed improvement for SGDClassifier in the notebook experiment, but Random Forest training became slower. I also learned that PCA is useful for variance-preserving transformations, while t-SNE is particularly useful for exploring local relationships and visual clusters in two dimensions.<br>

This project taught me to consider accuracy, runtime, interpretability, and the objective of the analysis before choosing a dimensionality reduction method. These techniques can be useful when exploring large customer, transaction, or operational datasets.<br>

## Module 6: Artificial Neural Networks<br>

The artificial neural networks assignment introduced me to deep learning using TensorFlow and Keras. I explored perceptrons, activation functions, weights, biases, and Sequential neural network architectures for MNIST handwritten digit recognition.<br>

| Network layer | Configuration |
| --- | --- |
| Input | Flatten 28 × 28 pixel images into 784 values |
| Hidden layer 1 | 300 neurons, ReLU activation |
| Hidden layer 2 | 100 neurons, ReLU activation |
| Output | 10 neurons, Softmax activation |

I experimented with learning rates and monitored training and validation performance. An initial learning-rate experiment produced unstable loss, illustrating the importance of choosing an appropriate optimization setting. I also explored EarlyStopping with a patience of 20 epochs, model checkpointing, and TensorBoard for tracking learning curves.<br>

**Reported test accuracy: 97.42%.** The assignment strengthened my understanding of how neural networks learn from data and why validation performance, computational cost, and overfitting must be considered alongside accuracy. Potential applications include document recognition, image classification, and intelligent automation.<br>

## Module 7: Natural Language Processing<br>

The final project involved developing an SMS spam classification system using the UCI SMS Spam dataset. The goal was to classify messages as legitimate (ham) or spam. I learned how unstructured text can be converted into numerical features through lowercasing, punctuation removal, stopword removal, tokenization, and Bag-of-Words representation using CountVectorizer.<br>

I trained a neural network using TensorFlow and Keras and evaluated its performance on 1,115 test messages. The notebook included a confusion matrix and classification report to assess the model beyond overall accuracy.<br>

| Evaluation metric | Result |
| --- | ---: |
| Test accuracy | 98.21% |
| Test loss | 0.0693 |
| Spam precision | 97% |
| Spam recall | 89% |
| Spam F1-score | 93% |
| Correctly classified ham messages | 962 |
| Correctly classified spam messages | 133 |
| Ham messages incorrectly flagged as spam | 4 |
| Spam messages incorrectly classified as ham | 16 |

This was one of my strongest projects because it connected text preprocessing, feature representation, model development, and evaluation in a single workflow. It also highlighted the trade-off between blocking spam and avoiding false alerts on legitimate messages. Similar NLP techniques can support email filtering, customer feedback classification, and automated support-ticket routing.<br>

## Technical Skills Developed<br>

| Skill area | Practical experience |
| --- | --- |
| Data preprocessing | Data preparation, feature scaling, train/test splitting, text cleaning and tokenization |
| Exploratory data analysis | Scatterplots, geographical visualization, feature relationships and cluster exploration |
| Machine learning | Regression, classification, SVM, decision trees and ensemble voting |
| Dimensionality reduction | PCA and nonlinear visualization methods |
| Deep learning | Keras Sequential models, dense layers, activation functions and training callbacks |
| Natural language processing | Stopword removal, Bag-of-Words and SMS classification |
| Model evaluation | RMSE, accuracy, precision, recall, F1-score, ROC-AUC and confusion matrices |
| Model optimization | Cross-validation, GridSearchCV, RandomizedSearchCV and learning-rate experiments |
| Visualization | Model performance plots, decision boundaries, learning curves and TensorBoard |

## Technologies and Libraries<br>

| Technology | Application |
| --- | --- |
| Python | Programming and machine learning implementation |
| Google Colab / Jupyter | Notebook-based experimentation and documentation |
| NumPy | Numerical computations and array operations |
| Pandas | Data manipulation and tabular analysis |
| Scikit-learn | Preprocessing, classical ML, model selection and evaluation |
| Matplotlib | Data visualization and performance plots |
| SciPy | Scientific computing and majority voting |
| TensorFlow and Keras | Neural network development and training |
| TensorBoard | Monitoring training and validation performance |
| Hugging Face Datasets | Loading the SMS Spam dataset |
| Graphviz | Model architecture visualization |
| GitHub and Google Drive | Portfolio presentation and project sharing |

## Real-World Business Applications<br>

### Predictive Analytics and Forecasting<br>

Regression and ensemble models can support property valuation, sales forecasting, demand estimation, and resource planning. The housing project taught me how to compare prediction errors and investigate model tuning before selecting an approach for a business problem.<br>

### Fraud Detection and Risk Assessment<br>

Classification models can help identify suspicious transactions or abnormal activities. My MNIST classification experiment demonstrated why precision and recall matter when false positives and missed detections carry different costs. This is particularly important for fraud screening, where a high overall accuracy can hide poor detection of rare fraudulent events.<br>

### Customer Retention and Business Intelligence<br>

Decision trees and ensemble methods can help identify customer churn patterns by analyzing historical service usage, customer feedback, or subscription information. The majority-voting experiment helped me understand how combining model predictions can improve reliability, while individual trees can offer interpretable decision rules.<br>

### High-Dimensional Data Analysis<br>

Businesses often collect data with many customer, product, and operational features. PCA can help reduce redundant dimensions, while nonlinear visualization methods can reveal patterns worth investigating. My experiments taught me to measure the impact on both predictive performance and computational efficiency.<br>

### Intelligent Automation and Text Analytics<br>

The SMS classification and handwritten digit recognition projects demonstrate techniques that can be adapted to email filtering, document processing, customer support routing, and image recognition. Applying these methods responsibly requires suitable data, monitoring, evaluation of errors, and human review where automated predictions have significant consequences.<br>

## AI Usage Statement<br>

Throughout this course, I used generative AI as a supplementary learning and coding resource. In the classification assignment, I used Gemini in Google Colab to assist with the digit-3 classifier and its evaluation metrics, including precision, recall, F1-score, confusion matrices, and ROC-AUC. In the Decision Tree assignment, AI helped me understand model concepts, develop visualization code, and troubleshoot errors. For dimensionality reduction, I used AI to review assignment requirements, identify missing imports, and clarify the differences between PCA and other methods. In the neural network assignment, AI supported my understanding of TensorFlow and Keras and helped identify coding issues. AI assistance also supported my exploration of text preprocessing and SMS spam classification. I reviewed suggested code, executed the implementations, and examined the resulting outputs to understand their behavior. My use of AI was intended to strengthen my learning and problem-solving skills while remaining responsible for the work I submitted.<br>

## Projects Completed in This Course<br>

All seven assignments are organized in the Google Drive folder linked below.<br>

| Project | Main focus | Submitted file |
| --- | --- | --- |
| Project 1 Chapter 1: Machine Learning Review | California housing prediction and regression | Word document |
| Project 2 Chapter 3: Classification | MNIST binary classification and evaluation | Jupyter notebook |
| Project 3 Chapter 5: Support Vector Machines | Wine classification and SVM tuning | Jupyter notebook |
| Project 4 Chapter 6: Decision Trees | Moons classification and majority-voting ensembles | Jupyter notebook |
| Project 5 Chapter 8: Dimensionality Reduction | MNIST, PCA and dimensionality reduction | Jupyter notebook |
| Project 6 Chapter 10: Artificial Neural Networks | MNIST classification using TensorFlow and Keras | Jupyter notebook |
| Project 7 Chapter 16: Natural Language Processing | SMS spam classification using NLP and TensorFlow | Jupyter notebook |

## Link to the Project Notebooks<br>

The complete portfolio contains my original submitted Word document and six Google Colab notebooks, including their implementations, visualizations, reflections, and experimental outputs.<br>

[**Access My Complete AI for Business Portfolio on Google Drive**](https://drive.google.com/drive/folders/1kRPcbFDBYStajrNs-IwbJr5dFcdqVbV3?usp=drive_link)<br>

## Final Reflection<br>

Completing this course helped me move from understanding individual machine learning concepts to implementing and evaluating complete solutions. I developed a stronger appreciation for data preparation, appropriate model selection, meaningful evaluation metrics, and the limitations of AI systems.<br>

The SMS spam classifier and SVM wine classification project were particularly valuable because they demonstrated how effective preprocessing and model selection can produce strong results on held-out data. The dimensionality reduction and Decision Tree experiments also showed me why model performance should be evaluated through systematic comparisons rather than assumptions.<br>

Moving forward, I plan to continue developing my machine learning and deep learning skills through practical projects. My goal is to apply these techniques to meaningful business and technology challenges while considering reliability, interpretability, computational efficiency, and responsible AI use.<br>

---

**Saikrishna Madala**<br>
Applied AI Solutions for Business and Technology<br>
Southwest Baptist University<br>
