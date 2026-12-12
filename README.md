# blancofw-maven2
This repository is blanco Framework repository for maven2.

https://igapyon.github.io/blancofw-maven2/blanco/commons/io/blanco-commons/maven-metadata.xml

## Maven publication

This GitHub Pages repository hosts Maven artifacts, including `jp.igapyon:md2tagmd`. The Maven repository URL is `https://igapyon.github.io/blancofw-maven2/`.

Publishing a project's GitHub release and publishing its Maven artifacts are separate steps. After a release, build the POM, JAR, and sources JAR from the matching tag, add them under the Maven group/artifact/version path, and update version metadata and checksums without overwriting an existing release. Review and merge the publication PR to `gh-pages`, then verify the public files and resolve them using a fresh Maven cache.

Future work may automate these steps with a separate GitHub Actions workflow and a reviewable publication PR. The trigger, cross-repository access, version-conflict handling, and post-publication verification need to be decided before enabling it.
