> **Setup For Your local machine.**> 
1. Set your AWS credentials in env.(ACCESS_KEY, SECRET_KEY).
2. sbt run.
3.**To build docker image:**
   sbt docker:publishLocal
4.**To run docker image:**
   docker run --network host deepcortex/baile:0.1.0-SNAPSHOT(url of the image).