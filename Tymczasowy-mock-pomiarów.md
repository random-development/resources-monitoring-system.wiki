Tymczasowy mock do czasu uruchomienia monitorów Filipa:
http://hibron.usermd.net:5000/gateway

Lista monitorów:
http://hibron.usermd.net:5000/gateway/monitors/
api tak jak api gateway, czyli np.:
http://hibron.usermd.net:5000/gateway/monitors/te/resources/komp_za_sciana
http://hibron.usermd.net:5000/gateway/monitors/te/resources/komp_za_sciana/metrics/temp/measurements

Pomiary i filtrowanie:
http://hibron.usermd.net:5000/gateway/metrics
api tak jak podane tutaj : https://github.com/random-development/resources-monitoring-system/wiki/Specyfikacja-API-Gateway#get-metrics

Przykłady:
-Wszystkie metryki:
http://hibron.usermd.net:5000/gateway/metrics

-Filtr na monitor "te":
http://hibron.usermd.net:5000/gateway/metrics?resources=te
-Filtr na monitor "tet":
http://hibron.usermd.net:5000/gateway/metrics?resources=tet
-Filtr na jeden resource z danego monitora:
http://hibron.usermd.net:5000/gateway/metrics?resources=te:komp_pod_biurkiem
-Filtr na dwa resource z danego monitora:
http://hibron.usermd.net:5000/gateway/metrics?resources=te:komp_pod_biurkiem:komp_za_sciana
-Filtry from i to, nie działają bo nie ma podłączonego prawdziwego monitora, ale można wpisywać w requeście:
http://hibron.usermd.net:5000/gateway/metrics?resources=te:komp_pod_biurkiem:komp_za_sciana&from=1&to=5
-Filtr na nazwe resource (sciana zawiera sie w nazwie resource komp_za_sciana):
http://hibron.usermd.net:5000/gateway/metrics?resources=te:komp_pod_biurkiem:komp_za_sciana&from=1&to=5&resourceName=sciana
-Filtr na nazwe pomiaru (type):
http://hibron.usermd.net:5000/gateway/metrics?resources=te:komp_pod_biurkiem:komp_za_sciana&from=1&to=5&type=cpu

Żaden z parametrów żądania nie jest obowiązkowy
