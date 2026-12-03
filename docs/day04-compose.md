# Day 4 - Docker Compose 
 
Goal: run several containers with one command. 
compose.yaml lists the services, ports and volumes. docker compose up -d --build starts everything. docker compose down stops and removes it. 
Services: hello (built from day03-dockerfile, port 8000) and web (nginx, port 8008, my html folder mounted as a volume). 
Result: localhost:8008 showed Hello from Docker Compose, version A. Then docker compose down removed the containers and the network. 
Idea for the project: auth, orders and payments will be separate services in one compose file. restart: always is the simplest self-healing. 
Problems and fixes: forgot cd before the path, folders were not created yet, browser showed a cached nginx page so I did a hard refresh, two commands joined on one line. 
