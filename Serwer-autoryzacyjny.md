Po uruchomieniu serwer uwierzytelniający przekierowuje on na stronę /login

Aby się zalogować:
wchodzimy na:

`http://localhost:7000/oauth/authorize?grant_type=authorization_code&response_type=code&client_id=first-client&state=1234`

Włączamy F12 żeby śledzić żądania(zakładka sieć)
Zezwalamy na zgodę i autoryzujemy - użytkownik enduser hasło password

Po pomyślnej autoryzacji przekierowuje nas na stronę:
http://localhost:8081/oauth/login/client-app?code=H8qk3F&state=1234 

Z parametru żądania GET po autoryzacji bierzemy parametr code, np. H8qk3F

robimy komendę:

`curl -X POST first-client:noonewilleverguess@localhost:7000/oauth/token -dcode=H8qk3F -dgrant_type=authorization_code`

W miejsce -dcode= po znaku = wpisujemy parametr code z autoryzacji

Otrzymujemy odpowiedź:
`{"access_token":"2b204894-82f0-4c19-a08a-84668958d511","token_type":"bearer","expires_in":43199,"scope":"resource:read"} `   

access_token to nasz token do autoryzowanie. Sprawdzanie autoryzacji tokenu w serwisie uwierzytelniającym:

`curl -X POST http://localhost:7000/oauth/check_token -d "token=2b204894-82f0-4c19-a08a-84668958d511"`

w miejsce token= po znaku = wpisujemy otrzymany token!

Otrzymujemy odpowiedź:
`{"exp":1558519406,"user_name":"enduser","authorities":["ROLE_USER"],"client_id":"first-client","scope":["resource:read"]}`

Tokenu używamy do autoryzacji np. w gatewayu przesyłając token autoryzujący w nagłówku żądania