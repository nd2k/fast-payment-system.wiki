## Description

Fast Payment System is a project which aims to treat all kind of payments.

## Set up DEV environment

1. Create the parent pom thanks to maven archetype - mvn archetype:generate -DgroupId=com.baeldung -DartifactId=parent-project
Delete the source folder and add <packaging>pom</packaging>. Execute the following command mvn -N wrapper:wrapper to install mvnw which is used by github actions or docker.

2. Add a module thanks to maven archetype - cd parent-project mvn archetype:generate -DgroupId=com.baeldung -DartifactId=core

3. Use main pom to have a centralized version management for dependencies & plugins.

4. Create a .github/worlflows/actions to start the CI/CD.
