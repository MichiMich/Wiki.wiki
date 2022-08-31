# virtualenv
creating a virtual environment to be independent from other/local library packages and the code works on every side of the user

## install
```
pipx install virtualenv
```

## usage
setup the virtualenv which is wanted like this (here we setup an environment using python 3.9):
```
C:\Users\YourUserName\AppData\Local\Programs\Python\Python39\python.exe -m venv wantedFolderName
```

## activate the environment on windows
```
.\wantedFolderName\Scripts\activate
```

## Keep track of the environments installations
You should make a requirements.txt file with the installed requirenments, looking like this:
```
fastapi
uvicorn
```
or with versions, or in range
```
fastapi==0.81.0
uvicorn>=0.17.6,<0.17.9
```

we can then install it with:
activate virtualenv
```
.\wantedFolderName\Scripts\activate
```
install requirenments:
```
pip install -r requirements.txt
```

