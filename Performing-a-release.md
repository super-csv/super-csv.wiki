This is a developer guide for performing a release of Super CSV.

## Prerequisites

### Sonatype OSS credentials
Super CSV uses Sonatype's OSS repository hosting service to publish to Maven central. As the [guide](http://central.sonatype.org/pages/ossrh-guide.html) outlines, you need to create a JIRA account and update the [Super CSV ticket](https://issues.sonatype.org/browse/OSSRH-2458) to add your username (this will let you publish and release the Maven central artifacts).

Once you have done this, you will need to add the credentials to your Maven `settings.xml` file:

    <!-- Sonatype repos -->
    <server>
      <id>sonatype-nexus-snapshots</id>
      <username>jamesbassett</username>
      <password>notmyrealpassword</password>
    </server>
    <server>
      <id>sonatype-nexus-staging</id>
      <username>jamesbassett</username>
      <password>notmyrealpassword</password>
    </server>
