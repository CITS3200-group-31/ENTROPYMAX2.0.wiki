```shell
conda create entro python=3.11
conda activate entro
pip install -r requirements.txt
pip install pyinstaller
pyinstaller --noconfirm --onedir --windowed  "frontend\main.py"
```

After waiting for a few minutes, an output folder will appear in the directory where you started pyinstaller. Double-click the executable file inside to run it.