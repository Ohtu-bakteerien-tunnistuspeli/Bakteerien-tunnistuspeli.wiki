# Implementation
Language library is made into [lib](https://github.com/Ohtu-bakteerien-tunnistuspeli/Bakteerien-tunnistuspeli/tree/master/lib) directory where there are two .json files that contain translations. 

Jsons contain translations in ```identifier: "translation"``` form where translation can be modified freely but identifier should not be changed. Most of the translations are presented as raw text but those containing tags like \<p>\</p>, \<span>\</span>, \<h1>\</h1>, etc. are shown as html. Altought they are shown as html, script tags cannot be used for safety. Validation also contains numbers, which should not be changed to text. Note that line breaks cannot be used in json, so everything has to be on same line, though html is still shown as it should, some tags making line breaks.

Language library is taken into use by running command ```npm run library``` in backend or frontend directory, which then copies lib directory to both of these directories. Thus changes should be made into jsons in lib directory outside frontend and backend directories and then run the command.


## [library.json](https://github.com/Ohtu-bakteerien-tunnistuspeli/Bakteerien-tunnistuspeli/blob/master/lib/library.json)
Library contains most of the translations and it is divided into two parts:

### Backend
Backend contains translations to texts, mostly error messages, sent from server. It is divided into six parts: bacterium, case, game, testCase, security and user, each of which contains texts related to the subject. 

Under security one might find untranslated text "token missing or invalid". This is left as is because it is never shown to normal user unless server reboots while user is logged in.

### Frontend
Frontend contains translations to texts shown to user. It is divided into 15 parts all of which contain translations related to one page or component. These parts are also divided into smaller parts that are either smaller components that are part of the page or the component, or reducers, which are used for state handling.

Frontend also contains translation to routes that are shown in browser's address bar. This could also be put into backend or into part of its own because it is also used in backend.


## [validation.json](https://github.com/Ohtu-bakteerien-tunnistuspeli/Bakteerien-tunnistuspeli/blob/master/lib/validation.json)
Validation contains rules for validation and translations for validation error messages. These are used in both backend and frontend and the messages can be changed freely, but modifying the rules might cause errors, if there is something stored into the database already.

Validation contains four parts: bacterium, case, testCase and user, which are stored into database and validated. These parts are divided into properties, which contain validation rules and messages related to the property. 