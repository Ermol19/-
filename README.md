# Динамическая балансировка нагрузки с использованием ИИ
Разработка и настройка Nginx под динамическое правило с использованием ИИ.

Шаг 1. Установка и базовая настройка Nginx:
```
sudo apt update
sudo apt install nginx
```

Настройте upstream в Nginx: Откройте конфигурационный файл Nginx (например, /etc/nginx/nginx.conf или /etc/nginx/sites-available/default) и добавьте блок upstream:
```
http {
upstream backend
{server 192.168.24.59;
server 192.168.24.61;}
server
{listen 80;location /
{proxy_pass http://backend;}
}
}
```

Перезапуск системы Nginx:
```
sudo systemctl restart nginx
```

Шаг 2. Сбор метрик с серверов:

Установка Node Exporter: Node Exporter собирает метрики с серверов (CPU, память, сеть и т.д.).

Установка его на каждый сервер:

```

sudo apt install prometheus-node-exporter

```

Установка Prometheus: Prometheus будет собирать метрики от Node Exporter. Установка его на один из серверов:

```

sudo apt install prometheus

```

Настрока Prometheus: в конфигурационных файлах Prometheus (/etc/prometheus/prometheus.yml) добавляем job для сбора метрик:

```

scrape_configs:

- job_name: 'node'

static_configs:

- targets: ['192.168.24.59:9100', '192.168.24.61:9100']

```

Перезапуск утилиты Prometheus:

```

sudo systemctl restart prometheus

```

Шаг 3. Настройка DeepSeek для анализа метрик: производим установку DeepSeek на сервер, где будет выполняться анализ метрик. Обычно это требует установки Python и необходимых библиотек:

```

sudo apt install python3 python3-pip

pip install deepseek

```

Прописываем скрипт для анализа метрик: Создание Python-скрипта, который будет анализировать метрики и принимать решения о балансировке нагрузки.

Пример скрипта (deepseek_balance):

```

import requests

import time

import subprocess


PROMETHEUS_URL = 'http://localhost:9090/api/v1/query'

NGINX_CONF_PATH = '/etc/nginx/nginx.conf'


def get_metrics():

query = 'rate(node_cpu_seconds_total{mode="idle"}[1m])'

response = requests.get(PROMETHEUS_URL, params={'query': query})

return response.json()


def update_nginx_config(servers):

with open(NGINX_CONF_PATH, 'r') as file:

config = file.read()


# Обновляем upstream в конфигурации

new_upstream = 'upstream backend {\n'

for server, weight in servers.items():

new_upstream += f' server {server} weight={weight};\n'

new_upstream += '}'


# Заменяем старый upstream на новый

config = config.split('upstream backend {')[0] + new_upstream + config.split('}')[2]


# Записываем обновлённую конфигурацию

with open(NGINX_CONF_PATH, 'w') as file:

file.write(config)


# Перезагружаем Nginx

subprocess.run(['sudo', 'systemctl', 'reload', 'nginx'])


def main():

while True:

metrics = get_metrics()

servers = {}


for metric in metrics['data']['result']:

server = metric['metric']['instance'].replace(':9100', '')

idle_cpu = float(metric['value'][1])


# Определяем вес сервера на основе загрузки CPU

if idle_cpu < 10: # Если загрузка CPU больше 90%

servers[server] = 1

else:

servers[server] = 2


update_nginx_config(servers)

time.sleep(60) # Проверяем метрики каждую минуту


if __name__ == '__main__':

main()


```

Запуск скрипта:

```

python3 deepseek_balance


```

Шаг 4. Тестирование и мониторинг:

Проверка работы скрипта: убедитесь, что скрипт корректно собирает метрики и обновляет конфигурацию Nginx.

Проведение нагрузочного тестирование: используйте инструмент, такой как Siege, чтобы проверить, как система справляется с нагрузкой. Siege — это инструмент нагрузочного тестирования для веб-серверов, разработанный для оценки производительности сервера под нагрузкой. Он предназначен для тестирования стабильности сервера, а также для выявления проблем с производительностью при обработке веб-трафика. Для использования инструмента нужно выполнить установку на своей системе:

```

sudo apt-get install siege

```

Пример запуска нагрузочного теста:

```
siege -c 50 -t 1M http://192.168.24.60
```

Где:

- -c 50 — количество одновременных пользователей (сессий),

- -t 1M — общая длительность теста (1 минута),

- http://192.168.24.60 — URL балансировщика нагрузки, который подвергается тестированию
