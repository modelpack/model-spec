# Model Format Specification

The specification defines an open standard for packaging and distribution of Artificial Intelligence models as OCI artifacts, adhering to [the OCI image specification][image-spec].

The goal of this specification is to outline a blueprint and enable the creation of interoperable solutions for packaging and retrieving AI/ML models by leveraging the existing OCI ecosystem, thereby facilitating efficient model management, deployment and serving in cloud-native environments.

## Use Cases

- An OCI Registry can store and manage AI/ML model artifacts, making model versions, metadata, and parameters both retrievable and easily displayed.
- A Data Scientist can package models together with their metadata (e.g., format, precision) and upload them to a registry, facilitating collaboration with MLOps Engineers while streamlining the deployment process to efficiently deliver models into production.
- A model serving/deployment platform can read model metadata (e.g., format, precision) from a registry to understand the AI/ML model details, identify the required server runtime
  (as well as startup parameters, necessary resources, etc.), and serve the model in Kubernetes by [mounting it directly as a volume source](https://kubernetes.io/blog/2024/08/16/kubernetes-1-31-image-volume-source/)
  without needing to pre-download it in an init-container or bundle it within the server runtime container.

## Overview

At a high level, the Model Format Specification is based on the [OCI Image Format Specification][image-spec] and incorporates [all its components](https://github.com/opencontainers/image-spec/blob/main/spec.md#understanding-the-specification).

### OCI Image Manifest Specification For Model Artifacts

The image manifest of model artifacts follows the [OCI Image Manifest Specification][image-manifest] and adheres to the [artifacts guidance](https://github.com/opencontainers/image-spec/blob/main/artifacts-guidance.md).

- **`mediaType`** _string_

  This REQUIRED property MUST be `application/vnd.oci.image.manifest.v1+json`, refer to the [Guidelines for Artifact Usage](https://github.com/opencontainers/image-spec/blob/main/artifacts-guidance.md).

- **`artifactType`** _string_

  This REQUIRED property MUST be `application/vnd.cncf.model.manifest.v1+json`.

- **`config`** _[descriptor](config.md)_

  This REQUIRED property references a configuration object for an AI/ML model, by digest.

  - **`mediaType`** _string_

    This REQUIRED property MUST be `application/vnd.cncf.model.config.v1+json`.

- **`layers`** _array of objects_

  - **`mediaType`** _string_

    Implementations SHOULD support the following media types:

    - `application/vnd.cncf.model.weight.v1.raw`: The layer is an unarchived, uncompressed model weights file.

    - `application/vnd.cncf.model.weight.v1.tar`: The layer is a [tar archive][tar-archive] that contains the model weights file. If the model has multiple weight files, they SHOULD be packaged into separate layers.

    - `application/vnd.cncf.model.weight.v1.tar+gzip`: The layer is a [tar archive][tar-archive] that contains the model weights file. The archive is compressed with [gzip][rfc1952_2].

    - `application/vnd.cncf.model.weight.v1.tar+zstd`: The layer is a [tar archive][tar-archive] that contains the model weights file. The archive is compressed with [zstd][rfc8878].

    - `application/vnd.cncf.model.weight.config.v1.raw`: The layer is an unarchived, uncompressed configuration file of the model weights like tokenizer.json, config.json, etc.

    - `application/vnd.cncf.model.weight.config.v1.tar`: The layer is a [tar archive][tar-archive] that contains configuration files of the model weights like tokenizer.json, config.json, etc.

    - `application/vnd.cncf.model.weight.config.v1.tar+gzip`: The layer is a [tar archive][tar-archive] that contains configuration files of the model weights like tokenizer.json, config.json, etc. The archive is compressed with [gzip][rfc1952_2].

    - `application/vnd.cncf.model.weight.config.v1.tar+zstd`: The layer is a [tar archive][tar-archive] that contains configuration files of the model weights like tokenizer.json, config.json, etc. The archive is compressed with [zstd][rfc8878].

    - `application/vnd.cncf.model.doc.v1.raw`: The layer is an unarchived, uncompressed documentation file.

    - `application/vnd.cncf.model.doc.v1.tar`: The layer is a [tar archive][tar-archive] that contains documentation files like `README.md`, `LICENSE`, etc.

    - `application/vnd.cncf.model.doc.v1.tar+gzip`: The layer is a [tar archive][tar-archive] that contains documentation files like `README.md`, `LICENSE`, etc. The archive is compressed with [gzip][rfc1952_2].

    - `application/vnd.cncf.model.doc.v1.tar+zstd`: The layer is a [tar archive][tar-archive] that contains documentation files like `README.md`, `LICENSE`, etc. The archive is compressed with [zstd][rfc8878].

    - `application/vnd.cncf.model.code.v1.raw`: The layer is an unarchived, uncompressed code artifact.

    - `application/vnd.cncf.model.code.v1.tar`: The layer is a [tar archive][tar-archive] that contains code artifacts like scripts, code files, etc.

    - `application/vnd.cncf.model.code.v1.tar+gzip`: The layer is a [tar archive][tar-archive] that contains code artifacts like scripts, code files, etc. The archive is compressed with [gzip][rfc1952_2].

    - `application/vnd.cncf.model.code.v1.tar+zstd`: The layer is a [tar archive][tar-archive] that contains code artifacts like scripts, code files, etc. The archive is compressed with [zstd][rfc8878].

    - `application/vnd.cncf.model.dataset.v1.raw`: The layer is an unarchived, uncompressed dataset file.

    - `application/vnd.cncf.model.dataset.v1.tar`: The layer is a [tar archive][tar-archive] that contains dataset files that may be needed for the lifecycle of AI/ML models.

    - `application/vnd.cncf.model.dataset.v1.tar+gzip`: The layer is a [tar archive][tar-archive] that contains dataset files that may be needed for the lifecycle of AI/ML models. The archive is compressed with [gzip][rfc1952_2].

    - `application/vnd.cncf.model.dataset.v1.tar+zstd`: The layer is a [tar archive][tar-archive] that contains dataset files that may be needed for the lifecycle of AI/ML models. The archive is compressed with [zstd][rfc8878].

  - **`annotations`** _string-string map_

    This OPTIONAL property contains arbitrary attributes for the layer. For metadata specific to models, implementations SHOULD use the predefined annotation keys as outlined in the [Layer Annotation Keys](./annotations.md#layer-annotation-keys).

### Example Image Manifest For Model Artifacts

```JSON
{
    "schemaVersion": 2,
    "mediaType": "application/vnd.oci.image.manifest.v1+json",
    "artifactType": "application/vnd.cncf.model.manifest.v1+json",
    "config": {
        "mediaType": "application/vnd.cncf.model.config.v1+json",
        "digest": "sha256:d5815835051dd97d800a03f641ed8162877920e734d3d705b698912602b8c763",
        "size": 301
    },
    "layers": [
        {
            "mediaType": "application/vnd.cncf.model.weight.v1.tar",
            "digest": "sha256:3f907c1a03bf20f20355fe449e18ff3f9de2e49570ffb536f1a32f20c7179808",
            "size": 30327160
        },
        {
            "mediaType": "application/vnd.cncf.model.weight.v1.tar",
            "digest": "sha256:6d923539c5c208de77146335584252c0b1b81e35c122dd696fe6e04ed03d7411",
            "size": 5018536960
        },
        {
            "mediaType": "application/vnd.cncf.model.weight.config.v1.tar",
            "digest": "sha256:a5378e569c625f7643952fcab30c74f2a84ece52335c292e630f740ac4694146",
            "size": 106
        },
        {
            "mediaType": "application/vnd.cncf.model.doc.v1.tar",
            "digest": "sha256:5e236ec37438b02c01c83d134203a646cb354766ac294e533a308dd8caa3a11e",
            "size": 23040
        }
    ]
}
```

## Guidance on Layers

This section describes how to serialize AI/ML artifacts into a blob called a layer.

**Implementers’ note**: It is recommended to package model weights files without compression to avoid unnecessary overhead of decompression by the container runtime as model weights files are typically incompressible.

### `+gzip` Media Types

The `application/vnd.cncf.model.weight.v1.tar+gzip` represents an `application/vnd.cncf.model.weight.v1.tar` payload which has been compressed with [gzip][rfc1952_2]. The mediaTypes `application/vnd.cncf.model.weight.config.v1.tar+gzip`, `application/vnd.cncf.model.doc.v1.tar+gzip`, `application/vnd.cncf.model.code.v1.tar+gzip`, `application/vnd.cncf.model.dataset.v1.tar+gzip` refer to the gzip compressed payloads of their corresponding type.

### `+zstd` Media Types

The `application/vnd.cncf.model.weight.v1.tar+zstd` represents an `application/vnd.cncf.model.weight.v1.tar` payload which has been compressed with the [zstd][rfc8878] algorithm. The mediaTypes `application/vnd.cncf.model.weight.config.v1.tar+zstd`, `application/vnd.cncf.model.doc.v1.tar+zstd`, `application/vnd.cncf.model.code.v1.tar+zstd`, `application/vnd.cncf.model.dataset.v1.tar+zstd` refer to the zstd compressed payloads of their corresponding type.

### File Attributes

Where supported, MUST include file attributes:

- Modification Time (`mtime`)
- User ID (`uid`)
  - User Name (`uname`) SHOULD be ignored on platforms that support User ID (`uid`)
- Group ID (`gid`)
  - Group Name (`gname`) SHOULD be ignored on platforms that support Group ID (`gid`)
- Mode (`mode`)

### Reproducibility

To ensure tar layers are packaged in a reproducible way, implementations SHOULD adhere to the following guidance:

- If the archive includes multiple files, files SHOULD be added to the archive in lexicographical order.
- File metadata (such as modification time, owner/group ID) SHOULD be set to known, constant values rather than the current values on disk.
- Platform/implementation specific metadata SHOULD be omitted from the archive.

### Extracting Layers

This section gives guidance to consumers (container runtimes, volume drivers, model loaders) that extract layers into a model root directory. The contents of a layer are untrusted input: consumers MUST NOT trust entry names or other archive metadata.

**Entry names:**

- Tar entry names are relative to the model root directory into which the layer is extracted. A leading `./` and a trailing `/` are ignored, and an entry that then names the model root itself is ignored.
- For `.tar`, `.tar+gzip`, and `.tar+zstd` layers, entry paths come solely from the tar headers. Consumers MUST ignore `org.cncf.model.filepath` and `org.opencontainers.image.title` when determining extraction paths for tar layers, even if those annotations are present on the layer descriptor (for example, as informational metadata for single-file archives).
- A consumer MUST reject the layer, rather than silently skip the entry, if an entry name is absolute, or contains a `..` component, an empty component (such as `a//b`), or a `.` component (other than the leading `./`). In short, anything that could be written outside the model root MUST fail the layer.
- A consumer MAY also reject an entry name that it cannot safely represent on the target filesystem, such as one containing a backslash or colon on Windows.
- Entries MUST be validated before any data is written for them, and a rejected layer MUST NOT leave files outside the model root.

**Entry types:**

- Only regular files and directories are materialized.
- Symbolic links and hard links SHOULD be skipped with a warning. Consumers MUST NOT create links that point outside the model root, and MUST NOT write through a link.
- Device nodes and FIFOs MUST cause the layer to be rejected.

**File permissions:**

- Consumers SHOULD NOT apply setuid, setgid or sticky bits, and SHOULD NOT apply the `uid` and `gid` of the archive or of `org.cncf.model.file.metadata+json`.
- Consumers MUST honor the deployment's permission policy, including a restrictive `umask`, and MUST NOT widen the permissions recorded in the archive or metadata annotation. A shared model cache can opt into broader access explicitly.
- For `.raw` layers, consumers MAY apply the `mode` from `org.cncf.model.file.metadata+json` (subject to the restrictions above and never widening permissions). When that annotation is absent or `mode` is `0`, consumers SHOULD materialize the file as a regular non-executable file using the deployment's default file creation mode and `umask`, and assign ownership according to the runtime or mount policy.
- This does not conflict with [File Attributes](#file-attributes), which governs what packagers include in a layer, not what consumers apply.

**Compression:**

- For `+gzip` layers, the stream MUST be read as a multi-member gzip stream, and for `+zstd` layers frame by frame (as the Go `compress/gzip` and zstd readers do). The resulting tar stream is then processed identically to the uncompressed tar media types.

**Raw layers:**

- For `.raw` layers there is no archive: the blob is the file itself.
- To determine the destination path relative to the model root, consumers MUST check `org.cncf.model.filepath` (see [Layer Annotation Keys](./annotations.md#layer-annotation-keys)) first. If `org.cncf.model.filepath` is absent or empty, consumers MAY fall back to `org.opencontainers.image.title` for interoperability with generic OCI artifact tooling. When both annotations are present and non-empty, `org.cncf.model.filepath` MUST take precedence. If neither annotation is present, how a consumer names the file is implementation-defined (for example, using the layer digest or rejecting the layer).
- Any annotation-derived destination is untrusted. A consumer MUST validate it against the same path requirements as a tar entry name, MUST reject a path that resolves to the model root itself or has a trailing `/` (since a `.raw` layer is always a regular file), and MUST NOT write a layer whose destination is unsafe to the model root.

**Atomicity:**

- Extraction SHOULD be atomic from the consumer's point of view. A layer that failed or was interrupted MUST NOT be treated as present, for example by extracting to a temporary location, or by writing a completion marker that is placed outside the directory the archive can write to and only after extraction succeeds.

## Guidance on Distribution

This specification does not define a transfer protocol. A model artifact is pushed and pulled with the [OCI distribution specification][distribution-spec], which moves each layer as one opaque blob named by its digest. This section gives guidance to packagers and consumers on avoiding repeated transfer and storage within those limits, and states what is left to implementations.

**Layer granularity:**

- A blob is shared between artifacts, repositories and versions of a model only when its digest is the same. Changing one byte of a layer makes it a different blob, which is transferred and stored in full.
- This is why model weights files SHOULD be packaged into separate layers (see the [media types](#oci-image-manifest-specification-for-model-artifacts)): a new version of a model that changes one file then shares every other layer with the previous version.
- A layer has the same digest each time it is packaged only if packaging is [reproducible](#reproducibility).

**Transfer:**

- The manifest describes every layer (media type, size, annotations), and the [model artifact configuration](./config.md) holds the metadata of the model and the `diffIds` of its layers. Both are small. A consumer MAY read them first and fetch only the layers it needs, for example the weights but not the datasets.
- A consumer SHOULD NOT fetch a blob it already holds, and a packager SHOULD [check whether the registry holds a blob](https://github.com/opencontainers/distribution-spec/blob/main/spec.md#checking-if-content-exists-in-the-registry) before uploading it.
- Layers are independent blobs, so they MAY be transferred concurrently.
- A consumer SHOULD continue an interrupted download with an HTTP `Range` request where the registry [supports it](https://github.com/opencontainers/distribution-spec/blob/main/spec.md#pulling-blobs), instead of starting again, and MUST verify the complete blob against its digest.
- When an artifact is copied between repositories of one registry, the client MAY ask the registry to [mount](https://github.com/opencontainers/distribution-spec/blob/main/spec.md#mounting-a-blob-from-another-repository) each blob instead of uploading it.

**Below layer granularity:**

- This specification does not define a chunked or seekable layer format, deltas between layers, or peer-to-peer transfer. A file that changes in part is a new layer in full.
- An implementation MAY provide a transfer mechanism beside the distribution API, for example peer-to-peer blob distribution, content-defined chunking, or an index stored outside the artifact.
- A transfer mechanism MUST NOT change the artifact. The manifest, the configuration and every layer blob stay byte for byte what the packager produced, and a blob assembled from parts MUST match the digest in its descriptor before it is used. An artifact pushed with the mechanism can then be pulled by a client that only implements the distribution API, and the reverse.

## Workflow

The model format specification naturally aligns with the standard [OCI distribution specification][distribution-spec].

This section outlines the typical workflow for a model OCI artifact, which consists of two main stages: `BUILD & PUSH` and `PULL & SERVE`.

### BUILD & PUSH

Build tools can package required resources into an OCI artifact following the model format specification.

The generated artifact can then be pushed to OCI registries (e.g., Harbor, DockerHub) for storage and management.

![build-push](./img/build-and-push.png)

### PULL & SERVE

Once the model artifact is stored in an OCI registry, the container runtime (e.g., containerd, CRI-O) can pull it from the OCI registry and mount it as a read-only volume during the model serving process, if required.

![pull-serve](./img/pull-and-serve.png)

[image-spec]: https://github.com/opencontainers/image-spec/blob/main/spec.md#image-format-specification
[rfc1952_2]: https://tools.ietf.org/html/rfc1952
[tar-archive]: https://en.wikipedia.org/wiki/Tar_(computing)
[image-manifest]: https://github.com/opencontainers/image-spec/blob/main/manifest.md
[rfc8878]: https://www.rfc-editor.org/rfc/rfc8878
[distribution-spec]: https://github.com/opencontainers/distribution-spec/blob/main/spec.md
