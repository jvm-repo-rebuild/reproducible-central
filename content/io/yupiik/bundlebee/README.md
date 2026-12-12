[io.yupiik:bundlebee](https://central.sonatype.com/artifact/io.yupiik/bundlebee/versions) RB check
=======

[![Reproducible Builds](https://reproducible-builds.org/images/logos/rb.svg) an independently-verifiable path from source to binary code](https://reproducible-builds.org/)

## Project: [io.yupiik:bundlebee](https://central.sonatype.com/artifact/io.yupiik/bundlebee/versions) [![Reproducible Builds](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/jvm-repo-rebuild/reproducible-central/master/content/io/yupiik/bundlebee/badge.json)](https://github.com/jvm-repo-rebuild/reproducible-central/blob/master/content/io/yupiik/bundlebee/README.md)

Source code: [https://github.com/yupiik/bundlebee.git](https://github.com/yupiik/bundlebee.git)

<details><summary>This project defines 18 modules:</summary>

* [io.yupiik.alveoli:alveolus](https://central.sonatype.com/artifact/io.yupiik.alveoli/alveolus/overview)
* [io.yupiik.alveoli:elasticsearch-local](https://central.sonatype.com/artifact/io.yupiik.alveoli/elasticsearch-local/overview)
* [io.yupiik.alveoli:grafana-simple](https://central.sonatype.com/artifact/io.yupiik.alveoli/grafana-simple/overview)
* [io.yupiik.alveoli:kafka-local](https://central.sonatype.com/artifact/io.yupiik.alveoli/kafka-local/overview)
* [io.yupiik.alveoli:loki-simple](https://central.sonatype.com/artifact/io.yupiik.alveoli/loki-simple/overview)
* [io.yupiik.alveoli:minio-local](https://central.sonatype.com/artifact/io.yupiik.alveoli/minio-local/overview)
* [io.yupiik.alveoli:monitoring-alveolus](https://central.sonatype.com/artifact/io.yupiik.alveoli/monitoring-alveolus/overview)
* [io.yupiik.alveoli:postgres-local](https://central.sonatype.com/artifact/io.yupiik.alveoli/postgres-local/overview)
* [io.yupiik.alveoli:prometheus-simple](https://central.sonatype.com/artifact/io.yupiik.alveoli/prometheus-simple/overview)
* [io.yupiik.alveoli:zipkin-simple](https://central.sonatype.com/artifact/io.yupiik.alveoli/zipkin-simple/overview)
* [io.yupiik:bundlebee](https://central.sonatype.com/artifact/io.yupiik/bundlebee/overview)
* [io.yupiik:bundlebee-core](https://central.sonatype.com/artifact/io.yupiik/bundlebee-core/overview)
* [io.yupiik:bundlebee-documentation](https://central.sonatype.com/artifact/io.yupiik/bundlebee-documentation/overview)
* [io.yupiik:bundlebee-helm](https://central.sonatype.com/artifact/io.yupiik/bundlebee-helm/overview)
* [io.yupiik:bundlebee-junit5](https://central.sonatype.com/artifact/io.yupiik/bundlebee-junit5/overview)
* [io.yupiik:bundlebee-lang](https://central.sonatype.com/artifact/io.yupiik/bundlebee-lang/overview)
* [io.yupiik:bundlebee-maven-plugin](https://central.sonatype.com/artifact/io.yupiik/bundlebee-maven-plugin/overview)
* [io.yupiik:bundlebee-operator](https://central.sonatype.com/artifact/io.yupiik/bundlebee-operator/overview)
</details>

rebuilding **5 releases** of io.yupiik:bundlebee:
- **1** releases were found successfully **fully reproducible** (100% reproducible artifacts :white_check_mark:),
- 4 had issues (some unreproducible artifacts :warning:, see eventual :mag: diffoscope and/or :memo: issue tracker links):
  - running [stabilize](doc/stabilize.md) on 3, 1 had all their differences removed :recycle:, 2 still had differences :rotating_light: or files not supported by stabilize :no_entry_sign:

| version | [build spec](/BUILDSPEC.md) | [result](https://reproducible-builds.org/docs/jvm/): reproducible? | [stabilize](https://github.com/google/oss-rebuild/blob/main/cmd/stabilize/README.md) | size |
| -- | --------- | ------ | ------ | -- |
| [2.0.0](https://central.sonatype.com/artifact/io.yupiik/bundlebee/2.0.0/pom) | [mvn jdk21](bundlebee-2.0.0.buildspec) | [result](bundlebee-2.0.0.buildinfo): [50 :white_check_mark:  1 :warning:](bundlebee-2.0.0.buildcompare) | 1 :recycle: | 4.8M |
| [1.0.32](https://central.sonatype.com/artifact/io.yupiik/bundlebee/1.0.32/pom) | [mvn jdk21](bundlebee-1.0.32.buildspec) | [result](bundlebee-1.0.32.buildinfo): [43 :white_check_mark:  2 :warning:](bundlebee-1.0.32.buildcompare) | 2 :rotating_light: | 4.5M |
| [1.0.31](https://central.sonatype.com/artifact/io.yupiik/bundlebee/1.0.31/pom) | [mvn jdk21](bundlebee-1.0.31.buildspec) | [result](bundlebee-1.0.31.buildinfo): [43 :white_check_mark:  2 :warning:](bundlebee-1.0.31.buildcompare) | 2 :rotating_light: | 4.4M |
| [1.0.30](https://central.sonatype.com/artifact/io.yupiik/bundlebee/1.0.30/pom) | [mvn jdk21](bundlebee-1.0.30.buildspec) | [result](bundlebee-1.0.30.buildinfo): [45 :white_check_mark: ](bundlebee-1.0.30.buildcompare) | | 4.4M |
| [1.0.29](https://central.sonatype.com/artifact/io.yupiik/bundlebee/1.0.29/pom) | [mvn jdk21](bundlebee-1.0.29.buildspec) | [result](bundlebee-1.0.29.buildinfo): [43 :white_check_mark:  2 :warning:](bundlebee-1.0.29.buildcompare) | - | 4.4M |

<i>(size is calculated without javadoc, that has been excluded from reproducibility checks)</i>
