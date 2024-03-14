# Welcome to the _LesNotesDuChef_ internationalization guide!
## You'll find here how to use multi-language feature and what you need to do when you have a task that include any text in the application.


***
We are using the i18next package for translations in our application. You can find the documentation here: https://react.i18next.com/. Everything is already set up; you just need to follow the process.

***
To introduce a new piece of text into the application, the process is quite straightforward:

* Declare a constant { t } = useTranslation(); from 'react-i18next'.
* Write t('Key1.Key2.Key3...') to use the string value from the JSON file.
* If you need to add a new string value, create a new key in the JSON file (maintain coherence in the JSON structure) and write the string you want to display.
* Don't forget to add a 'TODO' comment to the new value to help translators identify where they need to translate.

***
The JSON files are located in the 'src/assets/locales' directory. You need to replace 'lang' with the actual language code, such as 'fr' or 'en', for example.