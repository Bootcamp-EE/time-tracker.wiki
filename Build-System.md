# `make`
* Every module that can be build or deployed has a `Makefile`.
* Every `Makefile` uses `makehelp` for its self-documentation. You can run `make help` in every module to see the main entry points into its build system.
* Every `Makefile` includes `User.mk` from the module directory, the project directory, and the user's home directory, if they exist. Use this `User.mk` file to perform user-specific configuration. For example, to set `JAVA_HOME`.

Example `User.mk` file:
```
export JAVA_HOME=/opt/openjdk-13
```

# Jenkins
* Every module that can be build or deployed via CI/Cd has a `Jenkinsfile`.

# Docker
* Every module that can be deployed as a container has a `Dockerfile` unless the container is an unmodified standard container.
* Every module that can be deployed as a container has a `docker-compose.yml` file to provide a standard configuration for container image, name, volume, environment, port mappings, etc.

# Gradle
We use Gradle via `gradlew` to build Kotlin modules.

# NPM
We use NPM to build JavaScript modules.