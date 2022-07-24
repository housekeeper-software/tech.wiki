# openj9
FROM adoptopenjdk/openjdk8-openj9:alpine-slim  
COPY googleTest.jar /app.jar  
ENTRYPOINT java $JAVA_OPTS -Xshareclasses -Xquickstart -jar /app.jar  