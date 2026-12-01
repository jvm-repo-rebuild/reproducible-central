[org.apache.bcel:bcel](https://central.sonatype.com/artifact/org.apache.bcel/bcel/versions) RB check
=======

[![Reproducible Builds](https://reproducible-builds.org/images/logos/rb.svg) an independently-verifiable path from source to binary code](https://reproducible-builds.org/)

## Project: [org.apache.bcel:bcel](https://central.sonatype.com/artifact/org.apache.bcel/bcel/versions) [![Reproducible Builds](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/jvm-repo-rebuild/reproducible-central/master/content/org/apache/commons/bcel/badge.json)](https://github.com/jvm-repo-rebuild/reproducible-central/blob/master/content/org/apache/commons/bcel/README.md)

Source code: [https://github.com/apache/commons-bcel.git](https://github.com/apache/commons-bcel.git)

rebuilding **11 releases** of org.apache.bcel:bcel:
- **3** releases were found successfully **fully reproducible** (100% reproducible artifacts :white_check_mark:),
- 8 had issues (some unreproducible artifacts :warning:, see eventual :mag: diffoscope and/or :memo: issue tracker links):
  - running [stabilize](doc/stabilize.md) on 2, 0 had all their differences removed :recycle:, 2 still had differences :rotating_light: or files not supported by stabilize :no_entry_sign:

| version | [build spec](/BUILDSPEC.md) | [result](https://reproducible-builds.org/docs/jvm/): reproducible? | [stabilize](https://github.com/google/oss-rebuild/blob/main/cmd/stabilize/README.md) | size |
| -- | --------- | ------ | ------ | -- |
| [6.14.1](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.14.1/pom) | [mvn jdk25](bcel-6.14.1.buildspec) | [result](bcel-6.14.1.buildinfo): [7 :white_check_mark: ](bcel-6.14.1.buildcompare) | | 2.6M |
| [6.14.0](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.14.0/pom) | [mvn jdk27](bcel-6.14.0.buildspec) | [result](bcel-6.14.0.buildinfo): [5 :white_check_mark:  2 :warning:](bcel-6.14.0.buildcompare) [:mag:](bcel-6.14.0.diffoscope) | 2 :no_entry_sign: | 2.6M |
| [6.13.0](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.13.0/pom) | [mvn jdk25](bcel-6.13.0.buildspec) | [result](bcel-6.13.0.buildinfo): [7 :white_check_mark: ](bcel-6.13.0.buildcompare) | | 2.5M |
| [6.12.0](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.12.0/pom) | [mvn jdk25](bcel-6.12.0.buildspec) | [result](bcel-6.12.0.buildinfo): [7 :white_check_mark: ](bcel-6.12.0.buildcompare) | | 2.3M |
| [6.11.0](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.11.0/pom) | [mvn jdk25](bcel-6.11.0.buildspec) | [result](bcel-6.11.0.buildinfo): [5 :white_check_mark:  2 :warning:](bcel-6.11.0.buildcompare) [:mag:](bcel-6.11.0.diffoscope) | 2 :rotating_light: | 2.9M |
| [6.10.0](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.10.0/pom) | [mvn jdk17](bcel-6.10.0.buildspec) | [result](bcel-6.10.0.buildinfo): [6 :white_check_mark:  1 :warning:](bcel-6.10.0.buildcompare) [:mag:](bcel-6.10.0.diffoscope) | - | 2.9M |
| [6.9.0](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.9.0/pom) | [mvn jdk17](bcel-6.9.0.buildspec) | [result](bcel-6.9.0.buildinfo): [6 :white_check_mark:  1 :warning:](bcel-6.9.0.buildcompare) [:mag:](bcel-6.9.0.diffoscope) | - | 2.9M |
| [6.8.2](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.8.2/pom) | [mvn jdk17 w](bcel-6.8.2.buildspec) | [result](bcel-6.8.2.buildinfo): [4 :white_check_mark:  3 :warning:](bcel-6.8.2.buildcompare) [:mag:](bcel-6.8.2.diffoscope) | - | 2.9M |
| [6.8.1](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.8.1/pom) | [mvn jdk21](bcel-6.8.1.buildspec) | [result](bcel-6.8.1.buildinfo): [4 :white_check_mark:  3 :warning:](bcel-6.8.1.buildcompare) [:mag:](bcel-6.8.1.diffoscope) | - | 2.9M |
| [6.8.0](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.8.0/pom) | [mvn jdk21](bcel-6.8.0.buildspec) | [result](bcel-6.8.0.buildinfo): [3 :white_check_mark:  5 :warning:](bcel-6.8.0.buildcompare) [:mag:](bcel-6.8.0.diffoscope) | - | 3.2M |
| [6.7.0](https://central.sonatype.com/artifact/org.apache.bcel/bcel/6.7.0/pom) | [mvn jdk8](bcel-6.7.0.buildspec) | [result](bcel-6.7.0.buildinfo): [3 :white_check_mark:  2 :warning:](bcel-6.7.0.buildcompare) [:mag:](bcel-6.7.0.diffoscope) | - | 2.8M |

<i>(size is calculated without javadoc, that has been excluded from reproducibility checks)</i>
