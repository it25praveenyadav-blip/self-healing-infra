# Day 3 - Dockerfile and my first image 
 
Goal: understand a Dockerfile and build my own image. 
Flow: Dockerfile is the recipe, docker build makes the image, docker run starts a container. 
FROM python:3.12-slim = base image. WORKDIR /app = working folder. COPY app.py . = copy my file in. EXPOSE 8000 = app port. CMD = command that starts the app. 
Files made: day03-dockerfile folder with app.py and Dockerfile. The image was built through docker compose on Day 4. 
Idea for the project: each microservice is packaged as an image, and a rollback means running an older image tag. 
Problems and fixes: WRITE YOUR OWN HERE 
