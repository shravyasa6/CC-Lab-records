# Performance Analysis of Type-1 and Type-2 Hypervisors

This repository contains the experimental setup, benchmark results, performance visualizations, screenshots, and technical analysis for comparing a Type-1 Hypervisor (**Proxmox VE**) and a Type-2 Hypervisor (**VMware Workstation**).

Both environments were configured with comparable Ubuntu virtual machines using **2 vCPU, 2 GB RAM, and 20 GB virtual disk**. The CPU benchmark uses Sysbench with a prime-number calculation limit of 20,000.

## Key Findings

The reference benchmark reported that Proxmox VE achieved higher CPU throughput and lower average latency compared to VMware Workstation.

- **Proxmox VE:** 1689.43 events per second.
- **VMware Workstation:** 983.84 events per second.
- **Average Latency (Proxmox):** 0.59 ms.
- **Average Latency (VMware):** 1.02 ms.

## Performance Visualizations

### 1. CPU Throughput Comparison

![CPU Throughput](CC-Experiment-01-Hypervisor-Analysis/images/events_per_second_comparison.png)

### 2. CPU Latency Comparison

![CPU Latency](CC-Experiment-01-Hypervisor-Analysis/images/latency_comparison.png)

### 3. Overall Performance Dashboard

![Performance Dashboard](CC-Experiment-01-Hypervisor-Analysis/images/overall_performance_dashboard.png)

### 4. Total Events Comparison

![Total Events](CC-Experiment-01-Hypervisor-Analysis/images/total_events_comparison.png)

## Benchmark Command

```bash
sysbench cpu --cpu-max-prime=20000 run
```

## Conclusion

The reference results demonstrate that Type-1 hypervisors can provide better CPU throughput and lower latency compared to Type-2 hypervisors under the tested configuration. However, actual performance depends on hardware, software configuration, and workload.
