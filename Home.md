# Index:
- [Introduction](https://github.com/romeorizzi/eduexams/wiki/#introduction)
- [Requirements](https://github.com/romeorizzi/eduexams/wiki/#requirements)
- [Installation](https://github.com/romeorizzi/eduexams/wiki/#installation)


## Introduction
The main idea that guided this project is the automatic and dynamic creation of exercises to be submitted to students to improve and facilitate their knowledge of the subject.
The goal is to transform a classic paper exercise into a spreadsheet, thus increasing the interactivity between the student and the exercise, thus improving the learning of the topics.

## Installation
- Python3 (better) or Python2
- Pip or Pip3
- Anaconda with Jupyter Notebook or only Jupyter Notebook

    ### Package:
    Manual installation packages:

        pip install matplotlib
        pip install numpy
        pip install networkx
        pip install pyyaml
        pip install pandas
        pip install ipysheet

    Automatic installation packages:

        pip install -r requirements.txt

    ### Extensions
    Installation:

        pip install jupyter_contrib_nbextensions && jupyter contrib nbextension install --user

    Extension enable:

        - ipysheet/extension
        - Hide input
        - jupyter-js-widgets/extension
        - Hide input all
        - Initialization cells
        - jupyter-require/extension
        - Nbextensions dashboard tab



## Execution

- Clone this repo: https://github.com/romeorizzi/eduexams.git
- Run Jupyter Notebook
- Go to cloned folder in Jupyter browser
- Click on the .ipynb file in Jupyter