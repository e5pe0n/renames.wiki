# Evaluation of command functions


|Item|Fast|Slow|
|:---:|:---:|:---:|
|glob 100 file path or names on current dir|`os.scandir()` (295 us)|`glob.glob()` (2.2 ms)|
|rename 100 files on current dir|`os.rename()` (147 ms)|`shutil.move()` (291 ms)|