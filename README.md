# Startathon-Tinskins
Duality AI Semantic Segmentation Project
Off-Road Desert Semantic SegmentationStartathon Hackathon 2026 | VIT Bhopal Project Overview
This project implements a semantic segmentation pipeline for autonomous navigation in off-road desert environments. The model classifies 10 environmental classes: Trees, Lush Bushes, Dry Grass, Dry Bushes, Ground Clutter, Flowers, Logs, Rocks, Landscape, and Sky. 
The system utilizes a DINOv2 backbone to achieve robust feature extraction on synthetic data generated from the Duality AI Falcon platform.Final Performance MetricsThe following results were achieved after 50 training epochs on an NVIDIA RTX 3050 GPU:MetricValueMean Validation IoU0.4973Mean Test IoU0.2208Final Training Loss0.4893Inference Speed~4.94 batches/sec (< 50ms per image) The model successfully meets the required real-time inference benchmark of < 50ms per image for deployment scenarios.Setup and Installation1. Environment ConfigurationThe project runs on a Conda environment named EDU.Bashconda activate EDU
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install matplotlib ultralytics opencv-python

2. Dataset StructureFor scripts to execute correctly, maintain the following directory structure:Plaintext/Startathon
├── train_segmentation.py
├── test_segmentation.py
├── visualize.py
├── final_optimized_segmentation.pth
├── Color_Images/ 
└── Segmentation/ 

Usage Instructions Training 
To train the model using GPU acceleration:Bashpython train_segmentation.py --data_dir ./Offroad_Segmentation_Training_Dataset
Testing and EvaluationTo generate final IoU metrics (includes fix for Windows OpenMP conflicts):Bashset KMP_DUPLICATE_LIB_OK=TRUE
python test_segmentation.py --data_dir ./

Visualization
To generate side-by-side comparison images for qualitative analysis:Bashpython visualize.py
Technical Resilience & TroubleshootingSeveral critical issues were resolved during development to ensure model stability:Hardware Migration: Successfully transitioned training from an i7 CPU to an RTX 3050 GPU, reducing epoch time from 21 minutes to ~5 minutes.Path Resolution: Fixed FileNotFoundError [WinError 3] by standardizing the directory structure for Color_Images and Segmentation folders.
Library Conflicts: Resolved OMP: Error #15 by configuring the KMP_DUPLICATE_LIB_OK environment variable, allowing the evaluation of 1,002 images without crashes.
