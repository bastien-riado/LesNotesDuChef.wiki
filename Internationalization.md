# Welcome to the _LesNotesDuChef_ internationalization guide!
## You'll find here how to use multi-language feature and what you need to do when you have a task that include any text in the application.


***
We are using the package i18next for the translation in our application. You can find the documentation here : https://react.i18next.com/
Everything is already setup, you'll just need to follow the process.

***
To introduce a new piece of text in the application, this is pretty simple :
* declare a const { t } = useTranslation(); from 'react-i18next'
* write t('Key1.Key2.Key3...') that is the string value of the json file 
* if you need to add a new string value, create a new key in the JSON file (keep a coherence in the JSON tree) and write the string to display
* dont forget to add a 'TODO' on the new value to help translator find where they have to translate

***
The JSON files are located in the 'src/assets/locales' path.
You have to replace the `lang` with actual language like 'fr' or 'en' for example. 