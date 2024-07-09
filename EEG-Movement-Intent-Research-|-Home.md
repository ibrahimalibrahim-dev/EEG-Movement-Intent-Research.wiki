<p align="center">
<img src="https://github.com/EngrIbrahimAdnan/EEG-Movement-Intent-Research/assets/123921774/bfc1047a-95b2-4b30-8bc4-a7b9033b8413"/>
</p>

## Introduction

Using EEG (electroencephalography) data to decode movement intent is a cutting-edge approach that leverages brain signals to interpret a person's intention to move. EEG is a non-invasive neuroimaging technique that records electrical activity in the brain through electrodes placed on the scalp. The key idea is to analyze these neural signals to understand the user's intent to perform specific movements, such as lifting an arm or moving a cursor on a screen. Therefore, our objective is to decode neurophysiological recordings across test subjects into accurate movement intent.

## Research Goals

- Decode EEG signals to determine movement intent.
- Develop machine learning models, particularly Convolutional Neural Networks (CNNs), for classification tasks.
- Enhance the preprocessing of EEG data to improve classification accuracy.

## Methodology

### Data Collection

EEG data is collected from multiple subjects performing specific movements. The data is stored in the BrainVision format, which includes `.vhdr`, `.vmrk`, and `.eeg` files. These files contain the raw EEG recordings and event markers indicating the start and end of each movement.

**Participant Criteria:**
- Participants must be right-handed.

**Experiment Duration:**
- The experiment takes approximately one hour, including setup time.

**Attire:**
- Please wear clothing that allows for active movement of the upper body, such as fitted t-shirts or sportswear.
- Avoid wearing loose clothing.

### Data Preprocessing

1. **Loading Data**: Load EEG data and corresponding event markers into a DataFrame.
2. **Handling Missing Markers**: Identify and exclude subjects without markers.
3. **Removing Bad ICA Components**: Use Independent Component Analysis (ICA) to remove artifacts from the EEG data (according to literature).
4. **Epoch Extraction**: Segment the continuous EEG data into epochs based on event markers.
5. **Resampling**: Resample the EEG data to a desired sampling frequency.
6. **Quality Control**: Verify the consistency of sampling frequency, number of samples, and number of channels before and after resampling to ensure uniformity across all datasets.

### Data Processing

- Extract events and annotations from the EEG data.
- Define epochs with specific start and stop events.
- Store epoch data and labels in lists for further processing.

### Data Encoding and Splitting

- Convert epoch data and labels to NumPy arrays.
- Encode class labels using `LabelEncoder`.
- Split the dataset into training and testing sets.

### Model Training

- Define a CNN model using TensorFlow's Keras API.
- Compile the model with Adam optimizer and sparse categorical cross-entropy loss function.
- Train the model on the training data and validate on the testing data.

### Model Evaluation

- Evaluate the trained model on the test set.
- Calculate accuracy metrics.
- Generate a classification report with precision, recall, and F1-score for each class.

### Preliminary Observations

While the initial CNN classification results did not meet our expected standards, this outcome highlights areas where we can further refine our approach. The primary focus now is on improving data quality and preprocessing techniques to enhance the model's performance. This opens up exciting opportunities for collaboration with experts in signal processing and data science who are interested in contributing to this cutting-edge research.

### Next Steps

1. **Advanced Preprocessing**: Implement more sophisticated preprocessing techniques to enhance the quality and consistency of the EEG data.
2. **Channel Alignment**: Standardize the alignment of EEG channels across epochs to facilitate visual inspection and improve model input consistency.
3. **Artifact Removal**: Develop and apply robust methods for removing artifacts from the EEG data to ensure cleaner signals.
4. **Data Augmentation**: Use data augmentation techniques to increase the diversity and volume of the training dataset, thereby improving the model's generalization capabilities.
5. **Hyperparameter Tuning**: Optimize the hyperparameters of the CNN model to enhance its performance on the classification task.

### Conclusion

Decoding movement intent from EEG signals is a promising area of research with significant potential applications. Although initial results presented challenges, they also provide valuable insights and opportunities for improvement. We invite collaborators with expertise in signal processing and data science to join us in advancing this exciting field. Together, we can refine our methods and contribute to the development of reliable brain-computer interfaces for interpreting and acting on movement intent. This collaborative effort aims to push the boundaries of neural decoding and unlock new possibilities in assistive technologies.