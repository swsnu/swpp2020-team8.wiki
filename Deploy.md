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
uwsgi --http :8000 -H /home/ubuntu/swpp2020-team8/backend/adoorback/swpp-env --wsgi-file /home/ubuntu/swpp2020-team8/backend/adoorback/adoorback/wsgi.py
```

### nginx
```
sudo apt install nginx
npm run build --prod
```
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