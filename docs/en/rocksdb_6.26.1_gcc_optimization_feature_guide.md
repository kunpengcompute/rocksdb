# RocksDB 6.26.1 GCC Compilation Optimization Feature Guide

<!-- md-trans-meta sourceCommit=cce4c41ab3f9713d7de44fe852178c394f759ac7 translatedAt=2026-11-13T05:59:28.544Z pushedAt=2026-11-16T06:12:25.573Z nl=2 -->

This document introduces the RocksDB 6.26.1 GCC compilation optimization feature. It describes the method of enabling GCC compilation optimization via build script parameters, the environment requirements, and the verification process. It is intended for users who need to enable the GCC compilation optimization feature for RocksDB.

## Feature Description

### Overview

This document describes the method, environment requirements, and verification process for enabling the GCC compilation optimization feature for RocksDB via build script parameters.
As an embedded key-value storage engine, RocksDB has execution hotspots that vary with the read/write ratio, data access distribution, and request types of the upper-layer workload. Static compilation alone cannot accurately reflect these differences. Runtime information therefore needs to be collected under representative workloads so that the compiler can optimize code generation around the actual hotspots.  The GCC compilation optimization feature uses compiler options to change the optimization level or architecture-specific instructions for object files and final output.

### Principles

RocksDB is optimized at compile time using GCC PGO. During workload testing, RocksDB's function execution counts and branch information are collected, and RocksDB is then rebuilt using the generated profile (profiling data). Based on this, GCC identifies the hot paths under the current workload and adjusts compilation decisions such as function inlining, branch prediction, code layout, and loop optimization.
RocksDB's compilation process consists of three stages: instrumented build, workload testing, and feedback-based build. First, an instrumented version of RocksDB is built with `-fprofile-generate`. Then, workload tests are run, writing information such as function execution counts and branch outcomes to a specified profile directory. The read/write ratio, data scale, and access distribution of the test workload are used to simulate the target workload's access pattern. The generated profile therefore reflects the function hotspots and branch behavior under that workload.
Finally, an optimized version of RocksDB is rebuilt using the generated profile with the `-fprofile-use` option.

## Verified Environments

This document provides guidance based on specific environments. Before performing operations, ensure that your hardware and software meet the requirements.

**Table 1** Hardware requirement

| Item | Specification |
| ---- | ---- |
| CPU | Kunpeng 950 processor |

**Table 2** OS and software requirements<a id="os-and-software-requirements"></a>

