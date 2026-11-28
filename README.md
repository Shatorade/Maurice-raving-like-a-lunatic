# Maurice-raving-like-a-lunatic
Beginner software installation 
Add .gitignore
# LUMEN WILD — Software & Installation Guide

A beginner-friendly guide to the software, tools, and Python libraries used to build LUMEN WILD: an interactive light-art installation combining projection, motion tracking, electronics, and physical movement.

The following tools have different jobs. Some are development environments, some are Python libraries, and others communicate with hardware.

---

## 1. Core Software

| Software | What it does | Website |
|---|---|---|
| **Python** | Programming language used to build the project. | https://www.python.org/ |
| **Anaconda** | Python distribution that includes Conda for managing environments and packages. | https://www.anaconda.com/ |
| **Conda** | Installs and manages Python libraries and isolated environments. | https://docs.conda.io/ |
| **JupyterLab** | Interactive workspace for writing and testing Python code. | https://jupyter.org/ |
| **Arduino IDE** | Programs microcontrollers such as the ESP32. | https://www.arduino.cc/ |
| **Git** | Tracks code changes and versions. | https://git-scm.com/ |
| **GitHub** | Hosts code and project documentation online. | https://github.com/ |

## 2. Python Libraries

These are additional capabilities that Python can access.

| Library | What it does |
|---|---|
| **Pygame** | Creates graphics, animations, windows, and real-time interactive visuals. |
| **NumPy** | Performs mathematical calculations and works with arrays of numerical data. |
| **Pandas** | Organizes and analyzes data in tables. |
| **Matplotlib** | Creates plots, patterns, graphs, and visual experiments. |
| **OpenCV** | Processes camera images and supports computer vision and motion tracking. |
| **SciPy** | Provides advanced scientific and mathematical tools. |
| **Pillow** | Opens, edits, and processes images. |
| **PySerial** | Allows Python to communicate with devices through serial connections, including an ESP32. |
| **IPykernel** | Allows Jupyter notebooks to use a particular Python environment. |

## 3. Installation Commands

### Create and activate the project environment

```bash
conda create -n lumen-wild python=3.9
conda activate lumen-wild
```

### Install the main libraries

```bash
conda install -c conda-forge pygame numpy pandas matplotlib opencv scipy pillow jupyterlab ipykernel
```

### Install serial communication support

```bash
python -m pip install pyserial
```

### Launch JupyterLab

```bash
jupyter lab
```

## 4. What Each Library Looks Like in Python

These are the commands used inside Python scripts or notebooks to access each library.

| Library | Python import |
|---|---|
| Pygame | `import pygame` |
| NumPy | `import numpy as np` |
| Pandas | `import pandas as pd` |
| Matplotlib | `import matplotlib.pyplot as plt` |
| OpenCV | `import cv2` |
| SciPy | `import scipy` |
| Pillow | `from PIL import Image` |
| PySerial | `import serial` |

## 5. How These Tools Work Together

**Python + Pygame:** Creates the visual environment and animations.

**NumPy + Matplotlib:** Helps experiment with mathematical patterns, shapes, and visual effects.

**OpenCV:** Uses camera input to detect movement and changes in the environment.

**Python + PySerial:** Sends information between the computer and microcontrollers.

**Arduino IDE + ESP32:** Programs physical electronics, sensors, servos, and lighting.

**JupyterLab:** Provides a place to experiment with code before incorporating it into the main project.

## 6. Check Your Installation

Run this command in Terminal to check that the main libraries are available:

```bash
python -c "import pygame, numpy, pandas, matplotlib, cv2, scipy; from PIL import Image; import serial; print('LUMEN WILD libraries are ready!')"
```

If you see the success message, the imports worked.

## 7. Useful Resources

- Python tutorials: https://docs.python.org/3/tutorial/
- Pygame documentation: https://www.pygame.org/docs/
- NumPy tutorials: https://numpy.org/learn/
- Pandas tutorials: https://pandas.pydata.org/docs/getting_started/
- Matplotlib tutorials: https://matplotlib.org/stable/tutorials/
- OpenCV tutorials: https://docs.opencv.org/
- SciPy tutorials: https://docs.scipy.org/doc/scipy/tutorial/
- Arduino documentation: https://docs.arduino.cc/

---

*LUMEN WILD is an ongoing creative technology experiment. This list is intended to help other artists, beginners, and curious makers explore the tools behind interactive visual art.*
