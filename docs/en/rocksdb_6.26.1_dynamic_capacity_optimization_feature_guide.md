# RocksDB 6.26.1 Dynamic Capacity Optimization Feature Guide

<!-- md-trans-meta sourceCommit=9fdc25c6fe6c313ec75cc53a5ee8ff74e84190d8 translatedAt=2026-11-13T05:57:20.650Z pushedAt=2026-11-16T02:42:45.546Z nl=2 -->

This document introduces the RocksDB 6.26.1 dynamic capacity optimization feature. This feature dynamically adjusts the capacity ratio between adjacent levels, expands the capacity of deeper levels, and reduces the number of levels that queries need to access as well as unnecessary compaction. This document is intended for users who need to lower read/write amplification and improve read/write performance.

## Feature Description

### Overview

This document mainly describes the principle, installation, and usage of the RocksDB 6.26.1 dynamic capacity optimization feature.
The original level compaction in RocksDB uses a fixed level capacity growth ratio. Under continuously growing data volume and mixed read/write loads, this strategy may increase the number of levels that queries need to access, and trigger compaction immediately when a new level is enabled, causing extra I/O overhead and affecting read/write performance. The dynamic level capacity optimization feature dynamically adjusts the capacity ratio between adjacent levels, expands the amount of data that the deeper levels can hold, and reduces the number of levels that queries need to access as well as unnecessary compaction, thereby lowering read/write amplification and improving read/write performance. This feature does not change the MemTable, WAL, or SST file format.

### Principles

The traditional Log-Structured Merge-Tree (LSM-Tree) design mainly targets high-throughput write operations, but suffers from low read efficiency, especially for range queries. This feature introduces a new strategy that dynamically adjusts the capacity ratio between adjacent levels to increase the capacity of deeper levels, thereby reducing the number of I/O operations required by queries. In a traditional LSM-Tree, the capacity of each level increases by a constant factor `T`. This optimization introduces an additional scaling factor `c` (`c` < 1). With this strategy, the capacity of deeper levels can gradually increase, reducing the number of levels that queries must access and lowering query complexity. In addition, when a level reaches its capacity limit, the traditional strategy introduces a new level and immediately triggers compaction. With this optimization, when a new level is introduced, the previous level has already grown large enough to hold all current data. Therefore, no immediate compaction is required, which also improves write performance.

## Verified Environments

This document provides guidance based on specific environments. Before performing operations, ensure that your hardware and software meet the requirements.

**Table 1** Hardware requirement

| Item | Specification |
| ---- | ---- |
| CPU | Kunpeng 950 processor |

**Table 2** OS and software requirements<a id="os-and-software-requirements"></a>

| Item | Version | How to Obtain |
| --- | --- | --- |
| OS | openEuler 24.03 LTS SP3 | [openEuler 24.03 LTS SP3 image download page](https://repo.huaweicloud.com/openeuler/openEuler-24.03-LTS-SP3/ISO/aarch64/openEuler-24.03-LTS-SP3-everything-aarch64-dvd.iso) |
| OS | openEuler 22.03 LTS SP4 | [openEuler 22.03 LTS SP4 image download page](https://repo.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso) |
| RocksDB | 6.26.1 | [RocksDB 6.26.1 source code repository](https://github.com/facebook/rocksdb/tree/v6.26.1) |
| GCC | 12.3.1 (24.03 LTS SP3) | Install it using Yum. |
| GCC | 12.3.1 (22.03 LTS SP4) | [GCC 12.3.1 package download address](https://mirrors.huaweicloud.com/kunpeng/archive/compiler/kunpeng_gcc/gcc-12.3.1-2025.06-aarch64-linux.tar.gz) |
| Java | 11 | Install it using Yum. |
| Dynamic capacity optimization patch | `0004_dynamic_capacity_opt.patch` | [Patch acquisition path](https://gitcode.com/boostkit/rocksdb/tree/master/src/rocksdb-6.26.1/feature-patches) |

## Feature Installation and Usage

The RocksDB dynamic capacity optimization feature is developed for RocksDB 6.26.1 and is provided as a patch file. To install and use this feature, apply the patch file to the RocksDB source code and then compile RocksDB.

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

4. Obtain the patch file of the optimization feature and upload it to the `$HOME` directory.

   For details about how to obtain the patch file, see [Table 2](#os-and-software-requirements).

5. Run the following commands to apply the dynamic capacity optimization feature patch. If no output is displayed, the patch is successfully applied.

   ```bash
   cd $HOME/rocksdb
   git apply --whitespace=nowarn 0004_dynamic_capacity_opt.patch
   ```

6. Compile the RocksDB JAR packages and related dynamic libraries to use the dynamic capacity optimization feature.

   1. Compile the JAR packages and related dynamic libraries of RocksDB.

      ```bash
      make clean
      PORTABLE=1 DEBUG_LEVEL=0 make rocksdbjava -j$nproc DISABLE_WARNING_AS_ERROR=1 DISABLE_JEMALLOC=1
      ```

   2. Replace the JAR package in the local Maven repository.

      ```bash
      cd $HOME/rocksdb
      cp java/target/rocksdbjni-6.26.1-linux64.jar \
         ~/.m2/repository/org/rocksdb/rocksdbjni/6.26.1/rocksdbjni-6.26.1.jar
      cp java/target/rocksdbjni-6.26.1-linux64.jar.sha1 \
         ~/.m2/repository/org/rocksdb/rocksdbjni/6.26.1/rocksdbjni-6.26.1.jar.sha1
      ```

7. Run the YCSB test to verify whether the dynamic capacity optimization feature takes effect.

   The combination of the five features—prefetch optimization, CRC32 optimization, filter optimization, dynamic capacity optimization, and HashSearch optimization—yields a 10% performance improvement across YCSB workloads A to F on average. [Figure 1](#performance-comparison-before-and-after-enabling-the-five-features) shows the performance comparison before and after optimization.

   **Figure 1** Performance comparison before and after enabling the five features<a id="performance-comparison-before-and-after-enabling-the-five-features"></a>

   ![Bar chart for performance comparison on YCSB workloads A to F before and after enabling the five features, showing a significant performance improvement after feature enablement](figures/performance-comparison-features-combined.png)

## Security Check and Hardening

Address space layout randomization (ASLR) is a security technology against buffer overflow. It randomizes the layout of linear areas such as heap, stack, and shared library mapping to make it difficult for attackers to predict target addresses and directly locate code, thereby preventing overflow attacks.

```bash
echo 2 > /proc/sys/kernel/randomize_va_space
cat /proc/sys/kernel/randomize_va_space
```

![ASLR security check](figures/en-us_image_0000002504021297.png)

## Change History

|Version| Date   | Description         |
|----------| ---------- | ---------------- |
|01| 2026-09-30 | This is the first official release. |
