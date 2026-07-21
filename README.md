# Kubernetes Persistent Storage for JVM Skill

A self-contained JVM Skills package for Java/Spring applications running on Kubernetes persistent and ephemeral storage.

This skill focuses on Kubernetes-specific storage semantics that affect JVM/Spring applications. It is not a generic Kubernetes storage checklist, and it does not repeat the full JVM Storage Architecture skill. Instead, it teaches agents how Kubernetes volume behavior changes Java application safety around PVC access modes, `emptyDir`, ephemeral-storage eviction, shared PVC writes, StatefulSet volume identity, StorageClass capabilities, and coordination across pods.

For general JVM storage behavior such as JVM temp directories, heap dumps, GC logs, container memory sizing, atomic file writes, and typed Spring storage path configuration, use the separate JVM Storage Architecture skill.

## Skill

- [SKILL.md](skills/kubernetes-persistent-storage-jvm/SKILL.md)

## Covers

- PVC access modes and Java write behavior
- `ReadWriteOnce`, `ReadWriteOncePod`, `ReadWriteMany`, and `ReadOnlyMany`
- Shared PVC risks for multi-pod JVM writers
- `emptyDir.sizeLimit` and ephemeral-storage eviction risk
- StorageClass expansion, snapshot, reclaim policy, and binding-mode checks
- StatefulSet vs Deployment storage behavior
- Kubernetes Lease and Spring Integration `LockRegistry` coordination patterns
- ShedLock scoped specifically to scheduled Spring jobs
- Single-writer, queue-based, and per-pod isolated storage patterns
- Backup and restore checks before Kubernetes storage mutation

## Example project

InfraSpine demonstrates related storage-risk and remediation ideas in a Java 21 / Spring Boot 3 learning lab:

https://github.com/nmj18txstate/infraspine

InfraSpine is an example project only. The packaged skill source is this repository.

### Relevant example files

- `docs/examples/kubernetes-persistent-storage-walkthrough.md`
- `src/main/java/com/infraspine/service/IncidentService.java`
- `src/test/java/com/infraspine/service/IncidentServiceTest.java`