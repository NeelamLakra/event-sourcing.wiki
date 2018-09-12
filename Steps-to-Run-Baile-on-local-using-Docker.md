For Local you'll need some pre-requisites:

* `Set your AWS credentials in env.(ACCESS_KEY, SECRET_KEY)`

* `sbt run`

To build docker image:

* `sbt docker:publishLocal`

To run docker image:

      docker run --network host image

* `docker run --network host deepcortex/baile:0.1.0-SNAPSHOT `


