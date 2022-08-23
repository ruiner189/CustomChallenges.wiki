Localization is an awesome way to share your challenges with people around the globe. There are several ways to include localization:

### Included With the Challenge
You can include different languages inside the challenge by adding a `localizationName` json object and a `localizationDescription` json object.

```json
{
  "challenges": [
    {
      "id": "localizationExample",
      "name": "Localization Example",
      "description": "An example made to show how localization works",
      "author": "Ruiner",
      "localizationName": {
         "English": "Localization Example"
         "Français": "Exemple de localisation"
       },
      "localizationDescription": {
         "English": "An example made to show how localization works"
         "Français": "Un exemple fait pour montrer comment fonctionne la localisation"
       }
    }
  ]
}
```
As Peglin uses English as a fallback language, it is the only required language. Accepted languages are as follows:
English
Français
Español
Deutsch
Nederlands
Italiano
Português do Brasil
Русский