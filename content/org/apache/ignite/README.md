[org.apache.ignite:apache-ignite](https://central.sonatype.com/artifact/org.apache.ignite/apache-ignite/versions) RB check
=======

[![Reproducible Builds](https://reproducible-builds.org/images/logos/rb.svg) an independently-verifiable path from source to binary code](https://reproducible-builds.org/)

## Project: [org.apache.ignite:apache-ignite](https://central.sonatype.com/artifact/org.apache.ignite/apache-ignite/versions) [![Reproducible Builds](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/jvm-repo-rebuild/reproducible-central/master/content/org/apache/ignite/badge.json)](https://github.com/jvm-repo-rebuild/reproducible-central/blob/master/content/org/apache/ignite/README.md)

Source code: [https://github.com/apache/ignite.git](https://github.com/apache/ignite.git)

<details><summary>This project defines 28 modules:</summary>

* [org.apache.ignite:ignite-binary-api](https://central.sonatype.com/artifact/org.apache.ignite/ignite-binary-api/overview)
* [org.apache.ignite:ignite-binary-impl](https://central.sonatype.com/artifact/org.apache.ignite/ignite-binary-impl/overview)
* [org.apache.ignite:ignite-bom](https://central.sonatype.com/artifact/org.apache.ignite/ignite-bom/overview)
* [org.apache.ignite:ignite-calcite](https://central.sonatype.com/artifact/org.apache.ignite/ignite-calcite/overview)
* [org.apache.ignite:ignite-checkstyle](https://central.sonatype.com/artifact/org.apache.ignite/ignite-checkstyle/overview)
* [org.apache.ignite:ignite-clients](https://central.sonatype.com/artifact/org.apache.ignite/ignite-clients/overview)
* [org.apache.ignite:ignite-commons](https://central.sonatype.com/artifact/org.apache.ignite/ignite-commons/overview)
* [org.apache.ignite:ignite-compatibility](https://central.sonatype.com/artifact/org.apache.ignite/ignite-compatibility/overview)
* [org.apache.ignite:ignite-compress](https://central.sonatype.com/artifact/org.apache.ignite/ignite-compress/overview)
* [org.apache.ignite:ignite-control-utility](https://central.sonatype.com/artifact/org.apache.ignite/ignite-control-utility/overview)
* [org.apache.ignite:ignite-core](https://central.sonatype.com/artifact/org.apache.ignite/ignite-core/overview)
* [org.apache.ignite:ignite-direct-io](https://central.sonatype.com/artifact/org.apache.ignite/ignite-direct-io/overview)
* [org.apache.ignite:ignite-grid-unsafe](https://central.sonatype.com/artifact/org.apache.ignite/ignite-grid-unsafe/overview)
* [org.apache.ignite:ignite-indexing](https://central.sonatype.com/artifact/org.apache.ignite/ignite-indexing/overview)
* [org.apache.ignite:ignite-jcl](https://central.sonatype.com/artifact/org.apache.ignite/ignite-jcl/overview)
* [org.apache.ignite:ignite-json](https://central.sonatype.com/artifact/org.apache.ignite/ignite-json/overview)
* [org.apache.ignite:ignite-jta](https://central.sonatype.com/artifact/org.apache.ignite/ignite-jta/overview)
* [org.apache.ignite:ignite-kubernetes](https://central.sonatype.com/artifact/org.apache.ignite/ignite-kubernetes/overview)
* [org.apache.ignite:ignite-log4j2](https://central.sonatype.com/artifact/org.apache.ignite/ignite-log4j2/overview)
* [org.apache.ignite:ignite-opencensus](https://central.sonatype.com/artifact/org.apache.ignite/ignite-opencensus/overview)
* [org.apache.ignite:ignite-parent](https://central.sonatype.com/artifact/org.apache.ignite/ignite-parent/overview)
* [org.apache.ignite:ignite-rest-http](https://central.sonatype.com/artifact/org.apache.ignite/ignite-rest-http/overview)
* [org.apache.ignite:ignite-slf4j](https://central.sonatype.com/artifact/org.apache.ignite/ignite-slf4j/overview)
* [org.apache.ignite:ignite-spring](https://central.sonatype.com/artifact/org.apache.ignite/ignite-spring/overview)
* [org.apache.ignite:ignite-tools](https://central.sonatype.com/artifact/org.apache.ignite/ignite-tools/overview)
* [org.apache.ignite:ignite-urideploy](https://central.sonatype.com/artifact/org.apache.ignite/ignite-urideploy/overview)
* [org.apache.ignite:ignite-web](https://central.sonatype.com/artifact/org.apache.ignite/ignite-web/overview)
* [org.apache.ignite:ignite-zookeeper](https://central.sonatype.com/artifact/org.apache.ignite/ignite-zookeeper/overview)
</details>

rebuilding **2 releases** of org.apache.ignite:apache-ignite:
- **0** releases were found successfully **fully reproducible** (100% reproducible artifacts :white_check_mark:),
- 2 had issues (some unreproducible artifacts :warning:, see eventual :mag: diffoscope and/or :memo: issue tracker links):
  - running [stabilize](doc/stabilize.md) on 1, 0 had all their differences removed :recycle:, 1 still had differences :rotating_light: or files not supported by stabilize :no_entry_sign:

| version | [build spec](/BUILDSPEC.md) | [result](https://reproducible-builds.org/docs/jvm/): reproducible? | [stabilize](https://github.com/google/oss-rebuild/blob/main/cmd/stabilize/README.md) | size |
| -- | --------- | ------ | ------ | -- |
| [2.19.0](https://central.sonatype.com/artifact/org.apache.ignite/ignite-parent/2.19.0/pom) | | | |
| [2.18.0](https://central.sonatype.com/artifact/org.apache.ignite/apache-ignite/2.18.0/pom) | [mvn jdk11](ignite-2.18.0.buildspec) | [result](apache-ignite-2.18.0.buildinfo): [58 :white_check_mark:  29 :warning:](apache-ignite-2.18.0.buildcompare) [:mag:](apache-ignite-2.18.0.diffoscope) [:memo:](https://github.com/apache/ignite/pull/12982) | 24 :recycle: 4 :rotating_light: 1 :no_entry_sign: | 52M |
| [2.17.0](https://central.sonatype.com/artifact/org.apache.ignite/apache-ignite/2.17.0/pom) | [mvn jdk11](ignite-2.17.0.buildspec) | [result](apache-ignite-2.17.0.buildinfo): [20 :white_check_mark:  50 :warning:](apache-ignite-2.17.0.buildcompare) | - | 49M |

<i>(size is calculated without javadoc, that has been excluded from reproducibility checks)</i>
