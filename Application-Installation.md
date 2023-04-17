# Install Main Application at Environment
1. Check the newest application version at [Docker Hub Link](https://hub.docker.com/repository/docker/bnbong/kakao_weather_forecast_chatbot/general).  
2. write command below:   
```
docker pull bnbong/kakao_weather_forecast_chatbot:(tagname)
```
3. build a docker container via pulled image.   

```
docker run -d <optional: --name your_customed_kakao_weather_bot_container_name> bnbong/kakao_weather_forecast_chatbot:(tagname)
```
4. Check and inspect that container successfully build.   
```
docker ps | docker inspect <kakao_weather_app_docker_container_uid_or_customed_name>
```

# Install PostgreSQL & make Database
1. Install PostgreSQL container at Docker hub.   
```
docker pull postgres:<postgresql_version>
```
2. Run PostgreSQL container via image.   
```
docker run -p 5432:5432 --name <your_custom_postgresql_container_name> \
-e POSTGRES_PASSWORD=<your_postgres_root_user_password> \
-e TZ=Asia/Seoul
-v /<your_data_path>/pgdata:/var/lib/postgresql/data \
-d
```
***CAUTION***: PostgreSQL container's port must be 5432!      
3. Access PostgreSQL's container via bash.   
```
docker exec -it <your_custom_postgresql_container_name> /bin/bash
# After successfully accessed container
psql -U postgres
```
4. Make Kakao-weather-bot-app's Database & Owner.   
```
CREATE USER kakaoweatherbotuser PASSWORD 'kakaoweatherbotpassword';
CREATE DATABASE kakaoweatherbotdb OWNER kakaoweatherbotuser;
```
5. Make .env file at app/ to make our ORM recognize DB.   
The .env file should be like:   
```
PG_USER='kakaoweatherbotuser'
PG_PASSWORD='kakaoweatherbotpassword'
PG_HOSTNAME='<your_running_environment's_host>'
PG_PORT='5432'
PG_DBNAME='kakaoweatherbotdb'
```

# After Installation Required Environments
1. Test that our kakao-weather-bot-api successfully throws API:   
```
# At your API Test environment:
[GET] <your_host>:9090/api/v1/

# Success result:
[200] 'this is test api'
```
2. Test Other API's   
Other API is introduced at [Link](https://bnbong.atlassian.net/wiki/spaces/KWB/overview?homepageId=15532033)