| Item | Version | How to Obtain |
| --- | --- | --- |
| OS | openEuler 24.03 LTS SP3 | [openEuler-24.03-LTS-SP3 code repository](https://repo.huaweicloud.com/openeuler/openEuler-24.03-LTS-SP3/ISO/aarch64/openEuler-24.03-LTS-SP3-everything-aarch64-dvd.iso) |
| OS | openEuler 22.03 LTS SP4 | [openEuler-22.03-LTS-SP4 code repository](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso) |
| RocksDB | 6.26.1 | [rocksdb repository (v6.26.1 branch)](https://github.com/facebook/rocksdb/tree/v6.26.1) |
| GCC | 12.3.1 (24.03 LTS SP3) | Install it using Yum. |
| GCC | 12.3.1 (22.03 LTS SP4) | [Kunpeng compilation tool download link](https://mirrors.huaweicloud.com/kunpeng/archive/compiler/kunpeng_gcc/gcc-12.3.1-2025.06-aarch64-linux.tar.gz) |
| Java | 11 | Install it using Yum. |
| GCC compilation optimization patches | Patches `0001` to `0005` | [Link](https://gitcode.com/boostkit/rocksdb/tree/master/src/rocksdb-6.26.1/feature-patches) |

## Feature Installation and Usage

1. Use Git to clone RocksDB, switch to version 6.26.1, and place it in the `$HOME` directory.

   ```bash
   cd $HOME
   git clone https://github.com/facebook/rocksdb.git
   cd rocksdb/
   git checkout v6.26.1
   ```

2. Download and install GCC 12.3.1.

   ```bash
   cd ~
   wget https://mirrors.huaweicloud.com/kunpeng/archive/compiler/kunpeng_gcc/gcc-12.3.1-2025.06-aarch64-linux.tar.gz
   tar -zxvf gcc-12.3.1-2025.06-aarch64-linux.tar.gz

   export PATH=~/gcc-12.3.1-2025.06-aarch64-linux/bin:$PATH
   export LD_LIBRARY_PATH=~/gcc-12.3.1-2025.06-aarch64-linux/lib64:$LD_LIBRARY_PATH
   export INCLUDE=~/gcc-12.3.1-2025.06-aarch64-linux/include:$INCLUDE
   ```

3. Install dependencies using Yum and configure environment variables.

   ```bash
   yum install -y git make snappy snappy-devel zlib zlib-devel bzip2 bzip2-devel lz4 lz4-devel zstd zstd-devel java java-devel java-11-openjdk-devel gflags gflags-devel flex python maven

   export JAVA_HOME=/usr/lib/jvm/java-11
   export PATH=$JAVA_HOME/bin:$PATH
   ```

4. (Optional) Obtain the patch files for the optimization feature and upload them to the `$HOME` directory.

   For details about how to obtain the patches, see [Table 2](#os-and-software-requirements).

5. (Optional) Go to the `$HOME/rocksdb` directory and apply the `0001` to `0005` patches in sequence according to the actual file names in the `feature-patches` directory. If no output is displayed, the patches are applied successfully.

6. Enable the GCC compilation optimization feature for RocksDB.

   1. Recompile RocksDB with instrumentation.

      ```bash
      #!/bin/bash
      WORKSPACE=$HOME
      OPT_FLAGS="-O3 -flto -fprofile-generate=$WORKSPACE/pgo -fno-plt -fprofile-update=single -fprofile-partial-training -Wno-error=coverage-mismatch -Wno-error=missing-profile -fprofile-correction"

      export JAVA_HOME=/usr/lib/jvm/java-11
      export PATH=$JAVA_HOME/bin:$PATH
      cd $WORKSPACE/rocksdb
      export EXTRA_CFLAGS=${OPT_FLAGS}
      export EXTRA_CXXFLAGS=${OPT_FLAGS}
      export EXTRA_LDFLAGS=${OPT_FLAGS}
      export OPTIMIZE_LEVEL="-O3"

      make clean
      PORTABLE=1 DEBUG_LEVEL=0 make rocksdbjava -j$nproc DISABLE_WARNING_AS_ERROR=1 DISABLE_JEMALLOC=1
      ```

   2. Run stress tests for profiling.

      Take the YCSB stress test as an example. For details, see [Kunpeng YCSB Test Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/testguide/tstg/kunpengycsbformong_11_0001.html).

   3. Recompile the optimized version of RocksDB.

      Replace `-fprofile-generate` in the instrumented compilation script with `-fprofile-use`, and recompile the optimized version based on the profile data.

      ```bash
      #!/bin/bash
      WORKSPACE=$HOME
      OPT_FLAGS="-O3 -flto -fprofile-use=$WORKSPACE/pgo -fno-plt -fprofile-update=single -fprofile-partial-training -Wno-error=coverage-mismatch -Wno-error=missing-profile -fprofile-correction"

      export JAVA_HOME=/usr/lib/jvm/java-11
      export PATH=$JAVA_HOME/bin:$PATH
      cd $WORKSPACE/rocksdb
      export EXTRA_CFLAGS=${OPT_FLAGS}
      export EXTRA_CXXFLAGS=${OPT_FLAGS}
      export EXTRA_LDFLAGS=${OPT_FLAGS}
      export OPTIMIZE_LEVEL="-O3"

      make clean
      PORTABLE=1 DEBUG_LEVEL=0 make rocksdbjava -j$nproc DISABLE_WARNING_AS_ERROR=1 DISABLE_JEMALLOC=1
      ```

7. Run the test to verify whether the GCC compilation optimization feature takes effect.

   Take the YCSB stress test as an example. For details, see [Kunpeng YCSB Test Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/testguide/tstg/kunpengycsbformong_11_0001.html).

   In the test, each RocksDB instance is bound to eight cores and runs with 16 threads. The dataset contains 100 million records with 256-byte values. Five YCSB client threads are used to execute YCSB workloads A to F in sequence. The combined use of GCC compilation optimization and memory allocation optimization yields a 10% performance improvement on average. [Figure 1](#performance-comparison-before-and-after-enabling-the-two-features) shows the comparison before and after optimization.

   **Figure 1** Performance comparison before and after enabling the two features<a id="performance-comparison-before-and-after-enabling-the-two-features"></a>

   ![Performance comparison before and after enabling the two features](figures/performance-comparison-features-combined.png)

## Security Check and Hardening

Address space layout randomization (ASLR) is a security technology against buffer overflow. It randomizes the layout of linear areas such as heap, stack, and shared library mapping to make it difficult for attackers to predict target addresses and directly locate code, thereby preventing overflow attacks.

```bash
echo 2 > /proc/sys/kernel/randomize_va_space
cat /proc/sys/kernel/randomize_va_space
```

![Terminal screenshot showing the echo of randomize_va_space with a value of 2 after command execution](figures/en-us_image_0000002504021297.png)

## Change History

|Version| Date   | Description         |
|----------| ---------- | ---------------- |
|01| 2026-09-30 | This is the first official release. |
