# AWS CloudOps lab evidence

[Project overview](../README.md) · [Network design](../architecture/network-design.md)

Start with the [HTTP response from the private instance](access/22-internal-8080.png), then compare the [CloudWatch alarm](cloudwatch/27-in-alarm.png) with the [recovery graph](cloudwatch/28-recovery.png). The screenshots cover several lab sessions. Black bars hide identifiers and connection details. Private addresses remain visible so the route and access tests can be followed.

## Network setup

| Question | Evidence | What to look for |
|---|---|---|
| How was the VPC divided? | [VPC settings](network/01-vpc.png) · [Public subnet](network/03-public-subnet.png) · [Private subnet](network/04-private-subnet.png) · [Subnet list](network/05-subnets.png) | The two /24 subnets fit within 10.0.0.0/16. Both appear as available. |
| Which subnet has an internet route? | [Gateway](network/06-internet-gateway.png) · [Public routes](network/07-public-route-table.png) · [Private routes](network/08-private-route-table.png) | The public table includes 0.0.0.0/0 via the internet gateway. The private table has only the local VPC route. |
| What was configured initially? | [Public group setup](network/09-public-group.png) · [Private group details](network/10-private-group.png) · [SSH source rule](network/18-ssh-rule.png) | The setup screens show restricted SSH access to the public host and TCP 8080 for the private service. |
| Which ports appear in the expanded rules? | [Public outbound](network/17-public-outbound.png) · [Private inbound](network/16-private-inbound.png) | Both show TCP 22 and 8080. The outbound destinations are in the private subnet. |
| Which instances were running? | [Public EC2](network/11-public-ec2.png) · [Private EC2](network/13-private-ec2.png) | The private host has address 10.0.2.40 and no public IPv4 address. |

The [additional networking view](network/12-network-view.png) shows a different public instance from the SSH test. Alternate views of the [public](network/15-public-routes.png) and [private](network/14-private-routes.png) route tables show the same routing distinction.

## SSH and application checks

1. The [unsuccessful SSH attempt](access/19-ssh-failure.png) ended with a connection closure. The screenshot alone does not establish why.
2. The [successful login](access/20-ssh-success.png) shows an Amazon Linux session on the public instance.
3. The [second SSH connection](access/21-ssh-jump.png) shows the shell moving from the public host to 10.0.2.40.
4. The [HTTP check](access/22-internal-8080.png) shows `curl http://10.0.2.40:8080` returning “Private EC2 application is working!” from the public host. This tests the internal path to the application.

## CloudWatch incident

| Stage | Observed result |
|---|---|
| [Baseline](cloudwatch/25-cpu-baseline.png) | Both CPU series stayed below 1% during the displayed window. |
| [Alarm condition](cloudwatch/26-alarm-threshold.png) | The alarm evaluates CPU utilization above 80% for two data points within ten minutes. |
| [In alarm](cloudwatch/27-in-alarm.png) | CPU utilization reached approximately 100% and the alarm entered the red state. |
| [Recovery](cloudwatch/28-recovery.png) | CPU utilization fell below the threshold and the alarm returned to OK. |

## Linux practice

- [File permissions](linux/23-linux-permissions.png) shows `chmod 640 practice.txt` followed by `ls -l`. The owner can read and write, the group can read, and others have no access.
- [Process management](linux/24-linux-processes.png) shows a separate exercise using `ps -p` and `kill` to stop a sleep process and check that its PID is gone.
