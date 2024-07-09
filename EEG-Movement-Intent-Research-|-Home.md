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
3. **Removing Bad ICA Components**: Use Independent Component Analysis (ICA) to remove artifacts from the EEG data.
4. **Epoch Extraction**: Segment the continuous EEG data into epochs based on event markers.
5. **Resampling**: Resample the EEG data to a desired sampling frequency.
6. **Quality Control**: Verify the consistency of sampling frequency, number of samples, and number of channels before and after resampling to ensure uniformity across all datasets.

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

## Preliminary Observations

The analysis of the EEG data collected from the participants reveals several important insights. Here is a detailed breakdown of the sample distribution across all six exercises for one of the subjects:

<div align="center">
   
|                   |    Samples   |    Sampling frequency  | Samples ÷ Sampling frequency = Duration |
|     :---:             |     :---:    |   :---:                |       :---:    |
| extension.vhdr        |  188660      | 500 Hz   | 377.318 seconds   |
| flexion.vhdr          |  251620      | 500 Hz   | 503.238 seconds|
| l axial rot.vhdr      |  149910      | 500 Hz   | 299.818 seconds|
| l lateral bend.vhdr   |  158280      | 500 Hz   | 316.558 seconds|
| r axial rot.vhdr      |  176600      | 500 Hz   | 353.198 seconds|
| r lateral bend.vhdr   |  213290      | 500 Hz   | 426.578 seconds|

</div>

Each exercise consists of 10 epochs, marked with 'R1' and 'R2', resulting in a total of:


$$ \text{6 exercises * 10 epochs per exercise = 60 epochs} $$


For each epoch, the data is 3D, representing voltage, time, and channels. The characteristics are as follows:

- **Durations**: Ranging from 4.2 to 5.5 seconds
- **Channels**: 32 (by default)

To ensure uniformity, shorter epochs were padded to 5.5 seconds. This results in:


$$ \text{Duration * Sampling frequency = 5.5 * 500 = 2750 samples} $$



The rest of the subjects follow similar characteristics.

## Observations on CNN Classification Output

Despite the successful compilation of the script, the CNN classification results did not meet the expected standards. This outcome points to potential issues with the data quality or preprocessing steps rather than the script itself.

Throughout the execution, print statements confirmed that each step was executed correctly, producing the expected outputs. This consistency suggests that the issue may lie within the data preprocessing or characteristics.

In an effort to improve the results, Independent Component Analysis (ICA) was implemented across all six movements. Problematic ICAs were cataloged for exclusion in a CSV file, and this information was integrated into the primary CNN training script. Initial visual inspections of ICAs focused on extensive spatial distribution activity across multiple reference channels, which indicated potential noise or global artifacts rather than neural activity.

<div align="center">
<img src="https://github.com/EngrIbrahimAdnan/EEG-Movement-Intent-Research/assets/123921774/2e0b15ae-5ce7-4137-ab6d-84156cda2d1e">
</div>

When you plot ICA components using `ica.plot_components()`, MNE displays a topographic map for each component.

- **Blue**: Represents negative values or the negative polarity of the ICA component.
- **Red**: Represents positive values or the positive polarity of the ICA component.

These colors indicate the spatial distribution of the independent components across the scalp. For example, a component with strong red values in the frontal region and blue values in the parietal region might indicate a component that is particularly active in the frontal area with an opposite polarity in the parietal area.

However, this preliminary measure did not yield the desired improvement in classification accuracy, which remained unchanged.

Aligning and standardizing channel alignment across epochs within each exercise were intended to facilitate visual inspection. Each plot contained 10 rows, representing epochs from the same exercise, all pointing to the same reference point. This approach aimed to identify anomalies contributing to inaccuracies in the CNN script results. The epochs showed relatively similar characteristics, suggesting no significant anomalies.

Further attempts to diagnose the problem included downsampling the data from 500 Hz to 250 Hz. This resulted in 180 epochs for three test subjects, each lasting 5.5 seconds and comprising 3750 samples. Surprisingly, the classification issue persisted even after this adjustment, indicating that the challenge lies deeper within the data characteristics.

### Next Steps

Moving forward, it's imperative to explore advanced preprocessing techniques to enhance the data quality. The following steps are recommended:

1. **Advanced Preprocessing**: Implement more sophisticated preprocessing techniques to improve data consistency.
2. **Channel Alignment**: Standardize the alignment of EEG channels across epochs to facilitate visual inspection and improve model input consistency.
3. **Artifact Removal**: Develop and apply robust methods for removing artifacts from the EEG data to ensure cleaner signals.
4. **Data Augmentation**: Use data augmentation techniques to increase the diversity and volume of the training dataset, thereby improving the model's generalization capabilities.
5. **Hyperparameter Tuning**: Optimize the hyperparameters of the CNN model to enhance its performance on the classification task.

## Invitation for Collaboration

Decoding movement intent from EEG signals is a promising area of research with significant potential applications. Although initial results presented challenges, they also provide valuable insights and opportunities for improvement. We invite collaborators with expertise in signal processing and data science to join us in advancing this exciting field. Together, we can refine our methods and contribute to the development of reliable brain-computer interfaces for interpreting and acting on movement intent. This collaborative effort aims to push the boundaries of neural decoding and unlock new possibilities in assistive technologies.