Tymczasowy mock do czasu uruchomienia monitorów Filipa:<br>
http://hibron.usermd.net:5000/gateway<br>
<br>
Lista monitorów:<br>
http://hibron.usermd.net:5000/gateway/monitors/<br>
api tak jak api gateway, czyli np.:<br>
http://hibron.usermd.net:5000/gateway/monitors/te/resources/komp_za_sciana<br>
http://hibron.usermd.net:5000/gateway/monitors/te/resources/komp_za_sciana/metrics/temp/measurements<br>
<br>
Pomiary i filtrowanie:<br>
http://hibron.usermd.net:5000/gateway/metrics<br>
api tak jak podane tutaj : https://github.com/random-development/resources-monitoring-system/wiki/Specyfikacja-API-Gateway#get-metrics<br>
<br>
Przykłady:<br>
-Wszystkie metryki:<br>
http://hibron.usermd.net:5000/gateway/metrics<br>
<br>
-Filtr na monitor "te":<br>
http://hibron.usermd.net:5000/gateway/metrics?resources=te<br>
-Filtr na monitor "tet":<br>
http://hibron.usermd.net:5000/gateway/metrics?resources=tet<br>
-Filtr na jeden resource z danego monitora:<br>
http://hibron.usermd.net:5000/gateway/metrics?resources=te:komp_pod_biurkiem<br>
-Filtr na dwa resource z danego monitora:<br>
http://hibron.usermd.net:5000/gateway/metrics?resources=te:komp_pod_biurkiem:komp_za_sciana<br>
-Filtry from i to, nie działają bo nie ma podłączonego prawdziwego monitora, ale można wpisywać w requeście:<br>
http://hibron.usermd.net:5000/gateway/metrics?resources=te:komp_pod_biurkiem:komp_za_sciana&from=1&to=5<br>
-Filtr na nazwe resource (sciana zawiera sie w nazwie resource komp_za_sciana):<br>
http://hibron.usermd.net:5000/gateway/metrics?resources=te:komp_pod_biurkiem:komp_za_sciana&from=1&to=5&resourceName=sciana<br>
-Filtr na nazwe pomiaru (type):<br>
http://hibron.usermd.net:5000/gateway/metrics?resources=te:komp_pod_biurkiem:komp_za_sciana&from=1&to=5&type=cpu<br>
<br>
Żaden z parametrów żądania nie jest obowiązkowy<br>
