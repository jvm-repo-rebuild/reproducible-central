New Releases of Previously Rebuilt Projects Status Report
=========================================================

[Main report](../content/README.md)

### Issues (if any) to fix in existing buildspec

- unexpected `diffoscope` in buildspec:
`buildcompare` says `ko=0` but `buildspec` configures a `diffoscope` value in following releases:
<!-- BEGIN GENERATED UNEXPECTED DIFFOSCOPE -->
<!-- END GENERATED UNEXPECTED DIFFOSCOPE -->

- `diffoscope` in buildspec points to missing file:
`buildspec` configures a `diffoscope` value to missing file in following releases:
<!-- BEGIN GENERATED MISSING DIFFOSCOPE -->
<!-- END GENERATED MISSING DIFFOSCOPE -->


New Release of Previously Reproducible
--------------------------------------

<!-- BEGIN GENERATED ADD OK -->
| artifactId | from | to | command |
| ---------- | ---- | -- | ------- |
| <!-- 20261214062436 --> [airbase](../content/io/airlift/airbase/README.md) | [431](../content/io/airlift/airbase/airbase-431.buildspec) :white_check_mark: | [432](../content/io/airlift/airbase/airbase-432.buildspec) | `bin/add-new-release.sh content/io/airlift/airbase/airbase-431.buildspec 432` |
| <!-- 20261214010739 --> [html-formatter](../content/io/cucumber/html-formatter/README.md) | [25.0.0](../content/io/cucumber/html-formatter/html-formatter-25.0.0.buildspec) :white_check_mark: | [25.0.1](../content/io/cucumber/html-formatter/html-formatter-25.0.1.buildspec) | `bin/add-new-release.sh content/io/cucumber/html-formatter/html-formatter-25.0.0.buildspec 25.0.1` |
| <!-- 20261214010738 --> [gherkin](../content/io/cucumber/gherkin/README.md) | [43.1.0](../content/io/cucumber/gherkin/gherkin-43.1.0.buildspec) :white_check_mark: | [43.1.1](../content/io/cucumber/gherkin/gherkin-43.1.1.buildspec) | `bin/add-new-release.sh content/io/cucumber/gherkin/gherkin-43.1.0.buildspec 43.1.1` |
| <!-- 20261214001330 --> [jackson-datatypes-misc-parent](../content/tools/jackson/datatype/jackson-datatypes-misc-parent/README.md) | [3.3.0](../content/tools/jackson/datatype/jackson-datatypes-misc-parent/jackson-datatypes-misc-parent-3.3.0.buildspec) :white_check_mark: | [3.3.1](../content/tools/jackson/datatype/jackson-datatypes-misc-parent/jackson-datatypes-misc-parent-3.3.1.buildspec) | `bin/add-new-release.sh content/tools/jackson/datatype/jackson-datatypes-misc-parent/jackson-datatypes-misc-parent-3.3.0.buildspec 3.3.1` |
| <!-- 20261214001330 --> [jackson-datatypes-misc-parent](../content/tools/jackson/datatype/jackson-datatypes-misc-parent/README.md) | [3.3.0](../content/tools/jackson/datatype/jackson-datatypes-misc-parent/jackson-datatypes-misc-parent-3.3.0.buildspec) :white_check_mark: | 3.1.10  | `bin/add-new-release.sh content/tools/jackson/datatype/jackson-datatypes-misc-parent/jackson-datatypes-misc-parent-PREV.buildspec 3.1.10 ` |
| <!-- 20261214001330 --> [jackson-datatypes-collections](../content/tools/jackson/datatype/jackson-datatypes-collections/README.md) | [3.3.0](../content/tools/jackson/datatype/jackson-datatypes-collections/jackson-datatypes-collections-3.3.0.buildspec) :white_check_mark: | [3.3.1](../content/tools/jackson/datatype/jackson-datatypes-collections/jackson-datatypes-collections-3.3.1.buildspec) | `bin/add-new-release.sh content/tools/jackson/datatype/jackson-datatypes-collections/jackson-datatypes-collections-3.3.0.buildspec 3.3.1` |
| <!-- 20261214001330 --> [jackson-datatypes-collections](../content/tools/jackson/datatype/jackson-datatypes-collections/README.md) | [3.3.0](../content/tools/jackson/datatype/jackson-datatypes-collections/jackson-datatypes-collections-3.3.0.buildspec) :white_check_mark: | 3.1.10  | `bin/add-new-release.sh content/tools/jackson/datatype/jackson-datatypes-collections/jackson-datatypes-collections-PREV.buildspec 3.1.10 ` |
| <!-- 20261214000801 --> [jackson-datatype-joda](../content/tools/jackson/datatype/jackson-datatype-joda/README.md) | [3.3.0](../content/tools/jackson/datatype/jackson-datatype-joda/jackson-datatype-joda-3.3.0.buildspec) :white_check_mark: | [3.3.1](../content/tools/jackson/datatype/jackson-datatype-joda/jackson-datatype-joda-3.3.1.buildspec) | `bin/add-new-release.sh content/tools/jackson/datatype/jackson-datatype-joda/jackson-datatype-joda-3.3.0.buildspec 3.3.1` |
| <!-- 20261214000801 --> [jackson-datatype-joda](../content/tools/jackson/datatype/jackson-datatype-joda/README.md) | [3.3.0](../content/tools/jackson/datatype/jackson-datatype-joda/jackson-datatype-joda-3.3.0.buildspec) :white_check_mark: | 3.1.10  | `bin/add-new-release.sh content/tools/jackson/datatype/jackson-datatype-joda/jackson-datatype-joda-PREV.buildspec 3.1.10 ` |
| <!-- 20261214000309 --> [jackson-dataformat-xml](../content/tools/jackson/dataformat/jackson-dataformat-xml/README.md) | [3.3.0](../content/tools/jackson/dataformat/jackson-dataformat-xml/jackson-dataformat-xml-3.3.0.buildspec) :white_check_mark: | [3.3.1](../content/tools/jackson/dataformat/jackson-dataformat-xml/jackson-dataformat-xml-3.3.1.buildspec) | `bin/add-new-release.sh content/tools/jackson/dataformat/jackson-dataformat-xml/jackson-dataformat-xml-3.3.0.buildspec 3.3.1` |
| <!-- 20261214000309 --> [jackson-dataformat-xml](../content/tools/jackson/dataformat/jackson-dataformat-xml/README.md) | [3.3.0](../content/tools/jackson/dataformat/jackson-dataformat-xml/jackson-dataformat-xml-3.3.0.buildspec) :white_check_mark: | 3.1.10  | `bin/add-new-release.sh content/tools/jackson/dataformat/jackson-dataformat-xml/jackson-dataformat-xml-PREV.buildspec 3.1.10 ` |
| <!-- 20261213235754 --> [jackson-dataformats-text](../content/tools/jackson/dataformat/jackson-dataformats-text/README.md) | [3.3.0](../content/tools/jackson/dataformat/jackson-dataformats-text/jackson-dataformats-text-3.3.0.buildspec) :white_check_mark: | [3.3.1](../content/tools/jackson/dataformat/jackson-dataformats-text/jackson-dataformats-text-3.3.1.buildspec) | `bin/add-new-release.sh content/tools/jackson/dataformat/jackson-dataformats-text/jackson-dataformats-text-3.3.0.buildspec 3.3.1` |
| <!-- 20261213235754 --> [jackson-dataformats-text](../content/tools/jackson/dataformat/jackson-dataformats-text/README.md) | [3.3.0](../content/tools/jackson/dataformat/jackson-dataformats-text/jackson-dataformats-text-3.3.0.buildspec) :white_check_mark: | 3.1.10  | `bin/add-new-release.sh content/tools/jackson/dataformat/jackson-dataformats-text/jackson-dataformats-text-PREV.buildspec 3.1.10 ` |
| <!-- 20261213235753 --> [jackson-dataformats-binary](../content/tools/jackson/dataformat/jackson-dataformats-binary/README.md) | [3.3.0](../content/tools/jackson/dataformat/jackson-dataformats-binary/jackson-dataformats-binary-3.3.0.buildspec) :white_check_mark: | [3.3.1](../content/tools/jackson/dataformat/jackson-dataformats-binary/jackson-dataformats-binary-3.3.1.buildspec) | `bin/add-new-release.sh content/tools/jackson/dataformat/jackson-dataformats-binary/jackson-dataformats-binary-3.3.0.buildspec 3.3.1` |
| <!-- 20261213235753 --> [jackson-dataformats-binary](../content/tools/jackson/dataformat/jackson-dataformats-binary/README.md) | [3.3.0](../content/tools/jackson/dataformat/jackson-dataformats-binary/jackson-dataformats-binary-3.3.0.buildspec) :white_check_mark: | 3.1.10  | `bin/add-new-release.sh content/tools/jackson/dataformat/jackson-dataformats-binary/jackson-dataformats-binary-PREV.buildspec 3.1.10 ` |
| <!-- 20261213234749 --> [jackson-jr-parent](../content/tools/jackson/jr/README.md) | [3.3.0](../content/tools/jackson/jr/jackson-jr-3.3.0.buildspec) :white_check_mark: | [3.3.1](../content/tools/jackson/jr/jackson-jr-3.3.1.buildspec) | `bin/add-new-release.sh content/tools/jackson/jr/jackson-jr-3.3.0.buildspec 3.3.1` |
| <!-- 20261213234749 --> [jackson-jr-parent](../content/tools/jackson/jr/README.md) | [3.3.0](../content/tools/jackson/jr/jackson-jr-3.3.0.buildspec) :white_check_mark: | 3.1.10  | `bin/add-new-release.sh content/tools/jackson/jr/jackson-jr-PREV.buildspec 3.1.10 ` |
| <!-- 20261213234303 --> [jackson-databind](../content/tools/jackson/core/jackson-databind/README.md) | [3.3.0](../content/tools/jackson/core/jackson-databind/jackson-databind-3.3.0.buildspec) :white_check_mark: | [3.3.1](../content/tools/jackson/core/jackson-databind/jackson-databind-3.3.1.buildspec) | `bin/add-new-release.sh content/tools/jackson/core/jackson-databind/jackson-databind-3.3.0.buildspec 3.3.1` |
| <!-- 20261213234303 --> [jackson-databind](../content/tools/jackson/core/jackson-databind/README.md) | [3.3.0](../content/tools/jackson/core/jackson-databind/jackson-databind-3.3.0.buildspec) :white_check_mark: | 3.1.10  | `bin/add-new-release.sh content/tools/jackson/core/jackson-databind/jackson-databind-PREV.buildspec 3.1.10 ` |
| <!-- 20261213233239 --> [jackson-core](../content/tools/jackson/core/jackson-core/README.md) | [3.3.0](../content/tools/jackson/core/jackson-core/jackson-core-3.3.0.buildspec) :white_check_mark: | [3.3.1](../content/tools/jackson/core/jackson-core/jackson-core-3.3.1.buildspec) | `bin/add-new-release.sh content/tools/jackson/core/jackson-core/jackson-core-3.3.0.buildspec 3.3.1` |
| <!-- 20261213233239 --> [jackson-core](../content/tools/jackson/core/jackson-core/README.md) | [3.3.0](../content/tools/jackson/core/jackson-core/jackson-core-3.3.0.buildspec) :white_check_mark: | 3.1.10  | `bin/add-new-release.sh content/tools/jackson/core/jackson-core/jackson-core-PREV.buildspec 3.1.10 ` |
| <!-- 20261213230751 --> [jackson-bom](../content/tools/jackson/jackson-bom/README.md) | [3.3.0](../content/tools/jackson/jackson-bom/jackson-bom-3.3.0.buildspec) :white_check_mark: | [3.3.1](../content/tools/jackson/jackson-bom/jackson-bom-3.3.1.buildspec) | `bin/add-new-release.sh content/tools/jackson/jackson-bom/jackson-bom-3.3.0.buildspec 3.3.1` |
| <!-- 20261213230751 --> [jackson-bom](../content/tools/jackson/jackson-bom/README.md) | [3.3.0](../content/tools/jackson/jackson-bom/jackson-bom-3.3.0.buildspec) :white_check_mark: | 3.1.10  | `bin/add-new-release.sh content/tools/jackson/jackson-bom/jackson-bom-PREV.buildspec 3.1.10 ` |
| <!-- 20261213150836 --> [scram-aggregator](../content/com/ongres/scram/README.md) | [3.4](../content/com/ongres/scram/scram-aggregator-3.4.buildspec) :white_check_mark: | 3.2.1  | `bin/add-new-release.sh content/com/ongres/scram/scram-aggregator-PREV.buildspec 3.2.1 ` |
| <!-- 20261213113751 --> [maven-turbo-builder](../content/com/github/seregamorph/maven-turbo-builder/README.md) | [1.6](../content/com/github/seregamorph/maven-turbo-builder/maven-turbo-builder-1.6.buildspec) :white_check_mark: | [1.7](../content/com/github/seregamorph/maven-turbo-builder/maven-turbo-builder-1.7.buildspec) | `bin/add-new-release.sh content/com/github/seregamorph/maven-turbo-builder/maven-turbo-builder-1.6.buildspec 1.7` |
| <!-- 20261213111253 --> [maven-lockfile](../content/io/github/chains-project/maven-lockfile/README.md) | [6.0.0-beta-4](../content/io/github/chains-project/maven-lockfile/maven-lockfile-6.0.0-beta-4.buildspec) :white_check_mark: | [6.0.0-beta-5](../content/io/github/chains-project/maven-lockfile/maven-lockfile-6.0.0-beta-5.buildspec) | `bin/add-new-release.sh content/io/github/chains-project/maven-lockfile/maven-lockfile-6.0.0-beta-4.buildspec 6.0.0-beta-5` |
| <!-- 20261213094827 --> [surefire](../content/org/apache/maven/surefire/README.md) | [3.6.1](../content/org/apache/maven/surefire/surefire-3.6.1.buildspec) :white_check_mark: | [3.7.0](../content/org/apache/maven/surefire/surefire-3.7.0.buildspec) | `bin/add-new-release.sh content/org/apache/maven/surefire/surefire-3.6.1.buildspec 3.7.0` |
| <!-- 20261213042338 --> [jackson-datatype-joda](../content/com/fasterxml/jackson/datatype/jackson-datatype-joda/README.md) | [2.23.0](../content/com/fasterxml/jackson/datatype/jackson-datatype-joda/jackson-datatype-joda-2.23.0.buildspec) :white_check_mark: | [2.23.1](../content/com/fasterxml/jackson/datatype/jackson-datatype-joda/jackson-datatype-joda-2.23.1.buildspec) | `bin/add-new-release.sh content/com/fasterxml/jackson/datatype/jackson-datatype-joda/jackson-datatype-joda-2.23.0.buildspec 2.23.1` |
| <!-- 20261213042338 --> [jackson-datatype-joda](../content/com/fasterxml/jackson/datatype/jackson-datatype-joda/README.md) | [2.23.0](../content/com/fasterxml/jackson/datatype/jackson-datatype-joda/jackson-datatype-joda-2.23.0.buildspec) :white_check_mark: | 2.21.10 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/datatype/jackson-datatype-joda/jackson-datatype-joda-PREV.buildspec 2.21.10 2.18.13 ` |
| <!-- 20261213041752 --> [jackson-datatypes-misc-parent](../content/com/fasterxml/jackson/datatype/jackson-datatypes-misc-parent/README.md) | [2.23.0](../content/com/fasterxml/jackson/datatype/jackson-datatypes-misc-parent/jackson-datatypes-misc-parent-2.23.0.buildspec) :white_check_mark: | [2.23.1](../content/com/fasterxml/jackson/datatype/jackson-datatypes-misc-parent/jackson-datatypes-misc-parent-2.23.1.buildspec) | `bin/add-new-release.sh content/com/fasterxml/jackson/datatype/jackson-datatypes-misc-parent/jackson-datatypes-misc-parent-2.23.0.buildspec 2.23.1` |
| <!-- 20261213041752 --> [jackson-datatypes-misc-parent](../content/com/fasterxml/jackson/datatype/jackson-datatypes-misc-parent/README.md) | [2.23.0](../content/com/fasterxml/jackson/datatype/jackson-datatypes-misc-parent/jackson-datatypes-misc-parent-2.23.0.buildspec) :white_check_mark: | 2.21.10 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/datatype/jackson-datatypes-misc-parent/jackson-datatypes-misc-parent-PREV.buildspec 2.21.10 2.18.13 ` |
| <!-- 20261213041751 --> [jackson-datatypes-collections](../content/com/fasterxml/jackson/datatype/jackson-datatypes-collections/README.md) | [2.23.0](../content/com/fasterxml/jackson/datatype/jackson-datatypes-collections/jackson-datatypes-collections-2.23.0.buildspec) :white_check_mark: | [2.23.1](../content/com/fasterxml/jackson/datatype/jackson-datatypes-collections/jackson-datatypes-collections-2.23.1.buildspec) | `bin/add-new-release.sh content/com/fasterxml/jackson/datatype/jackson-datatypes-collections/jackson-datatypes-collections-2.23.0.buildspec 2.23.1` |
| <!-- 20261213041751 --> [jackson-datatypes-collections](../content/com/fasterxml/jackson/datatype/jackson-datatypes-collections/README.md) | [2.23.0](../content/com/fasterxml/jackson/datatype/jackson-datatypes-collections/jackson-datatypes-collections-2.23.0.buildspec) :white_check_mark: | 2.21.10 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/datatype/jackson-datatypes-collections/jackson-datatypes-collections-PREV.buildspec 2.21.10 2.18.13 ` |
| <!-- 20261213041253 --> [jackson-dataformat-xml](../content/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/README.md) | [2.23.0](../content/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/jackson-dataformat-xml-2.23.0.buildspec) :white_check_mark: | [2.23.1](../content/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/jackson-dataformat-xml-2.23.1.buildspec) | `bin/add-new-release.sh content/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/jackson-dataformat-xml-2.23.0.buildspec 2.23.1` |
| <!-- 20261213041253 --> [jackson-dataformat-xml](../content/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/README.md) | [2.23.0](../content/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/jackson-dataformat-xml-2.23.0.buildspec) :white_check_mark: | 2.21.10 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/jackson-dataformat-xml-PREV.buildspec 2.21.10 2.18.13 ` |
| <!-- 20261213040751 --> [jackson-dataformats-text](../content/com/fasterxml/jackson/dataformat/jackson-dataformats-text/README.md) | [2.23.0](../content/com/fasterxml/jackson/dataformat/jackson-dataformats-text/jackson-dataformats-text-2.23.0.buildspec) :white_check_mark: | [2.23.1](../content/com/fasterxml/jackson/dataformat/jackson-dataformats-text/jackson-dataformats-text-2.23.1.buildspec) | `bin/add-new-release.sh content/com/fasterxml/jackson/dataformat/jackson-dataformats-text/jackson-dataformats-text-2.23.0.buildspec 2.23.1` |
| <!-- 20261213040751 --> [jackson-dataformats-text](../content/com/fasterxml/jackson/dataformat/jackson-dataformats-text/README.md) | [2.23.0](../content/com/fasterxml/jackson/dataformat/jackson-dataformats-text/jackson-dataformats-text-2.23.0.buildspec) :white_check_mark: | 2.21.10 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/dataformat/jackson-dataformats-text/jackson-dataformats-text-PREV.buildspec 2.21.10 2.18.13 ` |
| <!-- 20261213040751 --> [jackson-dataformats-binary](../content/com/fasterxml/jackson/dataformat/jackson-dataformats-binary/README.md) | [2.23.0](../content/com/fasterxml/jackson/dataformat/jackson-dataformats-binary/jackson-dataformats-binary-2.23.0.buildspec) :white_check_mark: | [2.23.1](../content/com/fasterxml/jackson/dataformat/jackson-dataformats-binary/jackson-dataformats-binary-2.23.1.buildspec) | `bin/add-new-release.sh content/com/fasterxml/jackson/dataformat/jackson-dataformats-binary/jackson-dataformats-binary-2.23.0.buildspec 2.23.1` |
| <!-- 20261213040751 --> [jackson-dataformats-binary](../content/com/fasterxml/jackson/dataformat/jackson-dataformats-binary/README.md) | [2.23.0](../content/com/fasterxml/jackson/dataformat/jackson-dataformats-binary/jackson-dataformats-binary-2.23.0.buildspec) :white_check_mark: | 2.21.10 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/dataformat/jackson-dataformats-binary/jackson-dataformats-binary-PREV.buildspec 2.21.10 2.18.13 ` |
| <!-- 20261213035244 --> [jackson-databind](../content/com/fasterxml/jackson/databind/README.md) | [2.23.0](../content/com/fasterxml/jackson/databind/jackson-databind-2.23.0.buildspec) :white_check_mark: | [2.23.1](../content/com/fasterxml/jackson/databind/jackson-databind-2.23.1.buildspec) | `bin/add-new-release.sh content/com/fasterxml/jackson/databind/jackson-databind-2.23.0.buildspec 2.23.1` |
| <!-- 20261213035244 --> [jackson-databind](../content/com/fasterxml/jackson/databind/README.md) | [2.23.0](../content/com/fasterxml/jackson/databind/jackson-databind-2.23.0.buildspec) :white_check_mark: | 2.21.10 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/databind/jackson-databind-PREV.buildspec 2.21.10 2.18.13 ` |
| <!-- 20261213035242 --> [jackson-jr-parent](../content/com/fasterxml/jackson/jr/README.md) | [2.23.0](../content/com/fasterxml/jackson/jr/jackson-jr-2.23.0.buildspec) :white_check_mark: | [2.23.1](../content/com/fasterxml/jackson/jr/jackson-jr-2.23.1.buildspec) | `bin/add-new-release.sh content/com/fasterxml/jackson/jr/jackson-jr-2.23.0.buildspec 2.23.1` |
| <!-- 20261213035242 --> [jackson-jr-parent](../content/com/fasterxml/jackson/jr/README.md) | [2.23.0](../content/com/fasterxml/jackson/jr/jackson-jr-2.23.0.buildspec) :white_check_mark: | 2.21.10 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/jr/jackson-jr-PREV.buildspec 2.21.10 2.18.13 ` |
| <!-- 20261213032741 --> [jackson-core](../content/com/fasterxml/jackson/core/README.md) | [2.23.0](../content/com/fasterxml/jackson/core/jackson-core-2.23.0.buildspec) :white_check_mark: | [2.23.1](../content/com/fasterxml/jackson/core/jackson-core-2.23.1.buildspec) | `bin/add-new-release.sh content/com/fasterxml/jackson/core/jackson-core-2.23.0.buildspec 2.23.1` |
| <!-- 20261213032741 --> [jackson-core](../content/com/fasterxml/jackson/core/README.md) | [2.23.0](../content/com/fasterxml/jackson/core/jackson-core-2.23.0.buildspec) :white_check_mark: | 2.21.10 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/core/jackson-core-PREV.buildspec 2.21.10 2.18.13 ` |
| <!-- 20261213031247 --> [jackson-bom](../content/com/fasterxml/jackson/jackson-bom/README.md) | [2.23.0](../content/com/fasterxml/jackson/jackson-bom/jackson-bom-2.23.0.buildspec) :white_check_mark: | [2.23.1](../content/com/fasterxml/jackson/jackson-bom/jackson-bom-2.23.1.buildspec) | `bin/add-new-release.sh content/com/fasterxml/jackson/jackson-bom/jackson-bom-2.23.0.buildspec 2.23.1` |
| <!-- 20261213031247 --> [jackson-bom](../content/com/fasterxml/jackson/jackson-bom/README.md) | [2.23.0](../content/com/fasterxml/jackson/jackson-bom/jackson-bom-2.23.0.buildspec) :white_check_mark: | 2.21.10 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/jackson-bom/jackson-bom-PREV.buildspec 2.21.10 2.18.13 ` |
| <!-- 20261212233304 --> [jackson-annotations](../content/com/fasterxml/jackson/annotations/README.md) | [3.0-rc5](../content/com/fasterxml/jackson/annotations/jackson-annotations-3.0-rc5.buildspec) :white_check_mark: | 2.18.13  | `bin/add-new-release.sh content/com/fasterxml/jackson/annotations/jackson-annotations-PREV.buildspec 2.18.13 ` |
| <!-- 20261212191258 --> [maven-surefire-cached](../content/com/github/seregamorph/maven-surefire-cached/README.md) | [0.31](../content/com/github/seregamorph/maven-surefire-cached/maven-surefire-cached-0.31.buildspec) :white_check_mark: | [0.32](../content/com/github/seregamorph/maven-surefire-cached/maven-surefire-cached-0.32.buildspec) | `bin/add-new-release.sh content/com/github/seregamorph/maven-surefire-cached/maven-surefire-cached-0.31.buildspec 0.32` |
| <!-- 20261212175823 --> [ratis-thirdparty](../content/org/apache/ratis/ratis-thirdparty/README.md) | [1.1.1](../content/org/apache/ratis/ratis-thirdparty/ratis-thirdparty-1.1.1.buildspec) :white_check_mark: | [1.1.2](../content/org/apache/ratis/ratis-thirdparty/ratis-thirdparty-1.1.2.buildspec) | `bin/add-new-release.sh content/org/apache/ratis/ratis-thirdparty/ratis-thirdparty-1.1.1.buildspec 1.1.2` |
| <!-- 20261212144249 --> [com.io7m.primogenitor](../content/com/io7m/primogenitor/README.md) | [10.3.0](../content/com/io7m/primogenitor/com.io7m.primogenitor-10.3.0.buildspec) :white_check_mark: | [10.4.0](../content/com/io7m/primogenitor/com.io7m.primogenitor-10.4.0.buildspec) | `bin/add-new-release.sh content/com/io7m/primogenitor/com.io7m.primogenitor-10.3.0.buildspec 10.4.0` |
| <!-- 20261212112751 --> [jacoco-report-maven-plugin](../content/com/github/veithen/maven/jacoco-report-maven-plugin/README.md) | [0.5.0](../content/com/github/veithen/maven/jacoco-report-maven-plugin/jacoco-report-maven-plugin-0.5.0.buildspec) :white_check_mark: | [0.5.1](../content/com/github/veithen/maven/jacoco-report-maven-plugin/jacoco-report-maven-plugin-0.5.1.buildspec) | `bin/add-new-release.sh content/com/github/veithen/maven/jacoco-report-maven-plugin/jacoco-report-maven-plugin-0.5.0.buildspec 0.5.1` |
| <!-- 20261211164935 --> [opentelemetry-sdk](../content/io/opentelemetry/java/README.md) | [1.68.0](../content/io/opentelemetry/java/opentelemetry-sdk-1.68.0.buildspec) :white_check_mark: | [1.69.0](../content/io/opentelemetry/java/opentelemetry-sdk-1.69.0.buildspec) | `bin/add-new-release.sh content/io/opentelemetry/java/opentelemetry-sdk-1.68.0.buildspec 1.69.0` |
| <!-- 20261211150005 --> [teams4j-cards](../content/io/github/teams4j/teams4j-cards/README.md) | [0.5.1](../content/io/github/teams4j/teams4j-cards/teams4j-cards-0.5.1.buildspec) :white_check_mark: | [0.6.0](../content/io/github/teams4j/teams4j-cards/teams4j-cards-0.6.0.buildspec) | `bin/add-new-release.sh content/io/github/teams4j/teams4j-cards/teams4j-cards-0.5.1.buildspec 0.6.0` |
| <!-- 20261211123824 --> [jackrabbit-filevault](../content/org/apache/jackrabbit/filevault/README.md) | [4.3.0](../content/org/apache/jackrabbit/filevault/jackrabbit-filevault-4.3.0.buildspec) :white_check_mark: | [4.3.1](../content/org/apache/jackrabbit/filevault/jackrabbit-filevault-4.3.1.buildspec) | `bin/add-new-release.sh content/org/apache/jackrabbit/filevault/jackrabbit-filevault-4.3.0.buildspec 4.3.1` |
| <!-- 20261209012210 --> [tika](../content/org/apache/tika/README.md) | [4.2.0](../content/org/apache/tika/tika-4.2.0.buildspec) :white_check_mark: | [4.3.0](../content/org/apache/tika/tika-4.3.0.buildspec) | `bin/add-new-release.sh content/org/apache/tika/tika-4.2.0.buildspec 4.3.0` |
| <!-- 20261209012210 --> [tika](../content/org/apache/tika/README.md) | [4.2.0](../content/org/apache/tika/tika-4.2.0.buildspec) :white_check_mark: | 4.0.0 4.0.0-beta-1  | `bin/add-new-release.sh content/org/apache/tika/tika-PREV.buildspec 4.0.0 4.0.0-beta-1 ` |
| <!-- 20261208094022 --> [eforms-sdk](../content/eu/europa/ted/eforms/eforms-sdk/README.md) | [2.0.0-alpha.7](../content/eu/europa/ted/eforms/eforms-sdk/eforms-sdk-2.0.0-alpha.7.buildspec) :white_check_mark: | 1.16.1  | `bin/add-new-release.sh content/eu/europa/ted/eforms/eforms-sdk/eforms-sdk-PREV.buildspec 1.16.1 ` |
| <!-- 20261124164545 --> [org.osgi.test.parent](../content/org/osgi/test/README.md) | [1.3.0](../content/org/osgi/test/osgi-test-1.3.0.buildspec) :white_check_mark: | [1.4.0](../content/org/osgi/test/osgi-test-1.4.0.buildspec) | `bin/add-new-release.sh content/org/osgi/test/osgi-test-1.3.0.buildspec 1.4.0` |
| <!-- 20261110140153 --> [amoro-parent](../content/org/apache/amoro/README.md) | [0.8.1-incubating](../content/org/apache/amoro/amoro-0.8.1-incubating.buildspec) :white_check_mark: | [0.9.0-incubating](../content/org/apache/amoro/amoro-0.9.0-incubating.buildspec) | `bin/add-new-release.sh content/org/apache/amoro/amoro-0.8.1-incubating.buildspec 0.9.0-incubating` |
| <!-- 20261102131054 --> [jfoundry-parent](../content/io/github/xfoundries/README.md) | [1.4.0](../content/io/github/xfoundries/jfoundry-1.4.0.buildspec) :white_check_mark: | [1.7.0](../content/io/github/xfoundries/jfoundry-1.7.0.buildspec) | `bin/add-new-release.sh content/io/github/xfoundries/jfoundry-1.4.0.buildspec 1.7.0` |
| <!-- 20261102131054 --> [jfoundry-parent](../content/io/github/xfoundries/README.md) | [1.4.0](../content/io/github/xfoundries/jfoundry-1.4.0.buildspec) :white_check_mark: | 1.6.0 1.5.0  | `bin/add-new-release.sh content/io/github/xfoundries/jfoundry-PREV.buildspec 1.6.0 1.5.0 ` |
| <!-- 20261102102249 --> [hop](../content/org/apache/hop/README.md) | [2.19.0](../content/org/apache/hop/hop-2.19.0.buildspec) :white_check_mark: | [2.20.0](../content/org/apache/hop/hop-2.20.0.buildspec) | `bin/add-new-release.sh content/org/apache/hop/hop-2.19.0.buildspec 2.20.0` |
<!-- END GENERATED ADD OK -->

