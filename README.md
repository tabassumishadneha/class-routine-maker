# Class Routine Maker (CSP + Genetic Algorithm)

CSE-3636 Artificial Intelligence Lab, International Islamic University Chittagong

Team: Tabassum Eshad Neha (C241466), Nowshin Tajmenur Rahim (C241493), Adrita Nandi (C241474)
Instructor: Raisa Nuzhat

## What this project does
It makes a weekly class routine with no clash (no teacher, room or section used twice at the same time). It then improves the routine with a Genetic Algorithm. We do not use machine learning.

## Datasets
1. Real IIUC CSE class routine (Female), Autumn 2026, 5th semester (sections 5AF to 5DF). We use 16, 32 and 65 classes. The real routine is used only to compare with our result.
2. ITC-2007 Curriculum-based Course Timetabling, instance comp01 (University of Udine).

## Methods
- Backtracking
- Backtracking + Forward Checking
- Forward Checking + MRV (fewest choices first)
- AC-3 + Forward Checking + MRV
- Hill Climbing
- CSP + Genetic Algorithm

## How to run
1. Open `Class_Routine_Maker_Full.ipynb` in Google Colab.
2. Upload the two zip files of the datasets (or the folders `iiuc_dataset` and `itc_comp01`).
3. Click Runtime, then Run all.
4. The last cell opens a Gradio screen. Choose a dataset and a method, then click Submit.

## Files
- `Class_Routine_Maker_Full.ipynb`: all the code
- `iiuc_dataset/`: IIUC data as CSV files
- `itc_comp01/`: ITC-2007 comp01 as CSV files

## Notes
- The penalty for IIUC counts gaps in a section's day and the number of days each teacher comes.
- The penalty for comp01 follows the ITC-2007 soft rules (room capacity, minimum working days, compactness, room stability). It is our own implementation, so the scores are not official.
