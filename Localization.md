Localization is an awesome way to share your challenges with people around the globe. There are several ways to include localization:

## Included With the Challenge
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
         "English": "Localization Example",
         "Français": "Exemple de localisation"
       },
      "localizationDescription": {
         "English": "An example made to show how localization works",
         "Français": "Un exemple fait pour montrer comment fonctionne la localisation"
       }
    }
  ]
}
```
As Peglin uses English as a fallback language, it is the only required language. Accepted languages are as follows:  
* English  
* Français  
* Español  
* Deutsch  
* Nederlands  
* Italiano  
* Português do Brasil  
* Русский  
* 简体中文  
* 繁体中文  
* 日本語  
* 한국어  
* Svenska  
* Polski  
* Türkçe  

## Included With Online Source
**!WARNING! This feature is currently not available and will be in the next update**

The great thing about using an online source is you can update localization without having to redistribute the files. As of the current version of the mod, only sites that export in a .tsv format can be used. In this example, we are going to use Google Sheets

#### Google Sheets Example
[Google Sheets Template](https://docs.google.com/spreadsheets/d/1dJJzmkFfgm5CYej99c1lN8vqS04ncJQ1o23TSVcA6R4/edit?usp=sharing)

Using the template provided, the most important thing to note is that the order of the languages in predefined by Peglin. This means if you switch a column with another one, you will be providing the translation to the wrong language.

![image](https://user-images.githubusercontent.com/47389474/186045858-f9c71872-b6a9-4bae-8d26-1133dca01f15.png)

The first column, `Keys` lets Peglin know where your translation is going. For a challenge, you are using two keys: `Challenges/YOUR-CHALLENGE-ID_name` and `Challenges/YOUR-CHALLENGE-ID_desc`

For example, if your challenge id was "example" your two keys would be "Challenges/example_name" and "Challenges/example_desc".
The only language required to be filled in is English, as Peglin uses that as a fallback language.

After you have your spreadsheet ready, we have to publish it so it's available for the mod to grab the .tsv.
1. Go to File -> Share -> Publish to web
2. Change "entire document" to the spreadsheet tab with your localization
3. Change "Web page" to "Tab-separated values"
4. Click publish and copy the link

![image](https://user-images.githubusercontent.com/47389474/186046664-e4ce5eb8-b85b-42be-a551-7e2be74ee06b.png)

## Adding an online source to your challenge
The first thing we want to do is let the challenge know that it's using an external source.
```json
{
  "challenges": [
    {
      "id": "localizationExample",
      "name": "Localization Example",
      "description": "An example made to show how localization works",
      "author": "Ruiner",
      "useExternalLocalization": true
    }
  ]
}
```

Now we are going to add a new json object. This object will be included in the source object, and will have the key `localization`.
The two properties we are going to add are `source` and `sourceID`
```json
{
  "challenges": [
    {
      "id": "localizationExample",
      "name": "Localization Example",
      "description": "An example made to show how localization works",
      "author": "Ruiner",
      "useExternalLocalization": true
    }
  ],
  "localization": {
    "source": "https://docs.google.com/spreadsheets/d/e/2PACX-1vRjV8KKRzKz3nmzxuxpAwSTpd4HUPZvDSgopG-pbbGu-4T_xF2erhLUuoDcFUteXckqxPiTn4_9FOxs/pub?gid=1410350919&single=true&output=tsv",
    "sourceID": "localizationExample"
  }
}
```

Localization is done outside the challenge as we want to limit the amount of online sources needed for the user to connect to when launching the Peglin. The sourceID is used to save a copy of the localization to a local file, so that the user doesn't need to be online to get the translations (they will need to be online for their first launch or if you update your localization). 