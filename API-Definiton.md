# Kdecole/Skolengo Mobile API Definition

## Required HTTP headers

> X-Kdecole-Auth

Auth token given at login

> X-Kdecole-Vers

The version of the app. Requests will be denied if the version is outdated. Current version as of this writing: 3.5.2

> X-Kdecole-Date

Date of the last request. In number of milliseconds (?) since Unix epoch

## Optional (?) HTTP headers

> X-Kdecole-Expire

Expiry date of the response.

> X-Kdecole-Url

"Target URL in storage"

> X-Kdecole-CP

Pin code

> X-Kdecole-CP-Time

Time until the pin code expires

## Auth

> GET /desactivation

Log off

> GET /activation/:login/:key

key is the mobile auth key generated in the settings.

> GET /starting

Notification that the mobile app started. Doesn't seem to be required. What is this actually useful for?

## Messages

> GET /messagerie/boiteReception/:index

index, optional, the email index to get new emails from.

> GET /messagerie/communiaction/:id

id: discussion id

> GET /messagerie/communication/lu/:id

mark discussion as read

> GET /messagerie/info

Various info

> PUT /messagerie/communication/nouvelleParticipation/:id

id: discussion id
Answer a message
TODO

> PUT /messagerie/communication/signaler/:id

id: discussion id
Report a message

> DELETE /messagerie/communication/supprimer/:id

id: discussion id
Delete a message

## Student administration

> PUT /gestionAppels/idetablissement/:etab/valider

id: establishment id
TODO

> GET /gestionAppels/idetablissement/:etab

id: establishment id
TODO

> GET /consulterAbsences/ideleve/:id

id: student id
Missed classes

> GET /consulterAbsences/idetablissement/:id

id: establishment id
Missed classes

## Grades

> GET /consulterNotes/ideleve/:id

id: student id
Grades

> GET /consulterNotes/idetablissement/:id

id: establishment id
Grades

> GET /consulterReleves/ideleve/:id

id: student id
Report cards

> GET /consulterReleves/idetablissement/:id

id: establishment id
Report cards
