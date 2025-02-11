# 1. How to start: Instalation and drivers 


## 1.1. Instalation

Go to the folder were your project is and create a virtualenv running the following command:
```
python3 -m venv .venv
```

Activate the virtualenv:
```
source .venv/bin/activate
```

Then execute the following command to install selenium:
```
pip install selenium
```

## 1.2. Drivers:

Install selenium manager:

```
pip install webdriver-manager
```

# 2. How to create first file

Create a python file, for example: example.py.

In this file import this:
```
from selenium import webdriver
from selenium.webdriver.chrome.service import Service as ChromeService
from webdriver_manager.chrome import ChromeDriverManager
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.common.by import By
```
You then create a new chrome instance by adding this:
```
driver = webdriver.Chrome(service=ChromeService(ChromeDriverManager().install()))
```

After that include all the methods and assertions you need.

Execute your test in the console like this:
```
python example.py
```

# 3. Frameworks
## 3.1. Unittests
If you use Python's unittest module as framework to write test cases then you need to import:
```
import unittest
from selenium import webdriver
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.common.by import By
```


## 3.2. Pytest
