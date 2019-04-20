# API Gateway

## GET `/metrics`
query parameters:
resources - lista resource'ów. Separatorem pomiędzy kolejnymi resource'ami jest przecinek, a pomiędzy monitorem, a resourcem jest dwukropek. Jeśli ktoś chce pobrać wszystkie resource'y z danego monitora, to po przecinku podajemy monitor bez dwukropka
from, to - timestampy
resourceName - fragment nazwy
type - typ measure

Przykład
`/metrics?resources=monitor1:resource1,monitor1:resource2,monitor2,monitor3:resource1&from=12345678&to=12345890&resourceName=zeus&type=cpu`