# Thanks to Rayan Slim for his tutorials

Installation of a prometheus data source and grafana dashboard tool using docker: https://www.youtube.com/watch?v=kAVBNgsrtik

And The creation of the dashboard-indicators: https://youtu.be/Fpw4Rwpb160?si=UK0NR2bgF_i8tmVV

-----

Run containers:
docker compose up

Stop containers:
docker compose stop

Stop and remove all containers and network :
docker compose down
docker compose down -v to remove volumes as well

-----

To access prometheus web app:
http://localhost:9090/ 

To access the metrics:
http://localhost:8000/metrics

To access grafana:
http://localhost:3000