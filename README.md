# LifeDays — локальний Docker

На Ubuntu Server 24.04 LTS з NAT та Host-only (наприклад 192.168.1.115):

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker version
```

У каталозі з Dockerfile:

```bash
sudo docker build -t lifedays:1.0 .
sudo docker run -d --name lifedays -p 192.168.1.115:8080:8000 lifedays:1.0
curl http://192.168.1.115:8080/health
sudo docker ps
sudo docker logs lifedays
```

Замініть IP на фактичну адресу Host-only (`ip -br a`). Відкрийте http://192.168.1.115:8080 у браузері фізичного комп'ютера. Для доступу лише з самої ВМ використайте `-p 127.0.0.1:8080:8000`.

```bash
sudo docker stop lifedays
sudo docker start lifedays
sudo docker rm -f lifedays
```

Для нової версії змініть VERSION та HTML, створіть образ із тегом 1.1 і запустіть новий контейнер після видалення старого. Jenkins, Nginx, GitHub та Docker Compose не потрібні. Дата народження передається POST, не зберігається; HTTP призначений лише для ізольованого навчального стенда.


Звіт у "Практична робота Docker Заря М.С. 643П.docx"
