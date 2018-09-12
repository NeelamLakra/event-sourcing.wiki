**Setup For Your local machine.**
1. Set your AWS credentials in env.(ACCESS_KEY, SECRET_KEY).
2. sbt run.
**To build docker image:**
3. sbt docker:publishLocal
**To run docker image:**
4.docker run --network host deepcortex/baile:0.1.0-SNAPSHOT(url of the image).