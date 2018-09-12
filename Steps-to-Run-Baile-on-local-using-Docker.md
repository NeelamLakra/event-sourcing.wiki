**For Local you'll need some pre-requisites:**

* `sbt run`

> Baile uses sbt-native-packager>  to build packages:

To build docker image:

* `sbt docker:publishLocal`

To run docker image:

    docker run --network host docker_image

* `docker run --network host deepcortex/baile:0.1.0-SNAPSHOT `


