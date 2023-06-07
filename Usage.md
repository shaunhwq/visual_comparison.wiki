### <u> Installation </u>

Create a virtual environment with Python 3.8. Then,

```
pip3 install customtkinter opencv-python pillow tqdm
```

Next, install the necessary package for the copy image to clipboard feature
```
# MacOS - None

# Windows
pip3 install pywin32

# Linux
pip3 install klembord
```


### <u> Folder Structure </u>
Your files should be stored in the following manner:

```
root
├── file1.jpg  # Files will be excluded
├── method_1  # Could be name of algorithm or outputs from epoch
    ├── file1
    ├── file2
    └── ...
├── method_2
    ├── file1
    ├── file2
    └── ...
└── source  # source folder (used for preview). Can be specified in run.py
    ├── file1
    ├── file2
    └── ...
```

Requirements
- Minimum of 2 folders since this is a comparison tool.
- Each folder contains enhanced images from a single method.
- Each file must have the same name as the source file.
- Files which have the same name across <b><u>ALL</u></b> subdirectories will be retrieved.
- Images & videos should all have the same size (since we need to overlay/crop and join them)
- Files in root folder will be excluded

### <u> Running the program </u>
```
usage: run.py [-h] [--root ROOT] [--preview_folder PREVIEW_FOLDER]

optional arguments:
  -h, --help            show this help message and exit
  --root ROOT           Path to root directory
  --preview_folder PREVIEW_FOLDER
                        Folder to preview
```