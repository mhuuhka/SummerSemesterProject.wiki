# Pythonin asennus
https://tutorial.djangogirls.org/en/python_installation/

# Gitin asennus
https://tutorial.djangogirls.org/en/deploy/
# Djangon asennus

**tarkista että olet pythonin polulla, jos tuloste tuottaa jotain muuta kuin alempana mainittu tuloste, olet väärällä polulla**

   `python --version`

**tulosteen pitäisi näyttää kutakuinkin tältä:**

   `python 3.5.1`

**Sitten vaan ajaa seuraavat komennot:**

_luo ja navigoi kansioon_

   `mkdir SummerSemesterProject`

   `cd SummerSemesterProject`


_Luo virtuaaliympäristö djangolle_

   `python -m venv myvenv`

   `myvenv\Scripts\activate`


_Päivittää pip package managerin ja lataa django koneelle_

   `pip install --upgrade pip`

   `pip install django~=1.10.0`


_Alustaa kansion gitin repositorio kansioksi ja lataa djangon asennukset githubista_

Avaa koneeltasi git bash komentorivi, ja navigoi SummerSemesterProject kansiion ja suorita seuraavat käskyt

   `git init`

   `git clone https://github.com/mhuuhka/SummerSemesterProject.git`


## Ohjelman lokaali ajo

   `Navigoi kansiion jossa on tiedosto nimeltään manage.py`

Luo tietokanta komennolla 

   `python manage.py migrate`

Aloita palvelin käskyllä

   `python manage.py runserver`

_ja pääset katsomaan sivuja navigoimalla_

   'localhost:8000 tai 127.0.0.1:8000'