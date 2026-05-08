# Classical Piano Music Generation Using LSTM, VAE, Transformer, and RL-Based Preference Tuning

This project is an unsupervised deep learning based classical piano music generation system. The project uses the **MAESTRO v3.0.0** MIDI dataset and generates new piano music using multiple models, including an LSTM Autoencoder, LSTM Variational Autoencoder, Transformer model, RL-style reward tuning, and baseline models.

The full implementation is provided in the notebook:

```text
Classical_piano_music_generation_lstm_vae_transformer.ipynb
```

The project generates MIDI files and WAV audio files so that the final generated classical piano outputs can be listened to and compared.

---

## Report

The full  paper for this project can be accessed from the link below:

[View Conference Paper PDF](https://drive.google.com/file/d/1TAINeagq-ebwq74btF0X36Synrbij4fo/view?usp=sharing)

---

## Group Members and Contributions

| Group Member | Contribution |
|---|---|
| **Ifaz Tazwar Ahmed** | Completed the **EDA**, **Task 1: LSTM Autoencoder**, and **Task 2: LSTM Variational Autoencoder** parts of the project. |
| **Sajidur Rahman Siam** | Completed **Task 3: Transformer-based Music Generation**, **Task 4: RL-style Reward/Preference Tuning**, and the **baseline models**. |

---

## Project Objectives

The main objectives of this project are:

1. To preprocess classical piano MIDI files from the MAESTRO dataset.
2. To explore the dataset using pitch and duration distribution plots.
3. To generate classical piano music using different unsupervised/deep learning models.
4. To compare the generated outputs with simple baseline models.
5. To save the generated music in both MIDI and WAV formats.
6. To evaluate the musical quality using plots, generated outputs, and listening-based comparison.

---

## Dataset

The project uses the **MAESTRO v3.0.0** dataset. The dataset contains classical piano performances in MIDI format. MIDI data is suitable for this project because it stores symbolic music information such as:

- Pitch
- Note start time
- Note duration
- Velocity

These features help the models learn note patterns, rhythm, and structure from classical piano performances.

---

## Project File Structure

```text
MUSIC-GENERATION-UNSUPERVISED/
│
├── Data/
│   └── maestro-v3.0.0/
│       ├── 2004/
│       ├── 2006/
│       ├── 2008/
│       ├── 2009/
│       ├── 2011/
│       ├── 2013/
│       ├── 2014/
│       ├── 2015/
│       ├── 2017/
│       ├── 2018/
│       ├── LICENSE
│       ├── maestro-v3.0.0.csv
│       ├── maestro-v3.0.0.json
│       └── README
│
├── Final_5_classical_piano_files/
│   ├── MIDI Files/
│   └── WAV Files/
│
├── Plots/
│   ├── duration_distribution.png
│   ├── pitch_distribution.png
│   ├── task1_autoencoder_loss.png
│   ├── task2_vae_loss.png
│   ├── task3_transformer_loss.png
│   ├── task3_transformer_perplexity.png
│   └── task4_rl_reward.png
│
├── Classical_piano_music_generation_lstm_vae_transformer.ipynb
├── requirements.txt
└── README.md
```

---

## File and Folder Explanation

### `Data/maestro-v3.0.0/`

This folder contains the MAESTRO dataset used for training and evaluation. The yearly folders such as `2004`, `2006`, `2008`, and others contain the MIDI files. The metadata files are also included in this folder.

### `maestro-v3.0.0.csv`

This CSV file contains important metadata about the MAESTRO dataset, including file names, years, composers, titles, and train/validation/test split information. The notebook uses this file to locate and select MIDI files for training.

### `maestro-v3.0.0.json`

This JSON file contains metadata information about the dataset in JSON format. It can be used for additional dataset analysis if needed.

### `LICENSE`

This file contains the license information for the MAESTRO dataset.

### `README`

This is the original dataset README file provided with the MAESTRO dataset.

### `Final_5_classical_piano_files/`

This folder contains the final selected five generated classical piano outputs.

### `Final_5_classical_piano_files/MIDI Files/`

This folder contains the final generated MIDI files. MIDI files are symbolic music files and can be opened using MIDI players, DAWs, or music software.

### `Final_5_classical_piano_files/WAV Files/`

This folder contains the converted WAV files of the generated MIDI outputs. These files can be directly played and listened to as audio.

### `Plots/`

This folder contains all project plots and training graphs. These plots are useful for understanding dataset distribution and model training performance.

### `Classical_piano_music_generation_lstm_vae_transformer.ipynb`

This is the main notebook of the project. It contains the complete implementation, including:

- Dataset loading
- MIDI preprocessing
- Exploratory data analysis
- Task 1: LSTM Autoencoder
- Task 2: LSTM Variational Autoencoder
- Task 3: Transformer-based music generation
- Task 4: RL-style reward tuning
- Baseline model implementation
- MIDI generation
- WAV conversion
- Plot generation
- Final output saving

### `requirements.txt`

This file contains the required Python libraries for running the project.

---

## Project Tasks

## EDA: Exploratory Data Analysis

The exploratory data analysis part studies the MIDI dataset before model training. It includes pitch distribution and note duration distribution. This helps us understand the range of notes and timing patterns present in the classical piano dataset.

**Completed by:** Ifaz Tazwar Ahmed

---

## Task 1: LSTM Autoencoder

The LSTM Autoencoder learns a compressed representation of MIDI note sequences. The encoder converts the input note sequence into a latent representation, and the decoder reconstructs the original sequence from that representation.

This model helps the project understand whether LSTM-based sequence learning can capture classical piano note patterns.

**Completed by:** Ifaz Tazwar Ahmed

---

## Task 2: LSTM Variational Autoencoder

The LSTM Variational Autoencoder extends the autoencoder by learning a probabilistic latent space. This allows the model to generate new variations by sampling from the learned distribution.

This model is useful for music generation because it can create outputs that are not exact copies of the training data but still follow learned musical patterns.

**Completed by:** Ifaz Tazwar Ahmed

---

## Task 3: Transformer-Based Music Generation

The Transformer model generates music by learning relationships between previous and future notes. It uses attention-based sequence modeling to predict new notes from earlier note patterns.

This task focuses on generating more structured musical sequences compared with simple random or Markov-based generation.

**Completed by:** Sajidur Rahman Siam

---

## Task 4: RL-Style Reward / Preference Tuning

The RL-style reward tuning part improves generated outputs using a handcrafted reward function. The reward function checks musical qualities such as smoother pitch movement, controlled repetition, suitable rhythm, and better classical piano style.

This task helps guide the generated music toward more listenable and classical-sounding outputs.

**Completed by:** Sajidur Rahman Siam

---

## Baseline Models

Two baseline models are used for comparison:

1. **Random Baseline Model**  
   This model randomly selects note values and generates music without learning real sequence patterns.

2. **Markov Chain Baseline Model**  
   This model learns simple note transition probabilities and generates music based on previous note states.

The baseline models are important because they show how the deep learning models perform compared with simpler generation methods.

**Completed by:** Sajidur Rahman Siam

---

## Plots and Results

The following plots are generated from the project and stored in the `Plots/` folder.

### Pitch Distribution

This plot shows the distribution of pitches in the selected MAESTRO MIDI data.

![Pitch Distribution](Plots/pitch_distribution.png)

### Duration Distribution

This plot shows the distribution of note durations in the dataset.

![Duration Distribution](Plots/duration_distribution.png)

### Task 1: LSTM Autoencoder Loss

This plot shows the training loss of the LSTM Autoencoder model.

![Task 1 Autoencoder Loss](Plots/task1_autoencoder_loss.png)

### Task 2: LSTM VAE Loss

This plot shows the training loss of the LSTM Variational Autoencoder model.

![Task 2 VAE Loss](Plots/task2_vae_loss.png)

### Task 3: Transformer Loss

This plot shows the training loss of the Transformer model.

![Task 3 Transformer Loss](Plots/task3_transformer_loss.png)

### Task 3: Transformer Perplexity

This plot shows the perplexity of the Transformer model during training.

![Task 3 Transformer Perplexity](Plots/task3_transformer_perplexity.png)

### Task 4: RL Reward

This plot shows the reward trend during the RL-style tuning process.

![Task 4 RL Reward](Plots/task4_rl_reward.png)

---

## Final Generated Music Outputs

The final five generated classical piano music files are stored in:

```text
Final_5_classical_piano_files/MIDI Files/
Final_5_classical_piano_files/WAV Files/
```

The MIDI files are useful for symbolic music analysis, while the WAV files are useful for direct listening.

---

## Listen to the Final Generated WAV Files

The final WAV files were uploaded to Google Drive. Replace the placeholder links below with the actual Google Drive share links.

| Output | WAV File | Listen Link |
|---|---|---|
| Generated Music 1 | `final_classical_piano_1.wav` | [Listen on Google Drive](https://drive.google.com/file/d/1IeuyeZhlC9sujFdkibiNprDDT_lqSYHi/view?usp=drive_link) |
| Generated Music 2 | `final_classical_piano_2.wav` | [Listen on Google Drive](https://drive.google.com/file/d/1bKdQzncsbGXvILLWf5kCybMit89YxAyC/view?usp=sharing) |
| Generated Music 3 | `final_classical_piano_3.wav` | [Listen on Google Drive](https://drive.google.com/file/d/1BhjQfb_T-rrSwBm3bKmshWQiC_05zcg4/view?usp=sharing) |
| Generated Music 4 | `final_classical_piano_4.wav` | [Listen on Google Drive](https://drive.google.com/file/d/1BhjQfb_T-rrSwBm3bKmshWQiC_05zcg4/view?usp=sharing) |
| Generated Music 5 | `final_classical_piano_5.wav` | [Listen on Google Drive](https://drive.google.com/file/d/1BOQ6Nug0R9d9yvH4lNw3UicE93bpGeGz/view?usp=sharing) |






---

## Summary

This project shows how deep learning can be used to generate classical piano music from MIDI data. The project compares several models, including LSTM Autoencoder, LSTM Variational Autoencoder, Transformer, RL-style tuning, and baseline models. The final outputs are saved as MIDI and WAV files so they can be analyzed and listened to.

The work was divided between the two group members. Ifaz Tazwar Ahmed completed the EDA, Task 1, and Task 2. Sajidur Rahman Siam completed Task 3, Task 4, and the baseline models. Together, these parts form a complete classical piano music generation pipeline.