# 1. 安装软件
* Miniconda
* 安装[Visual Studio compiler]. 

# 2. Python环境

* `conda create --name orange-dev`

* `activate orange-dev`

* `pip install PyQt5`

# 3. Orange3  
* `git clone https://github.com/huhongjun/orange3.git`
* `cd orange3`
* `pip install -r requirements-core.txt  # For Orange Python library`
* `pip install -r requirements-gui.txt   # For Orange GUI`
* `pip install -r requirements-sql.txt   # To use SQL support`
* `pip install -r requirements-opt.txt   # Optional dependencies, may fail`
* `python setup.py build_ext -i --compiler=msvc install`
* `pip install -e .`

# 4. 启动Orange图形化界面
* `python -m Orange.canvas -l4 --help`
