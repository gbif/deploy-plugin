# GBIF Deploy Plugin

Jenkins plugin that automates the deployment of GBIF web services using Ansible and the centralized GBIF deployment configuration.

## Functionality

The plugin supports:

- Deployment of individual services.
- Deployment of entire environments.
- Deployment of Varnish configurations.
- Execution of base installation playbooks.
- Selection of deployment and configuration repository branches.
- Authentication against private GBIF GitHub repositories using Jenkins-managed credentials.

The plugin is configured as a post-build action in Jenkins and only executes deployments when its build-success checks pass.

To deploy an entire environment, configure the plugin without selecting an individual service.

## Requirements

### Jenkins

- Jenkins 2.580.2 or newer, subject to plugin compatibility.
- Java 21 on both the Jenkins controller and agents executing the plugin.
- Git installed in the deployment execution environment.
- Required Jenkins plugin dependencies, as defined in `pom.xml`.

### Deployment environment

- Ansible and Python versions compatible with [gbif/c-deploy](https://github.com/gbif/c-deploy).
- Python libraries required by the deployment scripts.
- Network access to the target deployment servers.
- An SSH key available at `~/.ssh/id_rsa` for authentication against the target servers.

The Jenkins job must have **Delete workspace before build** enabled to ensure the deployment repositories are refreshed between builds.

### Credentials

A Jenkins username/password credential (`StandardUsernamePasswordCredentials`) must be configured and accessible to the plugin.

The credential must provide access to the following GitHub repositories:

- [gbif/c-deploy](https://github.com/gbif/c-deploy)
- [gbif/gbif-configuration](https://github.com/gbif/gbif-configuration)

Select the credential under the GBIF Deployment section of the global Jenkins configuration.

## Configuration

Deployment logic and environment configuration are maintained outside this plugin:

| Repository | Purpose |
|---|---|
| [gbif/c-deploy](https://github.com/gbif/c-deploy) | Deployment scripts and Ansible playbooks |
| [gbif/gbif-configuration](https://github.com/gbif/gbif-configuration) | Environment and service configuration |

The plugin retrieves the relevant configuration, generates the required deployment files using FreeMarker templates, and invokes the deployment scripts.

## Development

### Prerequisites

- JDK 21
- Apache Maven
- Access to the GBIF Maven repository
- Access to the Jenkins Maven repository

The project uses the Jenkins plugin parent POM and the Jenkins Plugin BOM to manage build tooling and compatible plugin dependencies.

### Maven repository configuration

The Jenkins Maven repository is required to resolve Jenkins-specific build tooling and dependencies.

Add the following profile to your existing `~/.m2/settings.xml`:

```xml
<profile>
  <id>jenkins</id>
  <repositories>
    <repository>
      <id>repo.jenkins-ci.org</id>
      <url>https://repo.jenkins-ci.org/public/</url>
    </repository>
  </repositories>
  <pluginRepositories>
    <pluginRepository>
      <id>repo.jenkins-ci.org</id>
      <url>https://repo.jenkins-ci.org/public/</url>
    </pluginRepository>
  </pluginRepositories>
</profile>
```

The profile must be placed inside the `profiles` element.

Activate the profile explicitly when building this project using `-Pjenkins`. Global activation is not required.

### Building and testing

Build the plugin and execute all verification steps:

```bash
mvn -Pjenkins clean verify
```

The build includes Jenkins Test Harness tests that verify plugin initialization and runtime dependency compatibility.

To compile without executing tests:

```bash
mvn -Pjenkins clean compile
```

### Dependency management

Jenkins plugin dependency versions are managed through the Jenkins Plugin BOM. Build tooling and the Jenkins Test Harness are managed through the Jenkins plugin parent POM.

Avoid overriding managed versions unless necessary.

Prefer shared Jenkins API plugins over bundling third-party libraries directly. This reduces artifact size and avoids classloading conflicts between plugins.

FreeMarker is intentionally bundled with the plugin. Strict bundled artifact validation is enabled to prevent unintended dependencies from being included in the HPI.

### Running Jenkins locally

Start a local Jenkins instance with the deployment plugin installed:

```bash
mvn -Pjenkins hpi:run
```

The Jenkins instance is available at:

http://localhost:8080/jenkins/

### Debugging

Start the local Jenkins instance with remote JVM debugging enabled:

```bash
export MAVEN_OPTS="-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=127.0.0.1:8000"

mvn -Pjenkins hpi:run
```

Attach a Java remote debugger to `localhost:8000`.

## Packaging and distribution

Build the installable Jenkins plugin:

```bash
mvn -Pjenkins clean package
```

The resulting HPI artifact is located at:

```text
target/deploy-plugin.hpi
```

The HPI can be installed manually through the Jenkins plugin manager.

## Releasing

Releases are published to the GBIF Maven repository using the Maven Release Plugin.

Ensure that all verification steps pass before creating a release:

```bash
mvn -Pjenkins clean verify
```

Prepare and perform the release:

```bash
mvn -Pjenkins release:prepare release:perform
```

The Maven settings must contain the appropriate GBIF repository credentials.

## References

- [Jenkins Plugin Development](https://www.jenkins.io/doc/developer/)
- [Jenkins Java Support Policy](https://www.jenkins.io/doc/book/platform-information/support-policy-java/)
- [Jenkins Plugin Dependencies and Class Loading](https://www.jenkins.io/doc/developer/plugin-development/dependencies-and-class-loading/)
- [Jenkins Plugin BOM](https://github.com/jenkinsci/bom)
- [Jenkins Plugin Parent POM](https://github.com/jenkinsci/plugin-pom)
