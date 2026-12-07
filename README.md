# Helpful coding downloads
<img width="439" height="390" alt="image" src="https://github.com/user-attachments/assets/0c5f87a4-a715-41cd-b410-10e76b5a3753" />


A beginner-friendly guide to the software, tools, and Python libraries used to build LUMEN WILD: an interactive light-art installation combining projection, motion tracking, electronics, and physical movement.

The following tools have different jobs. Some are development environments, some are Python libraries, and others communicate with hardware. i love Python because why nit program your computer to do everything instead of downpading a million different progrrams 

# Python Tools & Libraries: A Beginner's Guide

A beginner-friendly collection of Python software, libraries, and tools for programming, creative coding, data analysis, and interactive visuals.

Each link takes you to the official website or installation instructions for that individual tool or package. You'll also find Terminal commands showing how to install, access, and check that each package is working.

## 1. Python & Development Software

These are the main programs used to write, run, and manage Python code.

| Software | Description | Official Download |
|---|---|---|
| **Python** | The programming language used to write and run code. | [Download Python](https://www.python.org/downloads/) |
| **Anaconda** | A Python distribution that includes tools for managing packages and environments. | [Download Anaconda](https://www.anaconda.com/download) |
| **JupyterLab** | An interactive workspace for writing and testing code in notebooks. | [JupyterLab](https://jupyter.org/install) |
| **Arduino IDE** | Software for programming microcontrollers and electronics. | [Download Arduino IDE](https://www.arduino.cc/en/software) |
| **Git** | Tracks changes to code and helps manage projects. | [Download Git](https://git-scm.com/downloads) |

## 2. Python Libraries & Packages

Python libraries are collections of pre-written tools that give Python additional capabilities. Instead of writing everything from scratch, you can install a library and access its functions in your own programs.

| Package | What it does | Official Website |
|---|---|---|
| **Pygame** | Creates graphics, animations, games, and interactive visuals. | [Pygame](https://www.pygame.org/) |
| **NumPy** | Performs mathematical calculations and works with numerical arrays. | [NumPy](https://numpy.org/) |
| **Pandas** | Organizes, processes, and analyzes data in tables. | [Pandas](https://pandas.pydata.org/) |
| **Matplotlib** | Creates graphs, patterns, plots, and visual experiments. | [Matplotlib](https://matplotlib.org/) |
| **OpenCV** | Processes images and video, including camera-based motion tracking. | [OpenCV](https://opencv.org/) |
| **SciPy** | Provides advanced mathematical and scientific computing tools. | [SciPy](https://scipy.org/) |
| **Pillow** | Opens, edits, and processes images. | [Pillow](https://python-pillow.org/) |
| **PySerial** | Allows Python to communicate with electronics through serial connections. | [PySerial](https://pyserial.readthedocs.io/) |

## 3. Installing Packages Through Terminal

Once Python or Anaconda is installed, you can use Terminal to install individual Python packages.

**Using pip:**

```bash
python -m pip install pygame
```

Replace `pygame` with the name of whichever package you want to install.

**Using Conda:**

```bash
conda install -c conda-forge numpy
```

Replace `numpy` with the package name.

You can also install several packages together:

```bash
python -m pip install pygame numpy pandas matplotlib opencv-python scipy pillow pyserial jupyterlab
```

## 4. Accessing Packages in Python

Installing a package makes it available to your Python programs. To use a package, import it into your Python script or notebook.

| Package | Python Import Command |
|---|---|
| Pygame | `import pygame` |
| NumPy | `import numpy as np` |
| Pandas | `import pandas as pd` |
| Matplotlib | `import matplotlib.pyplot as plt` |
| OpenCV | `import cv2` |
| SciPy | `import scipy` |
| Pillow | `from PIL import Image` |
| PySerial | `import serial` |

## 5. Checking That Packages Installed Successfully

You can check whether Python can access your packages directly through Terminal.

For example:

```bash
python -c "import pygame; print('Pygame installed successfully!')"
```

To check several packages at once:

```bash
python -c "import pygame, numpy, pandas, matplotlib, cv2, scipy, serial; from PIL import Image; print('All packages imported successfully!')"
```

If you see the success message without an error, Python was able to import the packages.

You can also check individual package versions:

```bash
python -m pip show pygame
```

Replace `pygame` with the package you want to check.

To see all packages installed in your current Python environment:

```bash
python -m pip list
```

## 6. Opening JupyterLab

After installing JupyterLab, open it from Terminal:

```bash
jupyter lab
```

This launches an interactive coding workspace where you can write Python, run individual sections of code, and experiment with libraries.

## 7. Helpful Learning Resources

- [Python Beginner's Tutorial](https://docs.python.org/3/tutorial/)
- [Pygame Documentation](https://www.pygame.org/docs/)
- [NumPy Learning Resources](https://numpy.org/learn/)
- [Pandas Getting Started](https://pandas.pydata.org/docs/getting_started/)
- [Matplotlib Tutorials](https://matplotlib.org/stable/tutorials/)
- [OpenCV Documentation](https://docs.opencv.org/)
- [SciPy Tutorials](https://docs.scipy.org/doc/scipy/tutorial/)
- [Arduino Documentation](https://docs.arduino.cc/)

---

**A note for beginners:** Packages are installed into a particular Python environment. If you install a package in one environment but run Python from another, it may not be available there. Make sure you install and run your packages in the same environment.

Happy experimenting and creative coding!
