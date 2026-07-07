---
name: kubernetes-persistent-storage-jvm
license: MIT
description: Review and refactor Java/Spring applications running on Kubernetes persistent or ephemeral storage. Use when reasoning about PVCs, emptyDir, JVM container memory sizing, java.nio file I/O, ShedLock/file-locking on shared volumes, JVM temp files, heap dumps, GC logs, and backup-first remediation.
---

# Kubernetes Persistent Storage for JVM Skill

## Purpose

This skill teaches AI coding agents how to review and modify Java/Spring applications running on Kubernetes volumes.

This is not a generic Kubernetes storage checklist. The subject is how the JVM behaves on persistent and ephemeral Kubernetes storage: heap and non-heap memory, `java.io.tmpdir`, heap dumps, GC logs, `java.nio` file I/O, `FileLock`, shared PVC write safety, and backup-first remediation.

## Use this skill when

Use this skill when a Java or Spring Boot application:

- Runs on Kubernetes and uses PVCs, `emptyDir`, NFS/EFS, block storage, object storage, or shared volumes.
- Writes uploads, exports, reports, batch files, temp files, diagnostics, heap dumps, or GC logs.
- Uses `java.nio.file.Files`, `Path`, `FileChannel`, `FileLock`, `FileWriter`, `FileOutputStream`, or `FileImageOutputStream`.
- Has multiple pod replicas that may write to the same persistent volume.
- Needs PVC expansion, storage migration, cleanup, backup/restore validation, or remediation.
- Runs with Kubernetes memory and ephemeral-storage limits.

## Core rules for agents

### 1. Treat Kubernetes memory limits and JVM memory settings separately

Agents must not assume that a Kubernetes memory limit automatically makes the JVM safe.

The JVM heap is only one part of container memory. Java workloads also need memory for:

- Direct memory
- Metaspace
- Thread stacks
- JIT/code cache
- Native libraries
- File I/O buffers
- Memory-mapped files
- Heap dump generation overhead
- Observability agents and profilers

Recommended JVM container configuration:

```yaml
env:
  - name: JAVA_TOOL_OPTIONS
    value: >-
      -XX:MaxRAMPercentage=70
      -XX:InitialRAMPercentage=50
      -XX:MaxDirectMemorySize=256m
      -XX:+HeapDumpOnOutOfMemoryError
      -XX:HeapDumpPath=/workspace/diagnostics
```

Agents should verify:

- Kubernetes memory requests and limits are defined.
- `-XX:MaxRAMPercentage` leaves enough non-heap headroom.
- Direct memory is considered for Netty, NIO, file transfer, and buffering.
- Heap dumps can fit in the configured diagnostics volume.
- Large file reads/writes are streamed rather than fully buffered in memory.

Avoid recommending large `Files.readAllBytes(...)`, `Files.readString(...)`, or unbounded buffering unless the JVM/container memory budget is known.

### 2. Map JVM temp files to intentional Kubernetes storage

Agents must check where the JVM and Spring Boot write temporary files.

Risky default:

```text
java.io.tmpdir=/tmp
```

In Kubernetes, `/tmp` may live on the container writable layer or ephemeral storage. Large uploads, reports, exports, or temporary files can trigger eviction, `DiskPressure`, failed writes, or corrupted intermediate files.

Recommended JVM setting:

```text
-Djava.io.tmpdir=/workspace/tmp
```

Recommended Spring Boot multipart configuration:

```yaml
spring:
  servlet:
    multipart:
      location: ${APP_STORAGE_TEMP_ROOT:/workspace/tmp}

app:
  storage:
    temp-root: ${APP_STORAGE_TEMP_ROOT:/workspace/tmp}
    upload-root: ${APP_STORAGE_UPLOAD_ROOT:/workspace/uploads}
    diagnostics-root: ${APP_STORAGE_DIAGNOSTICS_ROOT:/workspace/diagnostics}
```

Recommended Kubernetes volume wiring:

```yaml
volumeMounts:
  - name: app-temp
    mountPath: /workspace/tmp
  - name: diagnostics
    mountPath: /workspace/diagnostics

volumes:
  - name: app-temp
    emptyDir:
      sizeLimit: 2Gi
  - name: diagnostics
    persistentVolumeClaim:
      claimName: app-diagnostics-pvc
```

Agents should verify:

- `java.io.tmpdir` is intentionally configured.
- Spring multipart uploads do not silently use `/tmp`.
- `emptyDir.sizeLimit` is defined when temp output can grow.
- Large or important diagnostics do not rely only on ephemeral storage.
- Cleanup behavior exists for temp files.

