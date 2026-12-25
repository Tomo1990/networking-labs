# Lab XX: [Lab Name]

**Date completed:** <!-- e.g. 3 January 2027 -->
**Time taken:** <!-- e.g. 45 minutes -->
**Network+ objectives covered:** <!-- e.g. 1.4 IP addressing, 2.1 switching -->

## 🎯 Objective
<!-- One or two sentences on what this lab builds and why. -->

## 🗺️ Topology
![Topology](./topology.png)

## 📋 IP Addressing Plan
| Device | Interface | IP address | Subnet mask | Gateway |
|---|---|---|---|---|
| R1 | G0/0 | | | n/a |
| PC1 | Fa0 | | | |

## ⚙️ Configuration
Key commands are below. Full configs are in [`/configs`](./configs).

```
! paste the important parts of your config here
```

## ✅ Verification
| Test | Command | Expected result | Result |
|---|---|---|---|
| PC1 to PC2 connectivity | `ping 192.168.x.x` | Replies received | ✅ |
| Interfaces up | `show ip interface brief` | up / up | ✅ |

![Verification screenshot](./screenshots/verification.png)

## 🔧 Problems I Hit and How I Fixed Them
<!-- Employers value this section most. Be honest, because small mistakes count too. -->
| Problem | Cause | Fix |
|---|---|---|
| <!-- e.g. PC1 couldn't ping PC3 --> | <!-- e.g. Router port was administratively down --> | <!-- e.g. Ran `no shutdown` on G0/1 --> |

## 🔐 Security Relevance
<!-- How does this concept apply to security? e.g. VLANs separate departments so a compromised Sales PC can't directly reach IT systems. -->

## ☁️ Cloud Equivalent
<!-- How would this look in AWS? e.g. Subnets and route tables in a VPC; security groups play a similar role to ACLs. Link to your cloud lab once it's built. -->

## 💡 Key Takeaways
- 
- 
- 

## 📁 Files
- `lab.pkt` is the Packet Tracer file
- `configs/` holds the `show running-config` output for each device
- `screenshots/` holds the verification evidence
