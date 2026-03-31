# fault_classification_model.ipynb
AI-driven fault detection and classification in power transmission systems.
Enhancing Remote Sensing Image Clarity: A Comparative Study of FFA-Net and GridDehazeNet

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19347616.svg)](https://doi.org/10.5281/zenodo.19347616)

This repository contains the official implementation of the paper:

> Enhancing Remote Sensing Image Clarity: A Comparative Study of FFA-Net and GridDehazeNet
> P Karthikeyan, R Kumaravel, A B R Sree Harniyaa, S Nasreen Firdouse, S Shanmathi, T Asmitha
> Submitted to *The Visual Computer*, 2026  

📌 Note to Readers
This code is directly related to the manuscript currently under review 
at The Visual Computer. If you use this code, please cite our paper 
(see Citation section below).

Requirements
- Python 3.8+
- torch == 2.0.0
- numpy == 1.24.0
- opencv-python
- matplotlib

Install all dependencies:
pip install -r requirements.txt

How to Run
1. Clone this repository
2. Open the notebook: satellite_image.ipynb and GriddehazeNet.ipynb
3. Follow the cells step by step

Or open directly in Colab:
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)] ( https://colab.research.google.com/drive/1P70aG4IMvop4fMmMtt_6Ael96shh8IR?usp=sharing,https://colab.research.google.com/drive/1cOvD7AxTqmMzsTChTNU01SvRQSDajVdt?usp=sharing)

Dataset
- Dataset name: __Reside _
- Download from: __kaggle _
- Place it in the /data folder

Results
Metric	Score
Accuracy	92%

Citation
If you use this code, please cite:

@article {sreeharniyaa2026,
title   = {Enhancing Remote Sensing Image Clarity: A Comparative Study of FFA-Net and GridDehazeNet },
author = { P Karthikeyan and R Kumaravel},
journal = {The Visual Computer},
year    = {2026}
}

 License
This project is licensed under the MIT License.
