# Shanmuk_AI_For_Business_Portfolio
# Applied AI Solutions for Business and Technology<br>


---

## Reflection<br>

### What I learned across all modules<br>
Across the seven projects I learned how a machine learning project moves from raw data to a tuned, evaluated model.<br>
In Project 1 (Machine Learning Review) I built the full California housing pipeline. I compared Linear Regression (cross-validated RMSE of about 69,848), a Decision Tree (about 66,367, though its training error was 0, so cross-validation exposed the overfitting), and a Random Forest (about 46,938). I then tuned the forest with grid search (about 43,616) and randomized search (about 42,107).<br>
In Project 2 (Classification) I learned why accuracy misleads on imbalanced data. On the MNIST "5 vs. not-5" task, accuracy sat near 90% only because 5s are about 10% of the data. Precision, recall, F1, and the ROC curve told the real story.<br>
In Project 3 (Support Vector Machines) I learned that SVMs need feature scaling. LinearSVC failed to converge on the Wine data until I scaled the features, and then it reached about 97.7% cross-validated accuracy. Tuning an RBF-kernel SVM with randomized search reached about 99.3% in cross-validation and 97.8% on the test set. The small gap between those two scores showed me how heavy tuning can slightly overfit the validation folds.<br>
In Project 4 (Decision Trees) I tuned a tree on the moons dataset with grid search (max_depth=6, max_leaf_nodes=17). I then built a Random Forest by hand, majority-voting 1,000 trees trained on 100-sample subsets. The ensemble reached about 87.3% accuracy and beat the individual trees, which scored around 80%.<br>
In Project 5 (Dimensionality Reduction) I learned that PCA is not a guaranteed speedup. On MNIST it slowed down and hurt a Random Forest, but it gave a roughly 5x speedup and a small accuracy gain (87.4% to 89.6%) for an SGDClassifier. I also used t-SNE to visualize how digits cluster.<br>
In Project 6 (Artificial Neural Networks) I built a Keras Sequential network for MNIST (784 inputs, hidden layers of 300 and 100 ReLU neurons, and a 10-neuron softmax output). I ran a learning-rate sweep that grew the rate 0.5% per step, saw the loss blow up past about 0.6, and trained with half that value (0.3). I used EarlyStopping (patience=20), saved the best checkpoint, and tracked training in TensorBoard. The final model reached about 97.6% test accuracy.<br>
In Project 7 (Natural Language Processing) I built an SMS spam classifier. I cleaned the text, vectorized it with CountVectorizer (bag of words), and trained a Keras network that reached about 98.8% test accuracy, with spam precision of 1.00 and recall of 0.91.<br>

### Skills I developed<br>
* Data preprocessing: stratified splitting, feature scaling, encoding, custom transformers (such as the ClusterSimilarity transformer), and text cleaning with tokenization and stopword removal.<br>
* Model tuning: cross-validation, GridSearchCV, and RandomizedSearchCV, plus hyperparameters such as C, gamma, max_depth, max_leaf_nodes, and the number of PCA components.<br>
* Model evaluation: confusion matrices, precision, recall, F1, ROC-AUC, and RMSE, chosen to fit each problem.<br>
* Visualization: maps, scatter plots, decision-tree plots, t-SNE digit plots, ROC curves, and Graphviz pipeline diagrams.<br>
* Tools: Python, scikit-learn, pandas, NumPy, Matplotlib, Seaborn, NLTK, TensorFlow/Keras, and Google Colab notebooks.<br>
* Communication: explaining results and trade-offs in plain language, including real-world uses such as credit scoring and customer churn prediction.<br>

### How these projects prepare me for real-world ML tasks<br>
These projects followed the same workflow I would use on the job: frame the problem, prepare the data, compare several models, tune them fairly, and check the result on held-out data.<br>
They taught me to question results, for example by noticing when accuracy hides poor recall or when a perfect training score signals overfitting.<br>
They also taught me that the best method depends on the data and the model. PCA helped one model and hurt another, and an ensemble of weak trees beat a single tuned tree.<br>
Working in documented, reproducible notebooks with fixed random seeds and written explanations is how teams share and review ML work.<br>

---

## AI Statement<br>
I used Generative AI as a learning and coding assistant throughout these projects.<br>
I used it to explain notebook errors such as missing imports and uninstantiated variables, to clarify concepts like data splitting, feature scaling, and PCA, and to generate starter code for specific tasks.<br>
Examples include the classification pipeline for the digit "3" with a ROC-AUC curve, the Keras network definition and training-history plots, the Graphviz pipeline diagram in the NLP project, and the plotting code for the decision tree and random forest.<br>
I ran every notebook, checked the outputs against the textbook examples, and wrote my own answers and reflections.<br>
Generative AI helped me work faster and understand the material, but I remained responsible for the analysis and conclusions.<br>

---

## Projects completed in this course<br>
* Project 1 Chapter 1: Machine Learning Review<br>
* Project 2 Chapter 3: Classification<br>
* Project 3 Chapter 5: Support Vector Machines<br>
* Project 4 Chapter 6: Decision Trees<br>
* Project 5 Chapter 8: Dimensionality Reduction<br>
* Project 6 Chapter 10: Artificial Neural Networks<br>
* Project 7 Chapter 16: Natural Language Processing<br>

---

## Link to the Project Notebooks<br>
[Link to Project on Google](https://drive.google.com/drive/folders/1_9hyq0nfLZJ_QEi4XdpyXt6e7L_RcP4b?usp=sharing)<br>
