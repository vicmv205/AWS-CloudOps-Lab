# AWS CloudOps Lab

I built a two-instance AWS network and tested whether a private service could accept internal traffic without a direct internet route. I also simulated a CPU spike on the public instance, investigated it in Linux, and verified recovery in CloudWatch.

[Lab screenshots](evidence/README.md) · [Network design and verification](architecture/network-design.md) · [CPU incident report](#cpu-incident-report)

## Network design

```mermaid
flowchart TB
    Client[SSH client] -->|SSH via internet gateway| Public
    subgraph VPC[AWS VPC]
        Public[Public subnet EC2 instance] -->|TCP 8080 via private IP| Private[Private subnet EC2 instance]
    end
```

| Check | Result |
|---|---|
| Administrative access | Connected to the public EC2 instance over SSH and used it as a jump host to reach the private instance. |
| Internal service | Verified that the public instance could reach the private service on TCP port 8080. |
| Routing | Confirmed that the public subnet had an internet gateway route and the private subnet had no default route to an internet gateway or NAT gateway. |

The VPC local route provided a path between subnets. Security groups controlled which connections were permitted. The service also had to listen on an address reachable from the public instance.

## CPU incident report

**Scope.** This was a controlled exercise on the public EC2 instance.

| Stage | Observation or action |
|---|---|
| Detection | I configured a CloudWatch CPU utilization alarm with an 80% threshold and generated CPU load. The alarm entered the ALARM state. |
| Investigation | I connected over SSH and used `top` to identify the processes consuming CPU. |
| Resolution | I stopped the processes responsible for the simulated load. |
| Verification | I confirmed that CPU utilization fell and the CloudWatch alarm returned to OK. |

CloudWatch showed which instance was under load. Linux process data identified the source. Checking both after stopping the workload confirmed recovery at the host and monitoring levels.

## Work in progress

I’m practicing Linux permissions, process management, service checks with `systemctl`, and log review with `journalctl`. My next lab will cover deploying Nginx, diagnosing a service failure, and verifying recovery.
