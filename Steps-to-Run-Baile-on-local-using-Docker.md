[Steps to run Baile on local](https://github.com/NeelamLakra/event-sourcing/wiki/Steps-to-Run-Baile-on-local-using-Docker/_edit)For Local you'll need some pre-requisites:

* `Set your AWS credentials in env.(ACCESS_KEY, SECRET_KEY)`

* `sbt run`

* `sbt docker:publishLocal`

* `docker run --network host deepcortex/baile:0.1.0-SNAPSHOT `


