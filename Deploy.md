## Tips
### EC2 Settings
```
// install virtualenv
sudo apt-get update
sudo apt install python3-pip
sudo pip3 install virtualenv
sudo apt install python3.7
sudo apt-get install python3.7-dev
sudo apt-get install python-dev libmysqlclient-dev
sudo apt-get install libpq-dev
// Install React
sudo apt-get install npm
sudo npm cache clean -f
sudo npm install -g n
sudo n stable # updating nodejs to newer version
sudo apt-get install npm
sudo npm install -g yarn
sudo chown -R $USER:$GROUP ~/.npm
sudo chown -R $USER:$GROUP ~/.config
sudo npm install -g create-react-app
```
- virtualenv install
`python manage.py check --deploy`
- settings.py
`DEBUG`, `ALLOWED_HOSTS`

### ssh
```bash
chmod 400 /Users/jinsun/Desktop/adoor2020.pem 
ssh -i /Users/jinsun/Desktop/adoor2020.pem ubuntu@ec2-54-237-96-51.compute-1.amazonaws.com
```

### uwsgi
`wsgi.py` env 세팅
```
pip install uwsgi
```
```
uwsgi --http :8000 -H /home/ubuntu/adoor_env --wsgi-file /home/ubuntu/swpp2020-team8/backend/adoorback/adoorback/wsgi.py
```

uwsgi.ini
```
[uwsgi]
chdir = /home/ubuntu/swpp2020-team8/backend/adoorback/
module = adoorback.wsgi:application
home = /home/ubuntu/adoor_env
socket = 127.0.0.1:8000
master = true
vacuum = true
pidfile = /tmp/adoorback.pid
logto = /tmp/uwsgi.log                      
```

