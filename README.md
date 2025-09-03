# Whole School Shows Up — Bottleneck & Failure Analysis

## Objective
Your school-wide chat application, initially designed for a few friends, is now being used by the entire student body. As traffic increases, performance degradation and potential system collapse are concerns. This document estimates breaking points, identifies bottlenecks, and suggests monitoring and mitigation strategies.

---

## 1. Breaking Point Estimation

### Estimated Concurrent Users Before System Breaks
- **Server**: GCP e2-standard-2 (2 vCPUs, 8GB RAM)
- **Message Rate**: Each user sends 1 msg/sec
- **Message Size**: ~1 KB

| Component         | Assumption & Calculation                                          |
|------------------|------------------------------------------------------------------|
| WebSockets        | Each connection ~1 MB RAM per 1000 users (depends on socket library) |
| CPU               | Message processing ~1 ms per message → 1000 messages/sec = 1 CPU sec/sec |
| Network           | 1000 users × 1 KB/sec = 1 MB/sec                                  |
| Database (MongoDB)| Each message write ~2 ms → 1000 messages/sec = 2 CPU ms/sec       |

- **CPU is likely the limiting factor**: 2 vCPUs can roughly handle ~2000–3000 messages/sec comfortably with minimal latency.
- **Memory usage**: 8GB RAM supports ~5000–7000 WebSocket connections with lightweight messages.
- **Estimated breaking point**: ~5000 concurrent users sending 1 msg/sec.

**Limiting Factors:**  
1. CPU (message processing, DB writes, socket handling)  
2. Database I/O (MongoDB write latency under high load)  
3. Network bandwidth (less critical for text messages)

---

## 2. Reasoning with Estimates

### Assumptions:
- Each user sends **1 message/sec**
- Each message is **~1 KB**
- WebSocket connection overhead ~1 KB per user
- CPU cost per message: ~1 ms
- Memory per socket connection: ~1–2 MB per 1000 users

### Calculations:
- Messages/sec for 5000 users: 5000 msg/sec
- CPU usage: 5000 msg/sec × 1 ms/msg = 5 CPU-seconds/sec → 2 cores ≈ 50% utilization
- Memory usage: 5000 users × 1 KB/socket ≈ 5 MB (negligible)
- Network throughput: 5000 msg/sec × 1 KB = 5 MB/sec (~40 Mbps)

**Conclusion:** CPU and DB write throughput are the primary constraints.

---

## 3. Monitoring Plan & Implementation

### Metrics to Log:
1. CPU Usage per Core
2. Messages/sec
3. Memory Usage
4. DB Write Latency
5. WebSocket Connections Count

---

## 4. Mitigation Plan

### Short-Term:
- Increase server CPU: move to a higher-tier GCP instance (4 vCPUs, 16 GB RAM)
- Use Redis pub/sub for scaling WebSockets across multiple instances
- Database batching: write messages in bulk to reduce I/O overhead

### Long-Term:
- Horizontal scaling: multiple Node.js instances behind a load balancer
- Socket sharding: distribute users across different servers
- Database sharding or cloud-managed MongoDB with auto-scaling
- Message queue (e.g., Kafka) for write-heavy workloads to decouple DB writes from real-time messaging

---

## 5. System Diagram

```text
       ┌─────────────┐
       │  Frontend   │
       │ React + WS  │
       └─────┬───────┘
             │ WebSocket
             ▼
       ┌─────────────┐
       │  Node.js    │
       │  Socket.io  │
       └─────┬───────┘
             │
             ▼
       ┌─────────────┐
       │Redis/Kafka  │
       └─────┬───────┘
             │
             ▼
       ┌─────────────┐
       │ MongoDB     │
       │ Messages    │
       └─────────────┘
```

---

## 6. Summary

- **Breaking Point**: ~5000 concurrent users (CPU & DB are main bottlenecks)
- **Primary Bottleneck**: CPU & DB I/O
- **Monitoring**: CPU usage, messages/sec, DB write latency
- **Mitigation**: Scale vertically/horizontally, use Redis/Kafka, batch writes

