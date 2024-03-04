# **SMS-InI pulse sequence**

## **1. Introduction**
The simultaneous multi-slice inverse imaging (SMS-InI) integrates the state-of-the-art blipped-CAIPI-EPI and simultaneous echo refocusing (SER) in image acquisition and regularized reconstruction in order to achieve high spatiotemporal resolution with high computational efficiency. The aim of this page is to demonstrate how to use SMS-InI pulse sequence with either blip down or blip up phase encoding scheme. 

***

## **2. SMS-InI timing diagram**
The timing diagram of the pulse sequence has is illustrated for the blip down phase encoding scheme in the following figure.

![Untitled 001](https://github.com/Lin-Brain-Lab/SMS-InI/assets/152513951/e09bda93-2b3c-4fd4-b1d2-331e7e1c5c04)

***

## **3. Phase encoding scheme**

The desired phase encoding scheme can be selected on the special card, and through the PE direction drop down menu, as shown on following figure. Here, "Standard" stands for the blip down, and "Inverted" stands for the blip up phase encoding schemes. 
  
![Untitled 002](https://github.com/Lin-Brain-Lab/SMS-InI/assets/152513951/570de34e-3ea5-4ddb-97cc-cfb10b29a759)

***

## **4. Measurement**
For the offline reconstruction to be successful,  both a "reference scan" and "accelerated scans" are required. The reference scan is performed while the "Reference Scan" check box is selected on the special card. While the same slice prescription is essential for both scans, the reference scan can be performed with a limited number of bold measurements. Other imaging parameters are the same for both scans.

Suggested protocols can be found at the end of this page.

***

## **5. References**
1. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5717110/

***

## **6. Protocols**


***
