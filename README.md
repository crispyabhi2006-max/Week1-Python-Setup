# Week 1: Python Setup

This repository contains a starter Jupyter notebook for the Week 1 setup task.

## Requirements
- Python 3
- JupyterLab or Jupyter Notebook
- Git
- NumPy and Pandas

## Setup (Windows PowerShell)

1. Open PowerShell in this project folder.
2. Create a virtual environment:

   ```powershell
   py -m venv .venv
   ```

3. Activate it:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

4. Install the packages:

   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

5. Start Jupyter:

   ```powershell
   jupyter lab
   ```

6. Open `starter_notebook.ipynb` and run all cells.

## Git commands

Run these commands in the project folder after installing Git:

```bash
git init
git add .
git commit -m "Add Week 1 setup starter notebook"
```

Create an empty repository on GitHub, then connect it (replace the URL with your own repository URL):

```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## What to submit
Submit the GitHub repository URL if the task page accepts links. If it requires a ZIP upload, compress this project folder into one ZIP file.