### 3. Place heap dumps and GC logs on safe volumes

Agents must check JVM diagnostic output paths.

Risky pattern:

```text
-XX:+HeapDumpOnOutOfMemoryError
```

Without `-XX:HeapDumpPath`, heap dumps may land in the working directory or another unsafe default location.

Recommended JVM diagnostics:

```text
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/workspace/diagnostics
-Xlog:gc*:file=/workspace/diagnostics/gc.log:time,uptime,level,tags:filecount=5,filesize=20M
```

Agents should verify:

- Heap dump path is explicitly configured.
- Heap dump path is mounted to a volume with enough capacity.
- GC logs are rotated and bounded.
- Diagnostics output does not fill the container writable layer.
- Diagnostics storage does not compete with application data storage.
- Sensitive heap dumps are protected by access controls and retention rules.

### 4. Do not treat `java.nio` file locks as distributed locks on shared PVCs

Java file locking is not automatically safe across all Kubernetes storage backends.

Risky pattern on a shared PVC:

```java
import java.nio.channels.FileChannel;
import java.nio.channels.FileLock;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

public final class SharedFileWriter {

    public void writeWithLocalFileLock(Path path) throws Exception {
        try (FileChannel channel = FileChannel.open(path, StandardOpenOption.WRITE);
             FileLock lock = channel.lock()) {
            // This may not be safe as a distributed lock on shared PVCs.
        }
    }
}
```

Agents should know:

- `FileLock` behavior depends on filesystem and operating-system semantics.
- NFS/EFS and other networked filesystems can have different locking behavior.
- Locks may be advisory.
- Local JVM locks such as `synchronized` or `ReentrantLock` do not coordinate across pods.
- Multi-pod writers on `ReadWriteMany` volumes can corrupt files without tested distributed coordination.

Agents must flag direct shared writes using:

- `FileWriter`
- `FileOutputStream`
- `FileImageOutputStream`
- `Files.write(...)`
- `Files.writeString(...)`
- `FileChannel`
- Local lock files
- Local JVM `synchronized`
- Local `ReentrantLock`

when replicas are greater than one and the workload writes to the same shared path.

Acceptable coordination patterns include:

- Single-writer design
- Per-pod volume isolation
- Database-backed lock
- ShedLock
- Spring Integration `LockRegistry`
- Kubernetes Lease
- Queue-based serialization of file-writing work
- Object storage with unique object keys and versioning

Example ShedLock-style configuration intent:

```java
import net.javacrumbs.shedlock.spring.annotation.SchedulerLock;
import org.springframework.scheduling.annotation.Scheduled;

public class ReportJob {

    @Scheduled(cron = "0 */5 * * * *")
    @SchedulerLock(name = "reportJob", lockAtMostFor = "10m", lockAtLeastFor = "1m")
    public void generateReport() {
        // Only one pod should generate the shared report at a time.
    }
}
```

Agents should not add ShedLock blindly; they should verify the lock provider, table/index setup, timeout values, and failure behavior.

### 5. Review Java file writes for atomicity and PVC behavior

Agents must inspect Java file writes for partial-write risk, truncation risk, and cross-filesystem moves.

Risky pattern:

```java
Files.writeString(path, content);
```

Safer replace-style pattern:

```java
import java.io.IOException;
import java.nio.file.AtomicMoveNotSupportedException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

public final class AtomicFileWriter {

    public void writeAtomically(Path target, String content) throws IOException {
        Path parent = target.getParent();
        Path tempFile = Files.createTempFile(parent, target.getFileName().toString(), ".tmp");

        try {
            Files.writeString(tempFile, content);

            try {
                Files.move(
                        tempFile,
                        target,
                        StandardCopyOption.ATOMIC_MOVE,
                        StandardCopyOption.REPLACE_EXISTING
                );
            } catch (AtomicMoveNotSupportedException ex) {
                Files.move(tempFile, target, StandardCopyOption.REPLACE_EXISTING);
            }
        } finally {
            Files.deleteIfExists(tempFile);
        }
    }
}
```

Agents should verify:

- Temp file and target file are on the same mounted volume.
- `ATOMIC_MOVE` is supported by the backing storage.
- Partial writes cannot corrupt application state.
- Large writes are streamed.
- Multi-pod writes are coordinated.
- Rollback or recovery behavior exists for failed writes.

### 6. Match PVC access mode to JVM write behavior

Agents must not treat Kubernetes access modes as application-level coordination.

