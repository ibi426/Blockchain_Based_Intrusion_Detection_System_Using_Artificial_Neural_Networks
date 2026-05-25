This project presents a Blockchain-Based Intrusion Detection System (IDS) for IoT networks using Artificial Neural Networks (ANN). The main objective is to detect malicious network activity and classify traffic into normal or attack categories using machine learning, while ensuring secure and tamper-proof logging using blockchain technology.

The dataset used is the NSL-KDD dataset, which contains network traffic records with multiple numerical and categorical features such as protocol type, service, flag, and various connection statistics. The dataset is first loaded, cleaned, and explored using Exploratory Data Analysis (EDA) to understand distributions, class imbalance, and feature behavior.

In the preprocessing stage, unnecessary columns like difficulty are removed. Categorical features (protocol_type, service, and flag) are converted into numeric format using encoding techniques. After that, all features are standardized using StandardScaler to ensure uniform scaling and improve neural network performance.

The processed data is split into training and testing sets. An Artificial Neural Network (ANN) is built using TensorFlow/Keras with multiple dense layers and dropout layers to reduce overfitting. The model is trained on the training dataset and evaluated on the test dataset.

The system achieves high accuracy in detecting intrusions, successfully classifying network traffic into normal and attack categories. Performance is evaluated using accuracy score, confusion matrix, and classification report.

Finally, a blockchain module is integrated to securely store prediction results. Each prediction (including predicted label, actual label, and status) is stored in a blockchain structure using hashing to ensure data integrity and prevent tampering.

This project demonstrates a complete end-to-end pipeline combining machine learning and blockchain technology to build a secure, intelligent, and reliable intrusion detection system suitable for IoT network environments.
