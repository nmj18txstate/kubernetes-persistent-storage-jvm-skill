---
name: kubernetes-persistent-storage-jvm
license: MIT
description: Review and refactor Java/Spring applications running on Kubernetes persistent or ephemeral storage. Use when reasoning about PVC access modes, ReadWriteOncePod, ReadWriteMany shared-path risks, emptyDir size limits, ephemeral-storage eviction, StorageClass and CSI capability, StatefulSet volume identity, Kubernetes Lease coordination, Spring Integration LockRegistry, and ShedLock-scoped scheduled work.
---

# Kubernetes Persistent Storage for JVM Skill

## Purpose

This skill teaches AI coding agents how to reason about Kubernetes-specific storage behavior for Java/Spring applications.

Use the JVM Storage Architecture skill for general JVM storage behavior such as `-XX:MaxRAMPercentage`, JVM temp-dir, heap dumps, GC logs, atomic file moves, and Spring path configuration. Use this skill when Kubernetes storage semantics change the correctness or safety of a JVM workload.

## Core rules for agents

### 1. Start with Kubernetes storage topology

Focus on:
- Pod replica count
- Workload type: Deployment, StatefulSet, CronJob, Job
- PVC access mode
- StorageClass
- CSI driver behavior
- Volume binding mode
- Zone/topology constraints

### 2. Match PVC access mode to Java write behavior

Explain:
- `ReadWriteOnce`
- `ReadWriteOncePod`
- `ReadWriteMany`
- `ReadOnlyMany`

Main rule:
Kubernetes access mode controls attachment/mount semantics. It does not make Java writes atomic or coordinated.

### 3. Treat `emptyDir` and ephemeral-storage as eviction-sensitive

Focus on:
- `emptyDir.sizeLimit`
- container `ephemeral-storage` requests/limits
- pod eviction
- temp-heavy workloads
- batch/report/export output

### 4. Treat shared PVC writes as a distributed coordination problem

Explain that:
- `java.nio.FileLock` may be advisory and filesystem-dependent.
- Local JVM locks do not coordinate across pods.
- Multiple replicas writing to the same shared path need explicit coordination.

### 5. Scope ShedLock correctly

Use this wording:

ShedLock is appropriate for coordinating scheduled Spring jobs, such as `@Scheduled` report generation, when backed by a real lock provider. It should not be described as a general-purpose write lock for arbitrary shared PVC writes.

For general write coordination, prefer:
- Kubernetes Lease
- Spring Integration `LockRegistry`
- database-backed lock
- queue serialization
- single-writer design
- per-pod isolated paths

### 6. Validate StorageClass and CSI capabilities before remediation

Check:
- `allowVolumeExpansion`
- snapshot support
- reclaim policy
- binding mode
- zone topology
- filesystem vs block volume behavior

### 7. StatefulSet and Deployment storage risks are different

Explain:
- StatefulSet gives stable pod identity and stable PVC identity.
- Deployment replicas should not casually share writable file paths.
- CronJob and Job concurrency policies matter for shared outputs.

### 8. Reference JVM storage behavior instead of duplicating it

Use a short section:
For JVM-specific temp-dir, heap dump, GC-log, atomic move, and typed Spring path configuration rules, see the JVM Storage Architecture skill.