Apache Release Candidate in Staging https://repository.apache.org
-----------------------------------------------------------------

<!-- BEGIN GENERATED ADD STAGING -->
|    | artifactId | from | to | command |
| -- | ---------- | ---- | -- | ------- |
| <!-- 20261127193854 --> [:mailbox:](https://lists.apache.org/list?dev@jspwiki.apache.org:lte=1M:VOTE) | [jspwiki-builder](../content/org/apache/jspwiki/README.md) | [3.0.1](../content/org/apache/jspwiki/jspwiki-3.0.1.buildspec) :warning: | [3.0.2](../content/org/apache/jspwiki/jspwiki-3.0.2.buildspec)  | `bin/add-new-release.sh content/org/apache/jspwiki/jspwiki-3.0.1.buildspec 3.0.2 staging` |
| <!-- 20261125042910 --> [:mailbox:](https://lists.apache.org/list?dev@paimon.apache.org:lte=1M:VOTE) | [paimon-parent](../content/org/apache/paimon/README.md) | [2.0.0](../content/org/apache/paimon/paimon-parent-2.0.0.buildspec) :warning: | [2.2.0](../content/org/apache/paimon/paimon-parent-2.2.0.buildspec)  | `bin/add-new-release.sh content/org/apache/paimon/paimon-parent-2.0.0.buildspec 2.2.0 staging` |
| <!-- 20261122140852 --> [:mailbox:](https://lists.apache.org/list?dev@jena.apache.org:lte=1M:VOTE) | [jena](../content/org/apache/jena/jena/README.md) | [6.3.0](../content/org/apache/jena/jena/jena-6.3.0.buildspec) :white_check_mark: | [6.4.0](../content/org/apache/jena/jena/jena-6.4.0.buildspec)  | `bin/add-new-release.sh content/org/apache/jena/jena/jena-6.3.0.buildspec 6.4.0 staging` |
| <!-- 20261109143846 --> [:mailbox:](https://lists.apache.org/list?dev@qpid.apache.org:lte=1M:VOTE) | [protonj2-parent](../content/org/apache/qpid/protonj2/README.md) | [1.5.0](../content/org/apache/qpid/protonj2/protonj2-1.5.0.buildspec) :white_check_mark: | [1.6.0](../content/org/apache/qpid/protonj2/protonj2-1.6.0.buildspec)  | `bin/add-new-release.sh content/org/apache/qpid/protonj2/protonj2-1.5.0.buildspec 1.6.0 staging` |
| <!-- 20261101202831 --> [:mailbox:](https://lists.apache.org/list?dev@wicket.apache.org:lte=1M:VOTE) | [wicket-parent](../content/org/apache/wicket/README.md) | [11.0.0](../content/org/apache/wicket/wicket-parent-11.0.0.buildspec) :white_check_mark: | [11.1.0](../content/org/apache/wicket/wicket-parent-11.1.0.buildspec)  | `bin/add-new-release.sh content/org/apache/wicket/wicket-parent-11.0.0.buildspec 11.1.0 staging` |
| <!-- 20261029001013 --> [:mailbox:](https://lists.apache.org/list?dev@pinot.apache.org:lte=1M:VOTE) | [pinot](../content/org/apache/pinot/README.md) | [1.6.0](../content/org/apache/pinot/pinot-1.6.0.buildspec) :warning: | [1.6.1](../content/org/apache/pinot/pinot-1.6.1.buildspec)  | `bin/add-new-release.sh content/org/apache/pinot/pinot-1.6.0.buildspec 1.6.1 staging` |
| <!-- 20261028212002 --> [:mailbox:](https://lists.apache.org/list?dev@sshd.apache.org:lte=1M:VOTE) | [sshd](../content/org/apache/sshd/README.md) | [3.0.0-M7](../content/org/apache/sshd/sshd-3.0.0-M7.buildspec) :white_check_mark: | [3.0.0-M8](../content/org/apache/sshd/sshd-3.0.0-M8.buildspec)  | `bin/add-new-release.sh content/org/apache/sshd/sshd-3.0.0-M7.buildspec 3.0.0-M8 staging` |
| <!-- 20261019064845 --> [:mailbox:](https://lists.apache.org/list?dev@maven.apache.org:lte=1M:VOTE) | [maven-archiver](../content/org/apache/maven/shared/maven-archiver/README.md) | [4.0.0-beta-6](../content/org/apache/maven/shared/maven-archiver/maven-archiver-4.0.0-beta-6.buildspec) :white_check_mark: | [4.0.0-beta-7](../content/org/apache/maven/shared/maven-archiver/maven-archiver-4.0.0-beta-7.buildspec)  | `bin/add-new-release.sh content/org/apache/maven/shared/maven-archiver/maven-archiver-4.0.0-beta-6.buildspec 4.0.0-beta-7 staging` |
| <!-- 20260427075208 --> [:mailbox:](https://lists.apache.org/list?dev@ignite.apache.org:lte=1M:VOTE) | [apache-ignite](../content/org/apache/ignite/README.md) | [2.18.0](../content/org/apache/ignite/ignite-2.18.0.buildspec) :warning: [:memo:](https://github.com/apache/ignite/pull/12982) | [3.0.0-alpha5](../content/org/apache/ignite/ignite-3.0.0-alpha5.buildspec)  | `bin/add-new-release.sh content/org/apache/ignite/ignite-2.18.0.buildspec 3.0.0-alpha5 staging` |
| <!-- 20251128133200 --> [:mailbox:](https://lists.apache.org/list?dev@hugegraph.apache.org:lte=1M:VOTE) | [hugegraph](../content/org/apache/hugegraph/README.md) | [1.7.0](../content/org/apache/hugegraph/hugegraph-1.7.0.buildspec) :warning: | [1.8.0](../content/org/apache/hugegraph/hugegraph-1.8.0.buildspec)  | `bin/add-new-release.sh content/org/apache/hugegraph/hugegraph-1.7.0.buildspec 1.8.0 staging` |
| <!-- 20241207223709 --> [:mailbox:](https://lists.apache.org/list?dev@royale.apache.org:lte=1M:VOTE) | [royale-typedefs-parent](../content/org/apache/royale/typedefs/README.md) | [0.9.12](../content/org/apache/royale/typedefs/royale-typedefs-0.9.12.buildspec) :warning: | [1.0.0](../content/org/apache/royale/typedefs/royale-typedefs-1.0.0.buildspec)  | `bin/add-new-release.sh content/org/apache/royale/typedefs/royale-typedefs-0.9.12.buildspec 1.0.0 staging` |
| <!-- 20241207223516 --> [:mailbox:](https://lists.apache.org/list?dev@royale.apache.org:lte=1M:VOTE) | [royale-framework-parent](../content/org/apache/royale/framework/README.md) | [0.9.12](../content/org/apache/royale/framework/royale-framework-0.9.12.buildspec) :warning: | [1.0.0](../content/org/apache/royale/framework/royale-framework-1.0.0.buildspec)  | `bin/add-new-release.sh content/org/apache/royale/framework/royale-framework-0.9.12.buildspec 1.0.0 staging` |
| <!-- 20241207221427 --> [:mailbox:](https://lists.apache.org/list?dev@royale.apache.org:lte=1M:VOTE) | [compiler](../content/org/apache/royale/compiler/README.md) | [0.9.12](../content/org/apache/royale/compiler/royale-compiler-0.9.12.buildspec) :warning: | [1.0.0](../content/org/apache/royale/compiler/royale-compiler-1.0.0.buildspec)  | `bin/add-new-release.sh content/org/apache/royale/compiler/royale-compiler-0.9.12.buildspec 1.0.0 staging` |
| <!-- 20240611181005 --> [:mailbox:](https://lists.apache.org/list?dev@maven.apache.org:lte=1M:VOTE) | [maven-shared-resources](../content/org/apache/maven/shared/maven-shared-resources/README.md) | [6](../content/org/apache/maven/shared/maven-shared-resources/maven-shared-resources-6.buildspec) :white_check_mark: | [7](../content/org/apache/maven/shared/maven-shared-resources/maven-shared-resources-7.buildspec)  | `bin/add-new-release.sh content/org/apache/maven/shared/maven-shared-resources/maven-shared-resources-6.buildspec 7 staging` |
<!-- END GENERATED ADD STAGING -->

New Release of non-Reproducible Previous
----------------------------------------

<!-- BEGIN GENERATED ADD KO -->
| artifactId | from | to | command |
| ---------- | ---- | -- | ------- |
| <!-- 20261213150839 --> [dependency-check-parent](../content/org/owasp/dependency-check/README.md) | [13.0.0](../content/org/owasp/dependency-check/dependency-check-13.0.0.buildspec) :warning: | [13.1.0](../content/org/owasp/dependency-check/dependency-check-13.1.0.buildspec) | `bin/add-new-release.sh content/org/owasp/dependency-check/dependency-check-13.0.0.buildspec 13.1.0` |
| <!-- 20261212123332 --> [legend-engine](../content/org/finos/legend/engine/README.md) | [4.71.1](../content/org/finos/legend/engine/legend-engine-4.71.1.buildspec) :warning: [:memo:](https://github.com/finos/legend-engine/pull/1337#issuecomment-1508509457) | [5.6.0](../content/org/finos/legend/engine/legend-engine-5.6.0.buildspec) | `bin/add-new-release.sh content/org/finos/legend/engine/legend-engine-4.71.1.buildspec 5.6.0` |
| <!-- 20261211204257 --> [lz4-java](../content/at/yawk/lz4/lz4-java/README.md) | [1.12.1](../content/at/yawk/lz4/lz4-java/lz4-java-1.12.1.buildspec) :warning: | [1.16.0](../content/at/yawk/lz4/lz4-java/lz4-java-1.16.0.buildspec) | `bin/add-new-release.sh content/at/yawk/lz4/lz4-java/lz4-java-1.12.1.buildspec 1.16.0` |
| <!-- 20261211101356 --> [git-commit-id-maven-plugin](../content/io/github/git-commit-id/README.md) | [9.0.0](../content/io/github/git-commit-id/git-commit-id-maven-plugin-9.0.0.buildspec) :x: | [10.1.0](../content/io/github/git-commit-id/git-commit-id-maven-plugin-10.1.0.buildspec) | `bin/add-new-release.sh content/io/github/git-commit-id/git-commit-id-maven-plugin-9.0.0.buildspec 10.1.0` |
| <!-- 20261211093832 --> [langchain4j](../content/dev/langchain4j/README.md) | [1.24.1](../content/dev/langchain4j/langchain4j-1.24.1.buildspec) :warning: | [1.25.0](../content/dev/langchain4j/langchain4j-1.25.0.buildspec) | `bin/add-new-release.sh content/dev/langchain4j/langchain4j-1.24.1.buildspec 1.25.0` |
| <!-- 20261206184751 --> [jakarta.activation-api](../content/jakarta/activation/jakarta.activation-api/README.md) | [2.2.0-M2](../content/jakarta/activation/jakarta.activation-api/jakarta.activation-api-2.2.0-M2.buildspec) :warning: | [2.2.0-M3](../content/jakarta/activation/jakarta.activation-api/jakarta.activation-api-2.2.0-M3.buildspec) | `bin/add-new-release.sh content/jakarta/activation/jakarta.activation-api/jakarta.activation-api-2.2.0-M2.buildspec 2.2.0-M3` |
| <!-- 20261202150547 --> [camel](../content/org/apache/camel/camel/README.md) | [4.21.0](../content/org/apache/camel/camel/camel-4.21.0.buildspec) :warning: | [4.24.0](../content/org/apache/camel/camel/camel-4.24.0.buildspec) | `bin/add-new-release.sh content/org/apache/camel/camel/camel-4.21.0.buildspec 4.24.0` |
| <!-- 20261201025857 --> [arthas-all](../content/com/taobao/arthas/README.md) | [4.1.0](../content/com/taobao/arthas/arthas-4.1.0.buildspec) :warning: [:memo:](https://github.com/alibaba/arthas/pull/3001) | [4.3.6](../content/com/taobao/arthas/arthas-4.3.6.buildspec) | `bin/add-new-release.sh content/com/taobao/arthas/arthas-4.1.0.buildspec 4.3.6` |
| <!-- 20261125042910 --> [paimon-parent](../content/org/apache/paimon/README.md) | [2.0.0](../content/org/apache/paimon/paimon-parent-2.0.0.buildspec) :warning: | [2.1.1](../content/org/apache/paimon/paimon-parent-2.1.1.buildspec) | `bin/add-new-release.sh content/org/apache/paimon/paimon-parent-2.0.0.buildspec 2.1.1` |
| <!-- 20261124171829 --> [zookeeper](../content/org/apache/zookeeper/README.md) | [3.9.7](../content/org/apache/zookeeper/zookeeper-3.9.7.buildspec) :warning: | [3.10.0](../content/org/apache/zookeeper/zookeeper-3.10.0.buildspec) | `bin/add-new-release.sh content/org/apache/zookeeper/zookeeper-3.9.7.buildspec 3.10.0` |
| <!-- 20261123094256 --> [swagger-ui](../content/org/webjars/swagger-ui/README.md) | [5.32.11](../content/org/webjars/swagger-ui/swagger-ui-5.32.11.buildspec) :x: [:memo:](https://github.com/webjars/swagger-ui/issues/212) | [5.36.0](../content/org/webjars/swagger-ui/swagger-ui-5.36.0.buildspec) | `bin/add-new-release.sh content/org/webjars/swagger-ui/swagger-ui-5.32.11.buildspec 5.36.0` |
| <!-- 20261121105757 --> [plotsquared-bukkit](../content/com/intellectualsites/plotsquared/plotsquared-bukkit/README.md) | [7.5.4](../content/com/intellectualsites/plotsquared/plotsquared-bukkit/plotsquared-7.5.4.buildspec) :x: | [7.6.1](../content/com/intellectualsites/plotsquared/plotsquared-bukkit/plotsquared-7.6.1.buildspec) | `bin/add-new-release.sh content/com/intellectualsites/plotsquared/plotsquared-bukkit/plotsquared-7.5.4.buildspec 7.6.1` |
| <!-- 20261119000828 --> [opentelemetry-instrumentation-api](../content/io/opentelemetry/instrumentation/README.md) | [2.27.0](../content/io/opentelemetry/instrumentation/opentelemetry-2.27.0.buildspec) :warning: | [2.34.0](../content/io/opentelemetry/instrumentation/opentelemetry-2.34.0.buildspec) | `bin/add-new-release.sh content/io/opentelemetry/instrumentation/opentelemetry-2.27.0.buildspec 2.34.0` |
| <!-- 20261114123358 --> [project](../content/org/glassfish/mq/README.md) | [6.9.0](../content/org/glassfish/mq/openmq-6.9.0.buildspec) :warning: | [6.10.0](../content/org/glassfish/mq/openmq-6.10.0.buildspec) | `bin/add-new-release.sh content/org/glassfish/mq/openmq-6.9.0.buildspec 6.10.0` |
| <!-- 20261108204003 --> [glassfish-parent](../content/org/glassfish/main/README.md) | [9.0.0-M2](../content/org/glassfish/main/glassfish-9.0.0-M2.buildspec) :x: [:memo:](https://github.com/eclipse-ee4j/glassfish/issues/24615#issuecomment-3850537179) | [9.0.0-M4](../content/org/glassfish/main/glassfish-9.0.0-M4.buildspec) | `bin/add-new-release.sh content/org/glassfish/main/glassfish-9.0.0-M2.buildspec 9.0.0-M4` |
| <!-- 20261016003108 --> [trino-root](../content/io/trino/README.md) | [477](../content/io/trino/trino-477.buildspec) :warning: | [484](../content/io/trino/trino-484.buildspec) | `bin/add-new-release.sh content/io/trino/trino-477.buildspec 484` |
| <!-- 20261013160846 --> [parent](../content/org/apache/sis/README.md) | [1.3](../content/org/apache/sis/parent-1.3.buildspec) :warning: [:memo:](https://github.com/apache/sis/pull/36) | [1.7](../content/org/apache/sis/parent-1.7.buildspec) | `bin/add-new-release.sh content/org/apache/sis/parent-1.3.buildspec 1.7` |
| <!-- 20261010092404 --> [com.io7m.xstructural](../content/com/io7m/xstructural/README.md) | [2.1.0](../content/com/io7m/xstructural/com.io7m.xstructural-2.1.0.buildspec) :warning: | [3.0.0-beta0003](../content/com/io7m/xstructural/com.io7m.xstructural-3.0.0-beta0003.buildspec) | `bin/add-new-release.sh content/com/io7m/xstructural/com.io7m.xstructural-2.1.0.buildspec 3.0.0-beta0003` |
| <!-- 20260907071444 --> [plc4x-parent](../content/org/apache/plc4x/plc4x/README.md) | [0.13.1](../content/org/apache/plc4x/plc4x/plc4x-0.13.1.buildspec) :warning: [:memo:](https://github.com/apache/plc4x/pull/2407) | [1.0.0](../content/org/apache/plc4x/plc4x/plc4x-1.0.0.buildspec) | `bin/add-new-release.sh content/org/apache/plc4x/plc4x/plc4x-0.13.1.buildspec 1.0.0` |
| <!-- 20260629072316 --> [io.wcm.wcm.ui.granite](../content/io/wcm/io.wcm.wcm/ui/granite/README.md) | [1.9.12](../content/io/wcm/io.wcm.wcm/ui/granite/wcm-ui-granite-1.9.12.buildspec) :warning: | [1.12.0](../content/io/wcm/io.wcm.wcm/ui/granite/wcm-ui-granite-1.12.0.buildspec) | `bin/add-new-release.sh content/io/wcm/io.wcm.wcm/ui/granite/wcm-ui-granite-1.9.12.buildspec 1.12.0` |
| <!-- 20260603202213 --> [jquery-ui](../content/org/webjars/jquery-ui/README.md) | [1.14.2](../content/org/webjars/jquery-ui/jquery-ui-1.14.2.buildspec) :x: | [1.14.2+1](../content/org/webjars/jquery-ui/jquery-ui-1.14.2+1.buildspec) | `bin/add-new-release.sh content/org/webjars/jquery-ui/jquery-ui-1.14.2.buildspec 1.14.2+1` |
| <!-- 20251022112208 --> [flexmonster](../content/org/webjars/flexmonster/README.md) | [2.9.107](../content/org/webjars/flexmonster/flexmonster-2.9.107.buildspec) :x: | [2.9.114-1](../content/org/webjars/flexmonster/flexmonster-2.9.114-1.buildspec) | `bin/add-new-release.sh content/org/webjars/flexmonster/flexmonster-2.9.107.buildspec 2.9.114-1` |
<!-- END GENERATED ADD KO -->

### Newest not Reproducible

or maybe Reproducible but we were not able to reproduce...

<!-- BEGIN GENERATED NEWEST NOT REPRODUCIBLE -->
| artifactId | newest |
| ---------- | ------ |
| <!-- 20261214062435 --> [kubernetes-client-project](../content/io/fabric8/kubernetes-client/README.md) | 8.0.0 :warning: |
| <!-- 20261211213745 --> [efx-toolkit-java](../content/eu/europa/ted/eforms/efx-toolkit-java/README.md) | 2.0.0-alpha.12 :warning: |
| <!-- 20261211204300 --> [mybatis](../content/org/mybatis/mybatis/README.md) | 3.6.0 :warning: |
| <!-- 20261211160900 --> [hibernate-core](../content/org/hibernate/orm/hibernate-core/README.md) | 8.0.0.CR3 :warning: |
| <!-- 20261210230320 --> [bundlebee](../content/io/yupiik/bundlebee/README.md) | 2.0.0 :warning: |
| <!-- 20261210160354 --> [maven-resolver](../content/org/apache/maven/resolver/maven-resolver/README.md) | 2.0.27 :warning: |
| <!-- 20261210160353 --> [maven](../content/org/apache/maven/maven/README.md) | 4.0.0-rc-7 :warning: |
| <!-- 20261209213749 --> [avaje-metrics-parent](../content/io/avaje/metrics/README.md) | 10.5 :warning: |
| <!-- 20261209161943 --> [quarkus-project](../content/io/quarkus/README.md) | 4.0.2 :warning: |
| <!-- 20261204214648 --> [clojure](../content/org/clojure/README.md) | 1.13.0-alpha12 :warning: [:memo:](https://clojure.atlassian.net/browse/CLJ-2959) |
| <!-- 20261204102714 --> [jetty-project](../content/org/eclipse/jetty/jetty-project/README.md) | 12.1.16 :warning: |
| <!-- 20261204080829 --> [jdplus-main](../content/eu/europa/ec/joinup/sat/jdplus-main/README.md) | 3.10.0 :warning: |
| <!-- 20261202111243 --> [scg-base](../content/io/telicent/smart-caches/graph/scg-base/README.md) | 1.2.9 :warning: |
| <!-- 20261202100438 --> [rdf-abac](../content/io/telicent/jena/rdf-abac/README.md) | 4.2.5 :warning: |
| <!-- 20261130212315 --> [jpmml-evaluator](../content/org/jpmml/jpmml-evaluator/README.md) | 1.7.9 :warning: |
| <!-- 20261128204245 --> [jpmml-transpiler](../content/org/jpmml/jpmml-transpiler/README.md) | 1.5.2 :warning: |
| <!-- 20261127193854 --> [jspwiki-builder](../content/org/apache/jspwiki/README.md) | 3.0.1 :warning: |
| <!-- 20261127192327 --> [jpmml-model](../content/org/jpmml/jpmml-model/README.md) | 1.7.9 :warning: [:memo:](https://github.com/jpmml/jpmml-model/issues/42) |
| <!-- 20261127124714 --> [openfasttrace](../content/org/itsallcode/openfasttrace/README.md) | 4.12.1 :warning: |
| <!-- 20261127112440 --> [junit-bom](../content/org/junit/junit5/README.md) | 6.2.0-M1 :warning: |
| <!-- 20261126220756 --> [mockito-core](../content/org/mockito/mockito-core/README.md) | 5.25.0 :warning: |
| <!-- 20261126140032 --> [karaf](../content/org/apache/karaf/karaf/README.md) | 4.5.0 :warning: |
| <!-- 20261126123418 --> [nifi](../content/org/apache/nifi/nifi/README.md) | 2.13.0 :warning: |
| <!-- 20261125081808 --> [jdplus-benchmarking](../content/eu/europa/ec/joinup/sat/jdplus-benchmarking/README.md) | 2.3.0 :warning: |
| <!-- 20261118125342 --> [convex](../content/world/convex/README.md) | 0.8.20 :warning: |
| <!-- 20261118121740 --> [gwt-commons-lang3](../content/de/knightsoft-net/gwt-commons-lang3/README.md) | 3.22.0-0 :warning: |
| <!-- 20261118000933 --> [font-awesome](../content/org/webjars/font-awesome/README.md) | 7.3.0 :x: |
| <!-- 20261114195407 --> [klass](../content/cool/klass/README.md) | 0.7.0 :warning: |
| <!-- 20261110130330 --> [yupiik-tools-maven-plugin-parent](../content/io/yupiik/maven/plugin/README.md) | 1.3.1 :warning: |
| <!-- 20261109210800 --> [jandex-parent](../content/io/smallrye/jandex/README.md) | 3.6.1 :warning: |
| <!-- 20261108133249 --> [toolbox](../content/eu/maveniverse/maven/toolbox/README.md) | 0.16.2 :warning: |
| <!-- 20261107025902 --> [dubbo](../content/org/apache/dubbo/README.md) | 3.3.7 :warning: |
| <!-- 20261104090805 --> [eforms-sdk-analyzer](../content/eu/europa/ted/eforms/eforms-sdk-analyzer/README.md) | 1.16.1 :warning: |
| <!-- 20261104052745 --> [jpmml-sklearn](../content/org/jpmml/jpmml-sklearn/README.md) | 1.9.42 :warning: |
| <!-- 20261103180845 --> [avaje-prisms-parent](../content/io/avaje/prisms/README.md) | 2.2 :warning: |
| <!-- 20261102123029 --> [syncope](../content/org/apache/syncope/README.md) | 4.1.4 :warning: |
| <!-- 20261031092425 --> [jreleaser](../content/org/jreleaser/README.md) | 1.27.0 :warning: |
| <!-- 20261030202146 --> [jpmml-statsmodels](../content/org/jpmml/jpmml-statsmodels/README.md) | 1.3.14 :warning: |
| <!-- 20261030061929 --> [ozone-main](../content/org/apache/ozone/README.md) | 2.2.2 :warning: |
| <!-- 20261029153822 --> [javabean-tester](../content/com/github/hazendaz/javabean-tester/README.md) | 2.13.0 :warning: |
| <!-- 20261029001013 --> [pinot](../content/org/apache/pinot/README.md) | 1.6.0 :warning: |
| <!-- 20261028195250 --> [jpmml-python](../content/org/jpmml/jpmml-python/README.md) | 1.3.22 :warning: |
| <!-- 20261026091033 --> [pulsar](../content/org/apache/pulsar/README.md) | 5.0.1 :warning: |
| <!-- 20261020184759 --> [jpmml-h2o](../content/org/jpmml/jpmml-h2o/README.md) | 1.3.7 :warning: |
| <!-- 20261019071846 --> [maven-jar-plugin](../content/org/apache/maven/plugins/maven-jar-plugin/README.md) | 4.0.0-beta-2 :warning: |
| <!-- 20261016065305 --> [jpmml-xgboost](../content/org/jpmml/jpmml-xgboost/README.md) | 1.9.11 :warning: |
| <!-- 20261015200341 --> [jpmml-lightgbm](../content/org/jpmml/jpmml-lightgbm/README.md) | 1.6.8 :warning: |
| <!-- 20261015171323 --> [io.wcm.caconfig.editor.root](../content/io/wcm/io.wcm.caconfig/README.md) | 1.18.0 :warning: |
| <!-- 20261014140249 --> [reload4j](../content/ch/qos/reload4j/README.md) | 1.2.27 :warning: |
| <!-- 20261014110834 --> [jpmml-converter](../content/org/jpmml/jpmml-converter/README.md) | 1.6.11 :warning: |
| <!-- 20261012044837 --> [spotbugs-maven-plugin](../content/com/github/spotbugs/spotbugs-maven-plugin/README.md) | 4.10.5.0 :warning: |
| <!-- 20261008121836 --> [jackrabbit-parent](../content/org/apache/jackrabbit/jackrabbit/README.md) | 2.23.6-beta :warning: |
| <!-- 20261006195828 --> [parent](../content/org/phoebus/README.md) | 6.0.0 :warning: |
| <!-- 20260922145701 --> [slf4j-parent](../content/org/slf4j/README.md) | 2.1.0-alpha1 :warning: |
| <!-- 20260922071851 --> [flink-kubernetes-operator-parent](../content/org/apache/flink/flink-kubernetes-operator/README.md) | 1.16.1 :warning: |
| <!-- 20260920191307 --> [psi-probe](../content/com/github/psi-probe/README.md) | 5.5.0 :warning: |
| <!-- 20260908184255 --> [acs-aem-commons](../content/com/adobe/acs/aem-commons/README.md) | 6.17.6 :warning: |
| <!-- 20260901084954 --> [jdplus-sdmx](../content/com/github/nbbrd/jdplus-sdmx/README.md) | 3.5.0 :warning: [:memo:](https://github.com/apache/netbeans-mavenutils-nbm-maven-plugin/issues/133) |
| <!-- 20260824185236 --> [hive](../content/org/apache/hive/README.md) | 4.2.1 :warning: [:memo:](https://issues.apache.org/jira/browse/HIVE-28186) |
| <!-- 20260824123503 --> [scriptingbundle-maven-plugin](../content/org/apache/sling/scriptingbundle-maven-plugin/README.md) | 0.5.4 :warning: |
| <!-- 20260822205316 --> [jpmml-sparkml](../content/org/jpmml/jpmml-sparkml/README.md) | 3.4.0 :warning: |
| <!-- 20260820212318 --> [unexepack](../content/io/github/albertus82/unexepack/README.md) | 1.1.0 :warning: |
| <!-- 20260817164403 --> [avro-toplevel](../content/org/apache/avro/README.md) | 1.12.2 :warning: |
| <!-- 20260816152516 --> [fastasyncvoxelsniper](../content/com/intellectualsites/fastasyncvoxelsniper/fastasyncvoxelsniper/README.md) | 3.2.5 :x: |
| <!-- 20260816073538 --> [tycho](../content/org/eclipse/tycho/README.md) | 5.0.4 :warning: |
| <!-- 20260814130722 --> [sdmx-dl-parent](../content/com/github/nbbrd/sdmx-dl/README.md) | 3.2.0 :warning: |
| <!-- 20260724154657 --> [systemds](../content/org/apache/systemds/README.md) | 3.4.0 :warning: |
| <!-- 20260716181142 --> [orc](../content/org/apache/orc/README.md) | 2.3.1 :warning: |
| <!-- 20260716130751 --> [mybatis-spring-boot](../content/org/mybatis/spring/boot/README.md) | 4.1.0 :warning: |
| <!-- 20260703113531 --> [jdplus-incubator](../content/eu/europa/ec/joinup/sat/jdplus-incubator/README.md) | 2.5.2 :warning: |
| <!-- 20260614224917 --> [htmlcompressor](../content/com/github/hazendaz/htmlcompressor/README.md) | 2.4.1 :warning: |
| <!-- 20260611192538 --> [commons-daemon](../content/org/apache/commons/commons-daemon/README.md) | 1.6.1 :warning: |
| <!-- 20260608105512 --> [jakartaee-api-parent](../content/org/apache/tomee/jakartaee-api/README.md) | 11.0.0-M1 :warning: |
| <!-- 20260602174153 --> [org.apache.sling.feature.launcher](../content/org/apache/sling/org.apache.sling.feature.launcher/README.md) | 1.3.6 :warning: |
| <!-- 20260531180545 --> [com.io7m.certusine](../content/com/io7m/certusine/README.md) | 4.0.0-beta0004 :warning: |
| <!-- 20260509153514 --> [com.io7m.jade](../content/com/io7m/jade/README.md) | 1.1.0 :warning: |
| <!-- 20260509133319 --> [com.io7m.medrina](../content/com/io7m/medrina/README.md) | 1.1.0 :warning: |
| <!-- 20260503153112 --> [com.io7m.wendover](../content/com/io7m/wendover/README.md) | 1.1.1 :warning: |
| <!-- 20260501183711 --> [com.io7m.jbssio](../content/com/io7m/jbssio/README.md) | 4.0.0 :warning: |
| <!-- 20260427075208 --> [apache-ignite](../content/org/apache/ignite/README.md) | 2.18.0 :warning: [:memo:](https://github.com/apache/ignite/pull/12982) |
| <!-- 20260425180713 --> [com.io7m.calino](../content/com/io7m/calino/README.md) | 1.0.0 :warning: |
| <!-- 20260425140851 --> [com.io7m.quarrel](../content/com/io7m/quarrel/README.md) | 1.8.1 :warning: |
| <!-- 20260408152748 --> [mybatis-generator](../content/org/mybatis/generator/README.md) | 2.0.0 :warning: |
| <!-- 20260323120711 --> [fediz](../content/org/apache/cxf/fediz/README.md) | 1.7.2 :warning: |
| <!-- 20260320142559 --> [apache-rat-project](../content/org/apache/rat/README.md) | 0.18 :warning: [:memo:](https://issues.apache.org/jira/browse/RAT-536) |
| <!-- 20260318202349 --> [commons-net](../content/org/apache/commons/net/README.md) | 3.13.0 :warning: |
| <!-- 20260309133844 --> [org.apache.sling.starter](../content/org/apache/sling/org.apache.sling.starter/README.md) | 14 :warning: |
| <!-- 20260228122655 --> [org.apache.sling.models.impl](../content/org/apache/sling/org.apache.sling.models.impl/README.md) | 2.0.2 :warning: |
| <!-- 20260223090309 --> [org.apache.sling.pipes](../content/org/apache/sling/org.apache.sling.pipes/README.md) | 4.5.2 :warning: [:memo:](https://github.com/apache/sling-org-apache-sling-pipes/pull/20) |
| <!-- 20260207133315 --> [com.io7m.ervilla](../content/com/io7m/ervilla/README.md) | 1.1.0 :warning: |
| <!-- 20260205185517 --> [jpmml-codemodel](../content/org/jpmml/jpmml-codemodel/README.md) | 1.2.2 :warning: |
| <!-- 20260205180917 --> [jpmml-r](../content/org/jpmml/jpmml-r/README.md) | 1.7.9 :warning: |
| <!-- 20260108121527 --> [com.io7m.verona](../content/com/io7m/verona/README.md) | 1.1.0 :warning: |
| <!-- 20260106215513 --> [commons-pool2](../content/org/apache/commons/commons-pool2/README.md) | 2.13.1 :warning: |
| <!-- 20260104100712 --> [com.io7m.seltzer](../content/com/io7m/seltzer/README.md) | 1.3.0 :warning: |
| <!-- 20251230192514 --> [test.check](../content/org/clojure/test.check/README.md) | 1.1.3 :warning: |
| <!-- 20251222125523 --> [com.io7m.jsamplebuffer](../content/com/io7m/jsamplebuffer/README.md) | 1.0.1 :warning: |
| <!-- 20251215100318 --> [paapi5-java-sdk](../content/net/osslabz/paapi5-java-sdk/README.md) | 1.2.5 :x: |
| <!-- 20251210155324 --> [com.io7m.dixmont](../content/com/io7m/dixmont/README.md) | 3.1.0 :warning: |
| <!-- 20251207221548 --> [commons-text](../content/org/apache/commons/commons-text/README.md) | 1.15.0 :warning: |
| <!-- 20251130174727 --> [com.io7m.looseleaf](../content/com/io7m/looseleaf/README.md) | 4.0.0 :warning: |
| <!-- 20251128133200 --> [hugegraph](../content/org/apache/hugegraph/README.md) | 1.7.0 :warning: |
| <!-- 20251024120236 --> [com.io7m.cardant](../content/com/io7m/cardant/README.md) | 1.0.0-beta0002 :x: |
| <!-- 20250923122249 --> [jaxb-parent](../content/org/glassfish/jaxb/README.md) | 4.0.6 :warning: |
| <!-- 20250919111500 --> [jakarta.mail-api](../content/jakarta/mail/jakarta.mail-api/README.md) | 2.2.0-M1 :warning: |
| <!-- 20250912154637 --> [cellar](../content/org/apache/karaf/cellar/README.md) | 4.4.8 :warning: [:memo:](https://github.com/apache/karaf-cellar/pull/153) |
| <!-- 20250911141308 --> [angus-activation-project](../content/org/eclipse/angus/activation/README.md) | 2.1.0-M1 :warning: |
| <!-- 20250707085541 --> [java-sql-parent](../content/com/github/nbbrd/java-sql-util/README.md) | 1.0.7 :warning: |
| <!-- 20250628075449 --> [drill-root](../content/org/apache/drill/README.md) | 1.22.0 :warning: |
| <!-- 20250603145335 --> [io.takari.incrementalbuild](../content/io/takari/incrementalbuild/README.md) | 1.0.4 :warning: |
| <!-- 20250522194000 --> [com.io7m.gtyrell](../content/com/io7m/gtyrell/README.md) | 4.0.1 :warning: |
| <!-- 20250519085748 --> [org.apache.sling.feature.cpconverter](../content/org/apache/sling/org.apache.sling.feature.cpconverter/README.md) | 1.3.10 :warning: |
| <!-- 20250519063835 --> [org.apache.sling.distribution.core](../content/org/apache/sling/org.apache.sling.distribution.core/README.md) | 0.7.4 :warning: |
| <!-- 20250508083646 --> [org.apache.sling.scripting.sightly.testing](../content/org/apache/sling/org.apache.sling.scripting.sightly.testing/README.md) | 1.0.40-1.4.0 :warning: |
| <!-- 20250507175507 --> [com.io7m.mime2045](../content/com/io7m/mime2045/README.md) | 1.2.0 :warning: |
| <!-- 20250503162925 --> [com.io7m.trasco](../content/com/io7m/trasco/README.md) | 3.1.1 :warning: |
| <!-- 20250331033615 --> [aspectj-maven-plugin](../content/dev/aspectj/aspectj-maven-plugin/README.md) | 1.14.1 :warning: |
| <!-- 20250325094930 --> [camel-k-runtime-project](../content/org/apache/camel/camel-k-runtime/README.md) | 3.15.3 :warning: |
| <!-- 20250323131510 --> [packager-maven-plugin](../content/org/jpmml/packager-maven-plugin/README.md) | 1.1.0 :warning: |
| <!-- 20250226101218 --> [baremaps](../content/org/apache/baremaps/README.md) | 0.8.2 :warning: [:memo:](https://github.com/apache/incubator-baremaps/pull/951) |
| <!-- 20250217124403 --> [winrm](../content/org/sentrysoftware/winrm/README.md) | 1.1.01 :warning: |
| <!-- 20250214132638 --> [commons-vfs2](../content/org/apache/commons/commons-vfs2/README.md) | 2.10.0 :warning: |
| <!-- 20250203233329 --> [axiom](../content/org/apache/ws/commons/axiom/README.md) | 2.0.0 :warning: |
| <!-- 20250201215052 --> [ftpserver-parent](../content/org/apache/mina/ftpserver/README.md) | 1.2.1 :warning: |
| <!-- 20250103195806 --> [ldapchai](../content/com/github/ldapchai/README.md) | 0.8.7 :warning: |
| <!-- 20241207223709 --> [royale-typedefs-parent](../content/org/apache/royale/typedefs/README.md) | 0.9.12 :warning: |
| <!-- 20241207223516 --> [royale-framework-parent](../content/org/apache/royale/framework/README.md) | 0.9.12 :warning: |
| <!-- 20241207221427 --> [compiler](../content/org/apache/royale/compiler/README.md) | 0.9.12 :warning: |
| <!-- 20240916091231 --> [io.wcm.wcm.ui.clientlibs](../content/io/wcm/io.wcm.wcm/ui/clientlibs/README.md) | 1.4.0 :warning: |
| <!-- 20240728141824 --> [object-size](../content/com/github/marschall/object-size/README.md) | 1.0.0 :warning: |
| <!-- 20240627192818 --> [commons-email2-parent](../content/org/apache/commons/email2/README.md) | 2.0.0-M1 :warning: |
| <!-- 20240609233725 --> [javacan](../content/tel/schich/javacan/README.md) | 3.4.0 :x: |
| <!-- 20240603092651 --> [commons-jcs3](../content/org/apache/commons/commons-jcs3/README.md) | 3.2.1 :warning: [:memo:](https://github.com/apache/commons-jcs/commit/61661616d8cb586bc41c0bea5cd3a206ba0ec94d) |
| <!-- 20240524153720 --> [com.io7m.sunburst](../content/com/io7m/sunburst/README.md) | 0.0.7 :warning: |
| <!-- 20240522202533 --> [com.io7m.idstore](../content/com/io7m/idstore/README.md) | 2.0.1 :warning: |
| <!-- 20240510194112 --> [com.io7m.cedarbridge](../content/com/io7m/cedarbridge/README.md) | 2.0.0 :warning: [:memo:](https://github.com/io7m-com/cedarbridge/issues/62) |
| <!-- 20240510171359 --> [com.io7m.jsx](../content/com/io7m/jsx/README.md) | 4.0.0 :warning: |
| <!-- 20240509124549 --> [paimon-shade](../content/org/apache/paimon/shade/README.md) | 0.8.0 :warning: [:memo:](https://github.com/apache/incubator-paimon-shade/pull/18) |
| <!-- 20240506065040 --> [batchee](../content/org/apache/batchee/README.md) | 2.0.0 :warning: |
| <!-- 20240503123932 --> [org.apache.sling.rewriter](../content/org/apache/sling/org.apache.sling.rewriter/README.md) | 1.4.4 :warning: [:memo:](https://github.com/apache/sling-org-apache-sling-rewriter/pull/14) |
| <!-- 20240501164724 --> [turbine-webapp-6.0](../content/org/apache/turbine/turbine-webapp-6.0/README.md) | 3.0.0 :warning: |
| <!-- 20240312215350 --> [cdevents-sdk-java](../content/dev/cdevents/cdevents-sdk-java/README.md) | 0.3.1 :x: |
| <!-- 20240122143033 --> [org.apache.sling.feature.extension.unpack](../content/org/apache/sling/org.apache.sling.feature.extension.unpack/README.md) | 0.4.0 :warning: |
| <!-- 20240118001405 --> [scimple](../content/org/apache/directory/scimple/README.md) | 1.0.0-M1 :warning: |
| <!-- 20231109041226 --> [org.apache.sling.cms](../content/org/apache/sling/org.apache.sling.cms/README.md) | 1.1.8 :warning: |
| <!-- 20230818102937 --> [microservice-security-autoconfiguration](../content/io/dwpbank/movewp3/microservice-security-autoconfiguration/README.md) | 3.0.2 :warning: [:memo:](https://github.com/movewp3/microservice-security-autoconfiguration/pull/19) |
| <!-- 20230721020416 --> [auto-record](../content/pl/com/labaj/auto-record/README.md) | 2.1.0 :x: |
| <!-- 20230713001648 --> [org.apache.sling.scripting.groovy](../content/org/apache/sling/org.apache.sling.scripting.groovy/README.md) | 1.3.0 :warning: |
| <!-- 20230510171047 --> [Apache-Synapse](../content/org/apache/synapse/README.md) | 3.0.2 :warning: [:memo:](https://issues.apache.org/jira/browse/SYNAPSE-1128) |
| <!-- 20230305132220 --> [jarviz-core](../content/org/kordamp/jarviz/README.md) | 0.3.0 :warning: |
| <!-- 20230215195813 --> [com.io7m.chione](../content/com/io7m/chione/README.md) | 0.0.2 :warning: |
| <!-- 20230204020210 --> [xmlchai](../content/org/jrivard/xmlchai/README.md) | 0.1.3 :warning: |
| <!-- 20221209232334 --> [watset](../content/org/nlpub/watset/README.md) | 2.8.2 :warning: |
| <!-- 20221123032956 --> [org.apache.sling.hc.support](../content/org/apache/sling/org.apache.sling.hc.support/README.md) | 1.0.10 :warning: |
| <!-- 20221107220203 --> [quick-perf-live](../content/org/quickperf/quick-perf-live/README.md) | 0.12 :warning: |
| <!-- 20221021224206 --> [quick-sql-test-data](../content/org/quickperf/quick-sql-test-data/README.md) | 0.1 :warning: |
| <!-- 20220916141422 --> [gemLibPki](../content/de/gematik/pki/gemlibpki-old/README.md) | 0.9.3 :warning: |
| <!-- 20220525193321 --> [jdo](../content/org/apache/jdo/README.md) | 3.2.1 :warning: [:memo:](https://github.com/apache/db-jdo/pull/49) |
| <!-- 20220314110853 --> [org.apache.sling.launchpad.testing](../content/org/apache/sling/org.apache.sling.launchpad.testing/README.md) | 12 :warning: |
| <!-- 20220303223913 --> [apache-any23](../content/org/apache/any23/README.md) | 2.7 :warning: [:memo:](https://github.com/apache/any23/pull/270) |
| <!-- 20220228062841 --> [isis-parent](../content/org/apache/isis/README.md) | 2.0.0-M7 :warning: |
| <!-- 20211212220158 --> [org.apache.sling.commons.messaging.mail](../content/org/apache/sling/org.apache.sling.commons.messaging.mail/README.md) | 2.0.0 :warning: |
| <!-- 20201226140242 --> [maven-artifact-transfer](../content/org/apache/maven/shared/maven-artifact-transfer/README.md) | 0.13.1 :warning: [:memo:](https://github.com/apache/maven-artifact-transfer/commit/c2106c0500cc7c70c27581f117bf86e6185073c6) |
| <!-- 20200511133844 --> [org.apache.sling.installer.factory.packages](../content/org/apache/sling/org.apache.sling.installer.factory.packages/README.md) | 1.0.4 :warning: |
<!-- END GENERATED NEWEST NOT REPRODUCIBLE -->
