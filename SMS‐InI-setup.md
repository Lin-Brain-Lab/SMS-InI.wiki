# **Simultaneous multi-slice inverse imaging (SMS-InI) pulse sequence**

## **1. Introduction**
The simultaneous multi-slice inverse imaging (SMS-InI) integrates the state-of-the-art blipped-CAIPI-EPI and simultaneous echo refocusing (SER) in image acquisition and regularized reconstruction in order to achieve high spatiotemporal resolution with high computational efficiency. The aim of this page is to demonstrate how to use SMS-InI pulse sequence with either blip down or blip up phase encoding scheme. 

***

## **2. Timing diagram**
In this method, there are two different options available for phase encoding: blip down and blip up, and the k-space sampling is accomplished through a linear trajectory (i.e. either top-bottom or bottom-top depending on the phase encoding scheme selected). There are also 2 slice-selective radio-frequency excitation pulses implemented for a multi-slice data acquisition. The timing diagram of the pulse sequence is shown for blip down phase encoding scheme:

![Untitled 001](https://github.com/Lin-Brain-Lab/SMS-InI/assets/152513951/e09bda93-2b3c-4fd4-b1d2-331e7e1c5c04)

***

## **3. Phase encoding**

The most recent version of the pulse sequence provides the option of two different phase encoding schemes, blip down and blip up. The desired phase encoding scheme can be selected through the "PE direction" drop down menu on the UI special card, as shown on following figure, where, "Standard" stands for the blip down, and "Inverted" stands for the blip up phase encoding schemes. 
  
![Untitled 002](https://github.com/Lin-Brain-Lab/SMS-InI/assets/152513951/570de34e-3ea5-4ddb-97cc-cfb10b29a759)

***

## **4. Data acquisition**
The offline reconstruction requires  both a "reference scan" and "accelerated scans". The reference scan can be performed by selecting the "Reference Scan" check box on the UI special card. While the same slice prescription is essential for both scans, the reference scan can be acquired for smaller number of bold measurements. Other imaging parameters are the same for both scans.

Suggested protocols for both scans can be found in section 5.

***

## **5. Protocols**

1. [Reference scan](https://github.com/Lin-Brain-Lab/SMS-InI/files/14527807/MBSIREPI.ref_blip.down.pdf)

2. [Accelerated scan](https://github.com/Lin-Brain-Lab/SMS-InI/files/14527809/MBSIREPI.acc_blip.down.pdf)

***

## **6. Source code**

The pulse sequence source code can be requested [here](https://drive.google.com/file/d/1ZZAboLUxgx08nestayNM1wEnRBIQOZKy/view?usp=sharing).

***

## **7. Installation**

Copy the so and dll files to %CustomerSeq% and the sequence will be visible in DotCockpit.

Create protocol from DotCockpit by dragging the sequence from Default.


## **8. References**

Method of SMS-INI: 

- [Simultaneous multi-slice inverse imaging (SMS-InI)](https://pubmed.ncbi.nlm.nih.gov/29208906/). 

Applications of SMS-InI for concurrent EEG-MRI:

- [Concurrent electrophysiological and hemodynamic measurements of evoked neural oscillations in human visual cortex using sparsely interleaved fast fMRI and EEG ](https://pubmed.ncbi.nlm.nih.gov/32389729/).
  
- [Ballistocardiogram suppression in concurrent EEG-MRI by dynamic modeling of heartbeats](https://pubmed.ncbi.nlm.nih.gov/35695703/)

***