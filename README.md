# Kubernetes Persistent Storage for JVM Skill

A self-contained JVM Skills package for Java/Spring applications running on Kubernetes persistent, ephemeral, local, or shared storage.

This skill is JVM-focused. It is not a generic Kubernetes storage operations checklist. It centers on how Java applications behave on Kubernetes volumes: JVM container memory sizing, `java.io.tmpdir`, heap dump paths, GC log paths, `java.nio` file I/O, file locking, ShedLock-style coordination, shared PVC safety, and backup-first remediation.

## Skill

- [SKILL.md](skills/kubernetes-persistent-storage-jvm/SKILL.md)

## Covers

- JVM behavior on Kubernetes PVCs and `emptyDir`
- Container memory sizing with `-XX:MaxRAMPercentage`
- JVM temp directory placement with `-Djava.io.tmpdir`
- Heap dump and GC log output on Kubernetes volumes
- Ephemeral-storage limits vs JVM temp/diagnostic output
- `java.nio` file I/O and `FileLock` risks on shared PVCs
- ShedLock and distributed coordination for multi-pod writers
- Backup-first remediation before PVC expansion, migration, or cleanup

## Example project

InfraSpine demonstrates related storage-risk and remediation ideas in a Java 21 / Spring Boot 3 learning lab:

https://github.com/nmj18txstate/infraspine

### Relevant example files

- `docs/skills/kubernetes-persistent-storage.md`
- `docs/examples/kubernetes-persistent-storage-walkthrough.md`
- `src/main/java/com/infraspine/service/IncidentService.java`