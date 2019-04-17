# Backend internationalization (i18n)

## Harcoded Strings
Whenever you use hardcoded strings, use english text and encapsulate it with a translation function.
### Models
```
from django.utils.translation import ugettext_lazy as _

string = _('Your string')
```
### Views
```
from django.utils.translation import ugettext as _

string = _('Your string')
```
### Templates
```
{% trans 'Your string' %}
```

## Translation file
After you finished your changes to the code base, run the following command:
```
django-admin makemessages -a
```
Then, open the file `/backend/cms/locale/de/LC_MESSAGES/django.po` and fill in the german translations:
```
msgid "Your string"
msgstr "Deine Zeichenkette"
```

## Compilation
To make use of the translated backend, compile the django.po file as follows:
```
django-admin compilemessages
```
If you use a virtual python environment, be sure to use the ´--exclude´ parameter or execute this command in the backend or cms directory, otherwise all the translation files in your venv will be compiled, too.
