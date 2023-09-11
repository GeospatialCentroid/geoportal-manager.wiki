#### Adding translation Text
Copy the existing translation file /static/i18n/en.json
Give it a new name, e.g fr.json
Replace all the text values for the language you are translating to.
Save the file and in the terminal run the command below to have the file placing in the mirror
'static' folder so that it's accessible from the browser
```python manage.py collectstatic```

The JSON used in the /static/i18n/en.json file is very strict, so be careful to follow the same structure when creating your own translation files.

**Note:** At present, the language file selected for use in the public interface is driven by the user's browser settings and captured in the Javascript with either ```window.navigator.userLanguage || window.navigator.language```

It would be great to have a dropdown allow users to select the appropriate translation file. A ticket has been created for this [#17](../issues/17)