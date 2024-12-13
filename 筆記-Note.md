建立環境<br>
conda create -n python38 python=3.8<br>

安裝<br>
pip install -r requirements.txt<br>

指令<br>
切資料夾<br>
conda activate python38<br>
set FLASK_APP=run.py<br>
flask run --host=0.0.0.0 --port=5000<br>