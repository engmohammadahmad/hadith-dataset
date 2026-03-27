\# Hadith Matn Dataset for Fabricated Hadith Detection using AraBERT



This repository provides the dataset used in the research paper:



"Prophetic Authorial Style Modeling for Detecting Fabricated Hadiths Using AraBERT"



The dataset was constructed to support research on automatic detection of fabricated Hadiths (Mawḍūʿ) using Natural Language Processing (NLP) and transformer-based models, specifically AraBERT.



The dataset focuses exclusively on the Matn (textual content) of Hadith and excludes the Isnad (chain of narration) to study linguistic patterns present in the Prophet’s speech.



\---



\# Dataset Description



The dataset contains Arabic Hadith texts categorized into two classes:



1\. Sahih Hadith – authentic Hadith texts  

2\. Mawḍūʿ Hadith – fabricated Hadith texts  



The dataset was carefully curated to include only the direct speech of the Prophet Muhammad (ﷺ) extracted from the Hadith Matn.



Narrative descriptions, companions' dialogues, and contextual storytelling were removed to ensure the dataset focuses specifically on the Prophetic speech style.



\---



\# Dataset Statistics



Class distribution:



Sahih Hadith: 1498  

Mawḍūʿ Hadith: 1498  



Total dataset size: 2996 Hadith texts



The dataset is perfectly balanced to avoid bias during machine learning training.



\---



\# Data Sources



The dataset was constructed using two primary sources.



Authentic Hadiths (Sahih):



The authentic Hadith texts were extracted from the Sahih al-Bukhari dataset available through the HuggingFace datasets platform.



Fabricated Hadiths (Mawḍūʿ):



The fabricated Hadith texts were collected from the MAHADDAT dataset provided in the MHDetection GitHub repository.



\---



\# Dataset Construction Methodology



The dataset was built through several preprocessing and filtering steps to ensure high data quality and reduce noise.



\## 1. Manual Matn Extraction



Only the direct speech of the Prophet (ﷺ) was retained.



The following types of texts were excluded:



\- Narrations describing actions of the Prophet

\- Companions' explanations

\- Long dialogues containing non-Prophetic speech

\- Narrative descriptions



Only sentences representing complete Prophetic statements were included.



\---



\## 2. Text Preprocessing



The following preprocessing operations were applied:



\- Removal of Arabic diacritics (Tashkeel)

\- Removal of punctuation

\- Normalization of Arabic text

\- Cleaning formatting artifacts



Example:



Before preprocessing:



إِنَّمَا الأَعْمَالُ بِالنِّيَّاتِ



After preprocessing:



انما الاعمال بالنيات



\---



\## 3. Exact Duplicate Removal



Exact duplicate texts were removed to prevent bias caused by repeated samples.



Initial dataset size:



Sahih: 1683  

Mawḍūʿ: 1637



After duplicate removal:



Sahih: 1637  

Mawḍūʿ: 1630



\---



\## 4. Near-Duplicate Filtering



A textual similarity filtering process was applied to remove highly similar Hadith texts to reduce potential data leakage during training.



After similarity filtering:



Sahih: 1544  

Mawḍūʿ: 1498



\---



\## 5. Dataset Balancing



To prevent class imbalance and biased predictions, the dataset was balanced using random down-sampling.



Final dataset size:



Sahih: 1498  

Mawḍūʿ: 1498  



Total samples: 2996



\---



\# File Structure



dataset/



Sahih\_balanced.csv  

Mawdu\_balanced.csv  

hadith\_raw\_sahih.csv  

hadith\_raw\_mawdu.csv



File descriptions:



Sahih\_balanced.csv  

Final balanced dataset containing authentic Hadith Matn texts.



Mawdu\_balanced.csv  

Final balanced dataset containing fabricated Hadith Matn texts.



hadith\_raw\_sahih.csv  

Raw authentic Hadith dataset before preprocessing and filtering.



hadith\_raw\_mawdu.csv  

Raw fabricated Hadith dataset before preprocessing and filtering.



\---



\# Dataset Usage



This dataset can be used for multiple research tasks, including:



\- Hadith authenticity classification

\- Arabic Natural Language Processing research

\- Stylometric analysis

\- Transformer model training

\- Authorship attribution studies

\- Religious text classification



Example machine learning task:



Input: Hadith Matn text  

Output: Classification label (Sahih or Mawdu)



\---



\# Research Context



The dataset was used to fine-tune the AraBERT transformer model for Hadith authenticity classification.



The trained model achieved the following performance:



Accuracy: 87%  

ROC-AUC: 0.92  

F1-Score: 0.878



The model was evaluated using an independent external test dataset to ensure unbiased evaluation.



\---



\# Ethical Considerations



This dataset is intended strictly for academic and research purposes.



Automatic classification results should not be considered a replacement for traditional Hadith scholarship.



The proposed system is designed only as an auxiliary analytical tool to support researchers in large-scale textual analysis.



\---



\# Citation



If you use this dataset in your research, please cite:



Shaaban, M., Elshenawy, A., \& Gamal El-Din, S.



Prophetic Authorial Style Modeling for Detecting Fabricated Hadiths Using AraBERT.



Journal of Computing \& Biomedical Informatics.



\---



\# Author



Mohammed Shaaban  

Faculty of Engineering  

Al-Azhar University  

Cairo, Egypt



Email:  

eng.mashaaban@yahoo.com



\---



\# License



This dataset is released for research and academic use.



Users are encouraged to cite the associated research when using the dataset.

