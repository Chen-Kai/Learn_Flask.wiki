建立環境
conda create -n python38 python=3.8

安裝
pip install -r requirements.txt

指令
切資料夾
conda activate python38
set FLASK_APP=run.py
flask run --host=0.0.0.0 --port=5000