- uwsgi.service
```
[Unit]
Description=uWSGI Emperor service
After=syslog.target

[Service]
# ExecStart: uwsgi가 설치된 절대경로와 옵션으로 입력할 ini 파일의 절대경로에 주의하며 적자.
ExecStart=/home/ubuntu/adoor_env/bin/uwsgi --ini /home/ubuntu/swpp2020-team8/backend/adoorback/.config/uwsgi.ini

Restart=always
KillSignal=SIGQUIT
Type=notify
StandardError=syslog
NotifyAccess=all

[Install]
WantedBy=multi-user.target
```
- 서비스 파일 복사 및 시스템 재시작 시 자동으로 백그라운드에서 실행되도록 [참고](https://lhy.kr/ec2-ubuntu-deploy)
```
sudo cp -f /home/ubuntu/swpp2020-team8/backend/adoorback/.config/uwsgi.service /etc/systemd/system/uwsgi.service
sudo systemctl daemon-reload
sudo systemctl enable uwsgi
```
- log
`/tmp/uwsgi.log`

- /etc/nginx/sites-available/default.conf
```
server {
  listen 80;

  location / {
    root /home/ubuntu/swpp2020-team8/frontend/build;
    index index.html index.htm;
    try_files $uri $uri/ /index.html;
  }
  location /api {
    proxy_pass http://localhost:8000/api;
  }
}

server {
  listen 80;

  location = /favicon.ico { access_log off; log_not_found off; }
  location /static/ {
    root /home/ubuntu/swpp2020-team8/backend/adoorback;
  }

  location / {
    uwsgi_pass 127.0.0.1:8000;
    include uwsgi_params;
  }
}
```

`sudo rm /etc/nginx/sites-enabled/default.conf`

`sudo ln -s /etc/nginx/sites-available/default.conf /etc/nginx/sites-enabled/default.conf`

`sudo nginx -t`

`sudo systemctl restart uwsgi nginx`
`systemctl status nginx.service`

### nginx
```
sudo apt install nginx
npm run build --prod
```
`/etc/nginx/sites-available/frontend.conf`

### npm permission
```
sudo chown -R $USER:$GROUP ~/.npm
sudo chown -R $USER:$GROUP ~/.config
```
### https
```
/etc/letsencrypt/live/adoor.world/fullchain.pem
/etc/letsencrypt/live/adoor.world/privkey.pem
```

`default.conf`
```
server {
  server_name adoor.world
  listen 80;
  location / {
    return 301 https://$server_name$request_uri;
  }
}

server {
  server_name adoor.world
  listen 443 ssl http2;
  ssl on;
  ssl_certificate /etc/letsencrypt/live/adoor.world/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/adoor.world/privkey.pem;

  location / {
    root /home/ubuntu/swpp2020-team8/frontend/build;
    index index.html index.htm;
    try_files $uri $uri/ /index.html;
  }
  location /api {
    proxy_pass http://localhost:8000/api;
  }
}

server {
  listen 80;

  location = /favicon.ico { access_log off; log_not_found off; }
  location /static/ {
    root /home/ubuntu/swpp2020-team8/backend/adoorback;
  }

  location / {
    uwsgi_pass 127.0.0.1:8000;
    include uwsgi_params;
  }
}

```

```
sudo ln -s /etc/nginx/sites-available/frontend.conf /etc/nginx/sites-enabled/frontend.conf
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

### Docker
[How to Deploy Django REST Framework and React-Redux application with Docker](https://medium.com/swlh/how-to-deploy-django-rest-framework-and-react-redux-application-with-docker-fa902a611abf)
- backend/Dockerfile
- frontend/Dockerfile
- webserver/nginx-proxy.conf
- docker-compose.yml
- `sudo docker-compose up`

### django sercret key
[django secret key](https://wayhome25.github.io/django/2017/07/11/django-settings-secret-key/)


### Deploying Django 
[Deploying Django + Python 3 + PostgreSQL to AWS Elastic Beanstalk](https://realpython.com/deploying-a-django-app-and-postgresql-to-aws-elastic-beanstalk/)
## References
### Deploy 
- [3 ways to deploy a Django backend with a React Frontend](https://mattsegal.dev/django-spa-infrastructure.html)
- [[stackoverflow] ecommendation on deploying a heavy Django + React.js web-application](https://stackoverflow.com/questions/59440789/recommendation-on-deploying-a-heavy-django-react-js-web-application)

### Doker
- [Django REST Framework와 React-Redux application을 Docker로 배포하는 방법](https://velog.io/@asap0208/Django-REST-Framework%EC%99%80-React-Redux-application%EC%9D%84-Docker%EB%A1%9C-%EB%B0%B0%ED%8F%AC%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95#dockerize-and-deploy)
- [How to Deploy Django REST Framework and React-Redux application with Docker](https://medium.com/swlh/how-to-deploy-django-rest-framework-and-react-redux-application-with-docker-fa902a611abf)

### Django Deploy(uWSGI + NGINX)
- [EC2에서 Nginx + uWSGI로 python3로 작성한 django project 배포하기](https://blog.myungseokang.dev/posts/use-python3-django-uwsgi-nginx/)
- [AWS EC2 (Ubuntu)에 Nginx와 uWSGI를 사용하여 Django 배포](https://lhy.kr/ec2-ubuntu-deploy)
- [EC2 인스턴스 세팅과 Nginx + uWSGI로 Django 앱 배포하기 (2/2)](https://rainsound-k.github.io/deploy/2018/05/02/instance-setting-and-django-deploy-part2.html)


### PostgreSQL
- [[Deploy] Django 프로젝트 배포하기 - 5. RDS](https://nachwon.github.io/django-deploy-5-rds/)
- [Creating a PostgreSQL DB instance and connecting to a database on a PostgreSQL DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.PostgreSQL.html)

### django-cors
- [[Github] django-cors-headers](https://github.com/adamchainz/django-cors-headers)
- [Django settings related to CORS SESSION/COOKIE](https://docs.djangoproject.com/en/dev/ref/settings/#settings)

### HTTPS
- [[Google Documentation] Secure your site with HTTPS](https://developers.google.com/search/docs/advanced/security/https)
- [[nginx] nginx를 활용해 AWS EC2에 https 적용하기 (무료 SSL 인증서 발급)](https://velog.io/@teveloper/nginx-nginx%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%B4-AWS-EC2%EC%97%90-https-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0-%EB%AC%B4%EB%A3%8C-SSL-%EC%9D%B8%EC%A6%9D%EC%84%9C-%EB%B0%9C%EA%B8%89)