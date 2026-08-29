# Dataset Instructions

## Dataset Used

This project uses the **GTZAN Music Genre Dataset** for music genre classification.

The dataset contains audio files organized into 10 music genres:

* Blues
* Classical
* Country
* Disco
* Hip-Hop
* Jazz
* Metal
* Pop
* Reggae
* Rock

## Dataset Structure

After downloading and extracting the dataset, the audio files should be organized like this:

```text
data/
└── genres_original/
    ├── blues/
    ├── classical/
    ├── country/
    ├── disco/
    ├── hiphop/
    ├── jazz/
    ├── metal/
    ├── pop/
    ├── reggae/
    └── rock/
```

Each genre folder contains `.wav` audio files.

## Important Note

The audio dataset is not included in this GitHub repository because of its large size.

Download the GTZAN dataset separately and place the `genres_original` folder inside the `data` folder before running the notebook.

## Preprocessing

The audio files are processed using **Librosa**. MFCC (Mel-Frequency Cepstral Coefficients) features are extracted from each audio file and converted into a fixed-size representation before being provided to the CNN model.

During preprocessing, one unreadable Jazz audio file was skipped because it could not be loaded successfully.

## Dataset Usage

The dataset is used only for educational and machine-learning project purposes.
