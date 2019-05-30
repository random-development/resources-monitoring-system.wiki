Serwer autentykacyjny został uruchomiony pod adresem:
http://hibron.usermd.net:7000

Instrukcja autentykacji dla klienta automatycznego:

Należy pobrać token autoryzacyjny, metodą POST:

`http://automatic-client:noonewilleverguess3@hibron.usermd.net:7000/oauth/token?grant_type=password&username=enduser&password=password`

Gdzie:
* automatic-client to login klienta automarycznego
* noonewilleverguess3 to hasło klienta automatycznego
* enduser to login autoryzacyjny użytkownika
* password=password to hasło autoryzacyjne użytkownika

Otrzymujemy odpowiedź:
`{`
    `"access_token": "c13f4ac6-d15d-4ab9-a790-a62e862b112e",`
    `"token_type": "bearer",`
    `"expires_in": 43126,`
    `"scope": "resource:read"`
`}`

Gdzie access_token to token, np. c13f4ac6-d15d-4ab9-a790-a62e862b112e
Używamy go w komunikacji z gatewayem.

Gateway wymagający autoryzacji został uruchomiony pod adresem:
http://hibron.usermd.net:5000/gateway-with-auth

Czyli np. pobierając listę monitorów pod adresem http://hibron.usermd.net:5000/gateway-with-auth/monitors/ trzeba się zautoryzować.
Aby to zrobić, to przy komunikacji z gatewayem, przy każdym żądaniu należy dołączyć nagłówek w którym prześlemy token. Można to zrobić na dwa sposoby:
1. Dodanie nagłówka jako Form-Encoded Body Parameter, np.:
`Authorization: Bearer c13f4ac6-d15d-4ab9-a790-a62e862b112e`
2. Dodanie w URI parametru access_token, np.:
`http://hibron.usermd.net:5000/gateway-with-auth/monitors?access_token=c13f4ac6-d15d-4ab9-a790-a62e862b112e`