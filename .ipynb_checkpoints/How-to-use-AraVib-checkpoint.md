# 0. Topics

1. Preparation
1. Run AraVib
1. Output
1. Test samples

# 1. Preparation

A set of movies (.mov or .MOV files) captured by slow-motion mode of iPhone/iPad camera are put in `AraVib/mov/movie_tmp`.

<img src="https://github.com/MTNakata/Image_folder/blob/master/AraVib_prep_001.png" width="450">

If you import a set of movie files from your iPhone or iPad via wired connection using Photos App on Mac, the files will be found in the following folder.

`Pictures/Photos Library.photoslibrary/Masters/[YYYY]/[MM]/[DD]/`

All files in `AraVib / mov / movie_tmp` are automatically analyzed.  
Remove files which you don't want to analyze from the folder.

# 2. Run AraVib

Run AraVib on the Terminal when you are ready!

```sh
$ python3 AraVib.py
```

Next, input the date of your analysis (e.g. `2017-12-18`).

```
Input date of image files (YYYY-MM-DD): 
```

The date is used for file names and the list of results.

Then, you will be asked the next question.

```
Record images in process? (y/n):
```

In the case of `y`, the binary images and the red marker-tracing images are output.  
If `n`, the record process is omitted and the run time will be shortened.

# 3. Output

Three types of graphs are output to `AraVib/mov/summary` for each sample analysis.

`[date]_[sample_no]_displacement_vibration.png` : a raw data of the free vibration  
`[date]_[sample_no]_hanning_vibration.png` : a Hanning-transformed vibration data   
`[date]_[sample_no]_fft_power_spectrum.png` : a FFT power spectrum  

The list of the damped natural frequencies are output as .csv files to `AraVib/mov/summary` when all the samples have been analyzed.

# 4. Test samples

You can find several test samples in `AraVib/mov/_sample_files/movie_tmp`.  
Move these files to `AraVib/mov/movie_tmp` and experience AraVib!