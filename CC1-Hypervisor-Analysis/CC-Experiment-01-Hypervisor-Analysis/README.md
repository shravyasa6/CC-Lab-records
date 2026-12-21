# Performance Analysis of Type-1 and Type-2 Hypervisors

## Introduction

This repository documents CC1 – Cloud Computing Experiment 01, focusing on the performance analysis of Type-1 and Type-2 hypervisors.

The experiment explores the differences between:

- **Type-1 Hypervisor:** Proxmox VE (KVM)
- **Type-2 Hypervisor:** VMware Workstation

The objective is to understand how hypervisor architecture affects virtual machine performance, CPU throughput, latency, and virtualization overhead.

## Objectives

- Understand Type-1 and Type-2 hypervisor architectures.
- Study Proxmox VE and VMware Workstation.
- Understand CPU benchmarking using Sysbench.
- Compare performance metrics such as events per second and latency.
- Analyze virtualization overhead.

## Experimental Configuration

The reference benchmark used the following configuration:

| Parameter | Configuration |
|---|---|
| Virtual CPUs | 2 |
| Memory | 2048 MB (2 GB) |
| Virtual Disk | 20 GB |
| Guest OS | Ubuntu 22.04.5 LTS |
| Benchmark Tool | Sysbench |
| Prime Number Limit | 20,000 |

## Benchmark Command

```bash
sysbench cpu --cpu-max-prime=20000 run
```

## Performance Analysis

The benchmark compares CPU performance using:

- Total execution time
- Total number of events
- Events per second (throughput)
- Minimum, average and maximum latency

### Key Findings

The reference benchmark reported:

| Metric | Proxmox VE | VMware Workstation |
|---|---:|---:|
| Events per Second | 1689.43 | 983.84 |
| Total Events | 16,903 | 9,842 |
| Average Latency | 0.59 ms | 1.02 ms |
| Minimum Latency | 0.57 ms | 0.81 ms |
| Maximum Latency | 1.09 ms | 4.38 ms |

**Observation:** In the reported benchmark, Proxmox VE achieved higher CPU throughput and lower latency than VMware Workstation.

## Performance Comparison

The following comparison visualization is included as reference material:

![Hypervisor Performance Comparison](CC-Experiment-01-Hypervisor-Analysis/screenshots/comparison/01-hypervisor-performance-comparison.png)

## Hypervisor Architecture

### Type-1 Hypervisor
- Runs directly on physical hardware.
- Provides hardware-level virtualization.
- Example: Proxmox VE using KVM.

### Type-2 Hypervisor
- Runs on top of a host operating system.
- Shares host resources with virtual machines.
- Example: VMware Workstation.

## Conclusion

The reference benchmark illustrates that hypervisor architecture can influence CPU throughput and latency.

Type-1 hypervisors can offer lower virtualization overhead, while Type-2 hypervisors provide a convenient environment for development, testing and learning.

Actual performance depends on hardware configuration, software versions and workload.

## Repository Structure

```text
CC1-Hypervisor-Analysis/
│
├── CC-Experiment-01-Hypervisor-Analysis/
│   ├── images/
│   ├── results/
│   │   └── performance-analysis.md
│   ├── screenshots/
│   │   └── comparison/
│   └── README.md
│
└── README.md
```

## Reference

Benchmark configuration, measurements and visualizations are based on the referenced experiment materials. They are included for educational comparison and are not claimed as independently conducted measurements.
