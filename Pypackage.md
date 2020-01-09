Example to use makroses in file and folders names. Template for correct build python package for PyPi. The result package  will be assembled in the folder build/pypackage/package. You need add your functions and classes to %%=PROJ_NAME%%.py, export them in \_\_init\_\_.py, edit console args and call your code in \_\_main\_\_.py. Also you need to add classifiers (in particular the license classifiers) and depends in setup.py. Don't remove build/pypackage/package folder content, in Makefile is changing only %%=PROJ_NAME%% folder. Version 0.1

    pypackage
    ├── build - folder for build scripts and stuff
    │   └── pypackage - pypackage build script and results folder
    │       ├── Makefile - make file with pypackage target
    │       └── package - folder for builded package
    │           ├── MANIFEST.in - manifest of python package for setup.py
    │           ├── %%=PROJ_NAME%% - named folder source code of package
    │           └── setup.py - PyPi setup script
    └── src - source code of program
        ├── %%=PROJ_NAME%%.py - main file with code of program, only function and classes declarations to export
        ├── __init__.py - file with package description and exports list
        └── __main__.py - python entry point for a console application with declaration of command line arguments and calls main code