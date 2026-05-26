🇵🇱 [Polski](README.pl.md) | 🇬🇧 English

# Environment Setup for MS Windows

## 1. Python Interpreter

1. Open the terminal (cmd.exe).

2.Run the ```python command```. If the interpreter is available (and starts successfully), you can exit it by typing ```exit```. If not, the system will suggest installing a Python package from Microsoft.

3. Installing with default settings does not require administrator privileges. In other words: _you should accept the default prompts during the installation process_.

__Note:__ The installed package provides both the Python interpreter (```python```) and the ```py``` meta-launcher (which allows executing certain operations independently of a specific Python version, e.g., 3.12 vs 3.13).

## 2. Virtual Environment

The interpreter installed as described above does not come with additional libraries. As per best practices, they should be installed inside so-called virtual environments.

An environment can be created, for example, _manually_:

1. Open the terminal in the project directory; e.g. ```cd project_directory```
2. Create the environment: ```python -m venv .venv```
3. Activate it: ```.venv\Scripts\activate.bat```

## 3. VS Code

1. Install VS Code from the [publisher's website](https://code.visualstudio.com/).

![Select version](img/1_instalator.png)

2. Select languate.

![Language selection](img/2_jezyk.png)

3. Install Python extension:
    1. ```CTRL-SHIFT-x```
    2. Python (Python language support...; Microsoft).
    3. __optional:__ install Jupyter extension (by Microsoft).

 ![Extension installation](img/3_pythonext.png)

## 4. Project Setup

1. Open the project folder (e.g., ```cac_python```) and (at least here) trust the author.

![Folder opening](img/4_openfolder.png)

![Folder opening](img/5_openfolder.png)

2. Create (recreate) virtual environment:
    1. ```CTRL-SHIFT-p```
    2. ```Python: Create environment``` (here you may want to include requirements as specified by the file ```requirements.txt```).
    3. You may also install the requirements manually:
       - open terminal in the context of virtual environment: ```CTRL + ` ```;
       - install requirments from the file ```pip install -r requirements.txt```;
       - install requirments _manually_ (e.g., YOLO model library) ```pip install ultralytics```.

![Creating environment](img/6_createenv.png)

![Terminal in virtual environment](img/7_pip.png)