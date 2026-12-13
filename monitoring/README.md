# Мониторинг учебной VM

Стек запускается на Linux с rootful Docker и Docker Compose V2. До запуска проверьте свободное место и доступность портов 3000, 9090, 9100, 18080. Контейнер cAdvisor привилегирован и имеет доступ к Docker API и ресурсам узла: используйте конфигурацию только на выделенном учебном стенде.

```sh
cd monitoring
docker compose config -q
docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
docker compose up -d
docker compose ps
```

Сервисы слушают только loopback VM. С управляющего узла откройте туннель `ssh -N -L 127.0.0.1:9090:127.0.0.1:9090 -L 127.0.0.1:3000:127.0.0.1:3000 user@VM` с актуальными параметрами подключения. При первом входе Grafana смените пароль администратора. Импортируйте dashboard.json, выбрав источник `prometheus-lab`, если дашборда ещё нет.

`docker compose down` останавливает и удаляет контейнеры, но сохраняет именованные тома с историей Prometheus и базой Grafana. `down -v` удалит тома. Пароли, секреты и содержимое томов в репозиторий не добавляются.
