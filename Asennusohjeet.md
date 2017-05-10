# Pythonin asennus
https://tutorial.djangogirls.org/en/python_installation/

# Djangon asennus

tarkista että olet pythonin polulla, jos tuloste tuottaa jotain muuta kuin alempana mainittu tuloste, olet väärällä polulla

    `python --version`

tulosteen pitäisi näyttää kutakuinkin tältä:

    `python 3.5.1`

Sitten vaan ajaa seuraavat komennot:

    `mkdir SummerSemesterProject`

`cd SummerSemesterProject`

    `python -m venv myvenv`

`myvenv\Scripts\activate`

    `pip install --upgrade pip`

    `pip install django~=1.10.0`

    `git init`

    `git clone https://mhuuhka/SummerSemesterProject.git`

## Ohjelman lokaali ajo

    `python manage.py runserver`

ja pääset katsomaan sivuja navigoimalla

    `localhost:8000 tai 127.0.0.1:8000`