Check the PVC access mode:

- `ReadWriteOnce`
- `ReadWriteOncePod`
- `ReadWriteMany`
- `ReadOnlyMany`

Agent guidance:

- `ReadWriteOnce` does not make Java writes atomic.
- `ReadWriteMany` does not make multiple JVM writers safe.
- `ReadWriteOncePod` can help enforce single-pod attachment when supported.
- Shared paths require app-level coordination or single-writer design.
- Read-only reference data can use `ReadOnlyMany` if the app never writes to it.

If the Java app writes shared state, reports, exports, or lock files to a shared PVC, agents must require a coordination strategy.

### 7. Externalize mounted paths through Spring configuration

Agents must not hardcode Kubernetes mount paths in Java code.

Bad pattern:

```java
import java.nio.file.Path;

public class ExportService {

    private final Path exportRoot = Path.of("/mnt/exports");
}
```

Recommended typed configuration:

```java
import org.springframework.boot.context.properties.ConfigurationProperties;

import java.nio.file.Path;

@ConfigurationProperties(prefix = "app.storage")
public record StorageProperties(
        Path uploadRoot,
        Path tempRoot,
        Path exportRoot,
        Path diagnosticsRoot
) {
}
```

Recommended YAML:

```yaml
app:
  storage:
    upload-root: ${APP_STORAGE_UPLOAD_ROOT:/workspace/uploads}
    temp-root: ${APP_STORAGE_TEMP_ROOT:/workspace/tmp}
    export-root: ${APP_STORAGE_EXPORT_ROOT:/workspace/exports}
    diagnostics-root: ${APP_STORAGE_DIAGNOSTICS_ROOT:/workspace/diagnostics}
```

Agents should verify:

- Java code uses typed configuration.
- Kubernetes mount paths are passed by environment variables.
- Test profile paths differ from production paths.
- User-controlled filenames are normalized and validated.
- Directories are created safely if the application owns them.

### 8. Remediation must be backup-first before PVC mutation

Agents must not recommend PVC expansion, migration, cleanup, or deletion before backup and restore readiness are verified.

Before mutation, require:

- Backup or snapshot exists.
- Restore procedure is known.
- Latest restore point satisfies RPO.
- Application write activity is paused, drained, or coordinated if needed.
- JVM temp, heap-dump, and GC-log output will not overflow the target volume.
- Rollback plan is documented.

Recommended remediation model:

```java
import java.util.List;

public record RemediationStep(
        int sequence,
        String action,
        boolean reversible,
        String rollbackStrategy
) {
}

public record RemediationPlan(
        String incidentId,
        List<RemediationStep> steps,
        boolean requiresDowntime
) {
}
```

First remediation step for stateful JVM storage must be backup validation.

## Review checklist

Agents should verify:

- Kubernetes memory limits are aligned with JVM heap and non-heap memory.
- `JAVA_TOOL_OPTIONS` or equivalent runtime flags are intentional.
- `java.io.tmpdir` points to a known mounted path.
- Spring multipart upload location is configured.
- Heap dump path is explicit and capacity-safe.
- GC logs are rotated and bounded.
- `emptyDir.sizeLimit` is set for temp-heavy workloads.
- PVC access mode matches the Java write pattern.
- Shared PVC writes use single-writer design or distributed locking.
- `java.nio.FileLock` is not treated as a universal distributed lock.
- Java file writes are atomic or recoverable.
- Mounted paths are externalized through typed Spring configuration.
- Backup and restore readiness are verified before storage mutation.

## Common anti-patterns

Avoid recommending:

- Generic PVC expansion before backup validation.
- Heap dumps to the container writable layer.
- Unbounded GC logs.
- Unbounded temp files in `/tmp`.
- Multiple Java pods writing to the same file on `ReadWriteMany` with only local locks.
- `Files.readAllBytes(...)` on unbounded files.
- Hardcoded mount paths in Java services.
- Treating Kubernetes access mode as a replacement for application coordination.
- Treating storage remediation as only an infrastructure task while ignoring JVM temp, heap dump, GC log, and file I/O behavior.

## Example project

InfraSpine demonstrates related storage-risk and remediation ideas in a Java 21 / Spring Boot 3 learning lab:

https://github.com/nmj18txstate/infraspine

Relevant example files:

- `docs/skills/kubernetes-persistent-storage.md`
- `docs/examples/kubernetes-persistent-storage-walkthrough.md`
- `src/main/java/com/infraspine/service/IncidentService.java`