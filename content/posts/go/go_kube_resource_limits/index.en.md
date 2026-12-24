---
title: "GOMAXPROCS, GOMEMLIMIT and Kubernetes"
subtitle: ""
date: 2024-03-13T00:45:21+07:00
lastmod: 2024-03-13T00:45:21+07:00
draft: false
author: "Kawin Viriyaprasopsook"
authorLink: "https://kawin.dev"
description: "How Go's GOMAXPROCS (with automaxprocs) and GOMEMLIMIT align with Kubernetes CPU and memory limits so the runtime stays within resource boundaries."
license: ""
images: []

tags: ["Go", "kubernetes", "DevOps"]
categories: ["Go"]

featuredImage: "featured-image.svg"
featuredImagePreview: "featured-image.svg"

lightgallery: true
---
The [Go runtime](https://pkg.go.dev/runtime) has a few environment variables that can be configured, but there are two that DevOps folks often use as a starting point: **GOMAXPROCS** and **GOMEMLIMIT**. Let's take a look at what each of them does.
<!--more-->

## Recap
From the [Go runtime](https://pkg.go.dev/runtime) documentation:

### GOMEMLIMIT (Go 1.19+)
{{< admonition note "Note" >}}
The `GOMEMLIMIT` variable sets a soft memory limit for the runtime. This memory limit includes the Go heap and all other memory managed by the runtime, and excludes external memory sources such as mappings of the binary itself, memory managed in other languages, and memory held by the operating system on behalf of the Go program. `GOMEMLIMIT` is a numeric value in bytes with an optional unit suffix. The supported suffixes include B, KiB, MiB, GiB, and TiB. These suffixes represent quantities of bytes as defined by the IEC 80000-13 standard. That is, they are based on powers of two: KiB means 2^10 bytes, MiB means 2^20 bytes, and so on. The default setting is [math.MaxInt64](https://pkg.go.dev/runtime/internal/math#MaxInt64), which effectively disables the memory limit. [runtime/debug.SetMemoryLimit](https://pkg.go.dev/runtime/debug#SetMemoryLimit) allows changing this limit at run time.
{{< /admonition >}}

This is the value that tells the Go runtime how much memory we have available. The default is to not enable the memory limit.

### GOMAXPROCS
{{< admonition note "Note" >}}
The `GOMAXPROCS` variable limits the number of operating system threads that can execute user-level Go code simultaneously. There is no limit to the number of threads that can be blocked in system calls on behalf of Go code; those do not count against the `GOMAXPROCS` limit. This package's [GOMAXPROCS](https://pkg.go.dev/runtime#GOMAXPROCS) function queries and changes the limit.
{{< /admonition >}}

From the above and **([GOMAXPROCS, a good friend of DevOps]({{< ref "/posts/go/automaxprocs" >}} "GOMAXPROCS, a good friend of DevOps"))**, a key point to note is that if we set a pod's CPU limit to **1 CPU** but it's running on a machine with **16 cores**, our app will default to `GOMAXPROCS=16`. This can lead to unintentional performance degradation when the workload exceeds the limit.

## Configuration when working with Kubernetes
The previous article introduced the [automaxprocs](https://github.com/uber-go/automaxprocs) package, which saves us from having to manually adjust `GOMAXPROCS`. However, we still need to manually adjust `GOMEMLIMIT`. When we deploy in Kubernetes, we can use the value from `resourceFieldRef` as shown in the example below.

```yaml
...
    resources:
      requests:
        cpu: 50m
        memory: 64Mi
      limits:
        cpu: 1000m
        memory: 512Mi
    env:
    - name: GOMEMLIMIT
      valueFrom:
        resourceFieldRef:
          resource: limits.memory
    - name: GOMAXPROCS
      valueFrom:
        resourceFieldRef:
          resource: limits.cpu
```

In this example, the values will be calculated and put into the `GOMAXPROCS` and `GOMEMLIMIT` environment variables for our app as follows:
```yaml
GOMAXPROCS: 1
GOMEMLIMIT: 536870912
```
The Go runtime picks up these values automatically. When unset, it falls back to its defaults (no memory limit for `GOMEMLIMIT`), so pods without resource limits still run.

{{< admonition note "Update (Go 1.25+)" >}}
Starting with **Go 1.25** (August 2025), the Linux runtime automatically detects cgroup CPU limits (`limits.cpu`, not `requests.cpu`) and adjusts `GOMAXPROCS` dynamically, so you only need the `GOMAXPROCS` `resourceFieldRef` env var (or `uber-go/automaxprocs`) on older Go versions or when you want to override the default. `GOMEMLIMIT` is not auto-detected from cgroup memory limits, so keeping the `GOMEMLIMIT` `resourceFieldRef` (usually 80–90% of `limits.memory` to leave headroom for non-Go memory) is still useful.
{{< /admonition >}}
