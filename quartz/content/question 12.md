What was the first brute force password used?
 Помним из логов, что ip который брутфорсал сайт - 23.22.63.114, поэтому делаем такой запрос:
index=botsv1 sourcetype="stream:http" c_ip=23.22.63.114 *batman* http_method="POST" | sort _time_
далее смотрим 1 запрос:
![[Pasted image 20261124224805.png]]

Ответ: 12345678
[[1st case]]