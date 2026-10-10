# Study Notes: Introduction to Load Balancing & Auto Scaling

*Reference: Course Slides 214–219 & Lecture Transcript*

---

## 1. Context: Moving to AWS Solutions Architecture

* As architectures transition from single-server setups to resilient production systems, multiple AWS services work together to deliver robust, enterprise-grade workloads.
* In typical multi-tier architectures:
* **Compute Tier**: Web and application servers run on Amazon EC2 instances across multiple Availability Zones.
* **Elastic Load Balancer (ELB)**: Sits in front of the compute tier to distribute incoming client traffic evenly across healthy backend instances.
* **Auto Scaling Group (ASG)**: Manages and scales the compute fleet dynamically according to workload demands and health conditions.



---

## 2. Core Architectural Pillars

### A. High Availability (HA)

* **Definition**: The ability of a system to remain continuously operational and responsive despite component failures (e.g., hardware faults, instance crashes) or unexpected traffic surges.
* **AWS Implementation**:
* In the AWS Cloud, High Availability is achieved primarily by deploying workloads across **multiple Availability Zones (Multi-AZ)** within a region.
* Even if an entire Availability Zone experiences a failure or maintenance outage, the application continues running seamlessly from healthy instances in redundant AZs.



### B. Scalability

* **Definition**: The capacity of a system to adjust compute and throughput resources up or down to match real-time application demand.
* **Primary Objective**: Accommodates traffic peaks without service degradation while scaling in during low-usage windows to **optimize cost**.

---

## 3. High Availability Architecture: ELB + Multi-AZ

```
                         [ Internet / Clients ]
                                    │
                                    ▼
                      [ Elastic Load Balancer (ELB) ]
                                    │
               ┌────────────────────┴────────────────────┐
               │                                         │
        [ AZ 1 Subnet ]                           [ AZ 2 Subnet ]
      ┌─────────────────┐                       ┌─────────────────┐
      │  EC2 (Active)   │                       │  EC2 (Active)   │
      │  EC2 (Fails ✗)  │                       │  EC2 (Active)   │
      └─────────────────┘                       └─────────────────┘
         (Auto Scaling Group spans both Availability Zones)

```

* **Health Check Routing**: If an individual instance fails, the ELB detects it and automatically stops routing traffic to that instance.
* **Zonal Resiliency**: If an entire Availability Zone fails, ELB redirects all incoming requests to the surviving AZ.
* **Capacity Management**: The Auto Scaling Group detects unhealthy instances and provisions replacements in healthy AZs.

---

## 4. Scaling Strategies: Vertical vs. Horizontal

| Attribute | Vertical Scaling (Scale Up / Down) | Horizontal Scaling (Scale Out / In) |
| --- | --- | --- |
| **Mechanism** | Change the instance hardware type/size (e.g., resizing from `m5.large` [2 vCPU, 8 GB RAM] to `m5.24xlarge` [96 vCPU, 384 GB RAM]). | Add or remove instances of the same size to/from a fleet. |
| **Terminology** | **Scale Up** (increase size) / **Scale Down** (decrease size) | **Scale Out** (add servers) / **Scale In** (remove servers) |
| **Process** | Requires stopping the instance, changing the instance type, and starting it again. | Seamless; new instances launch and register behind the load balancer without downtime. |
| **Limitations** | **Hardware ceilings**: Bound by the maximum instance size offered by the cloud provider. Introduces downtime during resizing. | Virtually unlimited scaling capacity; distributed across multiple AZs. |
| **Best Suited For** | **Non-distributed / Stateful workloads**: Traditional relational databases (e.g., self-managed databases on EC2) where clustering is complex. | **Distributed / Stateless workloads**: Web applications, REST APIs, microservices, container workloads, and big data processing. |

---

## 5. Architectural Synergy: ELB + ASG

* **High Availability and Scalability go hand-in-hand**:
* **ELB** handles traffic distribution and failure isolation.
* **ASG** handles automated instance lifecycle management and dynamic capacity scaling.


* Together, they form the standard foundational architecture for resilient, cost-effective web tiers in AWS.

## 6. Supported Target Types

An Elastic Load Balancer does not only route traffic to EC2 instances; it supports four primary backend target types:

* **Amazon EC2 Instances**: Standard virtual machines running web or application servers across multiple Availability Zones.
* **Containers (Amazon ECS & EKS)**: Microservices and containerized workloads running in managed container services (with native dynamic host-port mapping support).
* **IP Addresses (Private IPs)**:
* Targets within the VPC (e.g., specific secondary ENIs).
* **On-Premises Servers (Hybrid Cloud)**: Enables hybrid architectures where an ELB in AWS distributes traffic to on-premises servers via private IP addresses over **AWS Site-to-Site VPN** or **AWS Direct Connect (DX)**.


* **AWS Lambda Functions**: Serverless HTTP/HTTPS request handling, triggering serverless code directly on incoming requests without provisioning compute servers.

---

## 7. Common Features of the Elastic Load Balancer Family

Regardless of the specific ELB type, the load balancer family shares foundational operational capabilities:

* **Regional Scope & High Availability**:
* ELB is a regional managed service.
* It automatically scales its underlying infrastructure and distributes load across multiple Availability Zones (Multi-AZ) to protect against data center-level outages.


* **Single DNS Entry Point**:
* AWS does not provide fixed static IPs for standard ALBs; instead, AWS provides a fully qualified domain name (FQDN) (e.g., `app-elb-123456789.us-east-1.elb.amazonaws.com`).
* AWS manages scaling and rotates the underlying IP addresses behind this DNS name transparently.


* **Dual-Stack Networking**:
* Supports both **IPv4** and **IPv6** traffic simultaneously under the same DNS hostname.


* **Wide Protocol Coverage**:
* Supports Layer 7 and Layer 4 protocols: HTTP, HTTPS, HTTP/2, WebSocket, gRPC, TCP, UDP, and TLS (supported protocols vary by specific ELB type).


* **Automated Health Checks**:
* Continuously probes registered targets on specified paths and ports (e.g., HTTP GET `/health` on port 80).
* Automatically isolates degraded or failed targets: stops sending requests to unhealthy targets and resumes traffic delivery only when they pass consecutive health probes.



---

## 8. SSL/TLS Termination (Offloading)

### Understanding SSL/TLS

* **HTTPS** is HTTP secured by **TLS (Transport Layer Security)**, providing encryption in transit, data integrity, and server authentication.
* Establishing encrypted sessions requires an SSL/TLS X.509 certificate.

### How SSL/TLS Termination Works on ELB

* Rather than requiring each backend EC2 instance or container to install certificates and handle cryptographic handshakes, the certificate is bound directly to the **ELB Listener**.
* **Two-Step Connection Model**:
1. **Client to ELB**: A secure, encrypted TLS connection is negotiated and terminated at the load balancer.
2. **ELB to Backend Targets**: ELB establishes a separate connection to downstream application servers over the internal private VPC network (either plain HTTP or re-encrypted).


* **Key Benefit**: Offloads CPU-intensive cryptographic handshakes and encryption operations from backend application servers, freeing resources for business logic.

---

## 9. Key AWS Service Integrations

ELB serves as a central traffic hub in cloud architectures and integrates natively with core AWS services:

```
                           [ Amazon Route 53 ]
                                    │ (Alias Record: yourdomain.com -> ELB DNS)
                                    ▼
[ Clients ] ──► [ AWS WAF ] ──► [ ELB ] ◄──► [ AWS Certificate Manager (ACM) ]
                                    │         (Free SSL/TLS Certificates)
                 ┌──────────────────┼──────────────────┐
                 ▼                  ▼                  ▼
          [ Amazon EC2 ]     [ Amazon ECS ]     [ AWS Lambda ]
          (Managed by ASG)   (Containers)       (Serverless)
                 │
                 ▼
       [ Amazon CloudWatch ]
     (Metrics & Access Logs)

```

1. **Auto Scaling Groups (ASG)**:
* Dynamically attaches newly provisioned instances to ELB target groups during scale-out.
* Gracefully drains and deregisters instances during scale-in without dropping in-flight user requests.


2. **Amazon Route 53 (DNS)**:
* Maps friendly custom domains (e.g., `api.example.com` or root apex `example.com`) directly to the ELB using **Route 53 Alias records** (at no query cost and with automatic IP update tracking).


3. **AWS Certificate Manager (ACM)**:
* Provisions, deploys, and automatically renews public SSL/TLS certificates attached directly to ELB HTTPS/TLS listeners.


4. **Amazon ECS (Elastic Container Service)**:
* Natively integrates with container tasks, allowing multiple tasks running on a single container instance to be registered using dynamic ephemeral ports.


5. **Amazon CloudWatch**:
* Collects real-time operational telemetry: active connection counts, request volume, target response times, healthy/unhealthy host counts, and HTTP error code breakdowns (`HTTPCode_ELB_5XX`, `HTTPCode_Target_4XX`).
* Supports exporting detailed connection and access logs to Amazon S3 for compliance and audit analysis.


6. **AWS WAF (Web Application Firewall)**:
* Inspects incoming web traffic at Layer 7 directly on the load balancer to block malicious requests (e.g., SQL Injection, Cross-Site Scripting, DDoS request floods) before reaching application targets.


7. **AWS Global Accelerator & CloudFront**:
* Can front ELBs globally, using the AWS global edge network to accelerate traffic ingest and provide Anycast static IP addresses for multi-region failover.

## 10. Security Group Architecture for Load Balancers & Backend Instances

Configuring Security Groups for an Elastic Load Balancer (such as an Application Load Balancer) and its downstream compute fleet is a fundamental pattern for both production architectures and the AWS Certified Solutions Architect exam.

---

### A. The Challenge: Dynamic Load Balancer IP Addresses

* An Application Load Balancer (ALB) scales automatically based on incoming traffic volume.
* AWS exposes the load balancer via a **DNS name**, not static IP addresses.
* Because the underlying IP addresses of the load balancer nodes can change or scale dynamically across Availability Zones, **you cannot hardcode or whitelist static CIDR IP ranges** for the load balancer in the backend EC2 Security Group.

---

### B. The Solution: Security Group Chaining (Referencing Security Group by ID)

AWS allows referencing one Security Group as the **Source** within another Security Group’s inbound rules.

Instead of allowing traffic from an IP address or CIDR block, you configure the backend Security Group to allow inbound traffic **exclusively from the Load Balancer's Security Group ID** (`sg-xxxxxxxx`).

```
[ Internet / Clients ]
       │
       │ Traffic on Port 80 / 443
       ▼
┌──────────────────────────────────────────────┐
│        Elastic Load Balancer (ALB)           │
│                                              │
│  Security Group: sg-loadbalancer (LB-SG)     │
│  • Inbound: Port 80/443 from 0.0.0.0/0       │
└──────────────────────┬───────────────────────┘
                       │
                       │ Traffic routed internally (e.g., Port 80)
                       ▼
┌──────────────────────────────────────────────┐
│          Backend EC2 Instances               │
│                                              │
│  Security Group: sg-application (App-SG)     │
│  • Inbound: Port 80 from sg-loadbalancer     │
│             (Direct Internet traffic BLOCKED)│
└──────────────────────────────────────────────┘

```

---

### C. Concrete Rule Configuration

#### 1. Load Balancer Security Group (`sg-loadbalancer` / `LB-SG`)

Must accept public traffic from internet clients.

| Type | Protocol | Port Range | Source | Description |
| --- | --- | --- | --- | --- |
| **HTTP** | TCP | `80` | `0.0.0.0/0` *(and `::/0` for IPv6)* | Allow inbound HTTP traffic from anywhere |
| **HTTPS** | TCP | `443` | `0.0.0.0/0` *(and `::/0` for IPv6)* | Allow inbound HTTPS traffic from anywhere |

*Outbound rule:* By default, allows all outbound traffic (`0.0.0.0/0`) to route requests to backend target instances.

---

#### 2. Backend Application Security Group (`sg-application` / `App-SG`)

Must strictly restrict ingress to traffic originating from the load balancer.

| Type | Protocol | Port Range | Source | Description |
| --- | --- | --- | --- | --- |
| **HTTP** | TCP | `80` *(or app port)* | **`sg-loadbalancer`** | Allow traffic **only** from the Load Balancer |

---

### D. Architectural & Security Benefits

1. **Enforces Strict Network Isolation**:
* Users attempting to bypass the load balancer (by discovering the EC2 instance's IP address directly) will be denied connection at the Security Group firewall layer.
* Ensures all incoming traffic must pass through the load balancer's inspection rules, SSL/TLS termination, and attached AWS WAF rules.


2. **Zero Maintenance During Scaling**:
* When AWS adds, scales, or changes the underlying ENIs and IP addresses of the ALB across Availability Zones, no rule modifications are necessary.


3. **Works for Both Public & Private Tiers**:
* This same pattern applies to multi-tier web architectures (e.g., Public ALB $\rightarrow$ Web Tier EC2 $\rightarrow$ Internal ALB $\rightarrow$ App Tier EC2), chaining security groups across each boundary layer.



---

### E. Exam Essentials Checklist

* **Exam Trap**: A scenario asks how to allow an EC2 web server to accept traffic only from an ALB.
* ❌ *Incorrect*: Place the ALB IP addresses into the EC2 Security Group inbound rule (ALB IPs are dynamic).
* ❌ *Incorrect*: Open port 80 to `0.0.0.0/0` on EC2 and rely solely on network routing.
* ❌ *Incorrect*: Use an Elastic IP on the ALB (standard ALBs do not support assigning Elastic IPs directly).
* **Correct**: Set the source of the EC2 instance's inbound security group rule to the **Security Group ID of the Load Balancer**.


## 11. Overview of AWS Load Balancer Types

AWS provides four distinct types of Elastic Load Balancers, each operating at a specific layer of the network model to serve different architectural needs:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Elastic Load Balancers                          │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
    ┌──────────────────────┬────────┴─────────────┬──────────────────────┐
    ▼                      ▼                      ▼                      ▼
Application (ALB)      Network (NLB)          Gateway (GWLB)         Classic (CLB)
 Layer 7               Layer 4                Layer 3                Layer 4 & 7
 HTTP, HTTPS,          TCP, UDP,              GENEVE / IP            HTTP, HTTPS,
 HTTP/2, gRPC, WS      TLS                    Traffic Inspection     TCP, SSL (Legacy)

```

1. **Application Load Balancer (ALB) — Layer 7**:
* The most popular and versatile load balancer for web applications and APIs.
* Operates at the **Application Layer (Layer 7)**.
* Understands and parses application-level data such as HTTP/HTTPS headers, URLs, cookies, and query strings.
* **Supported Protocols**: HTTP, HTTPS, WebSocket, HTTP/2, and gRPC.


2. **Network Load Balancer (NLB) — Layer 4**:
* Designed for ultra-high throughput and ultra-low latency.
* Operates at the **Transport Layer (Layer 4)**.
* Does not inspect application payloads or HTTP headers, allowing it to route raw network packets at wire speed.
* **Supported Protocols**: TCP, UDP, and TLS (Transport Layer Security over TCP).


3. **Gateway Load Balancer (GWLB) — Layer 3**:
* Purpose-built for deploying, scaling, and managing fleets of third-party network security appliances (firewalls, intrusion detection/prevention systems, deep packet inspection).
* Operates at the **Network / IP Layer (Layer 3)**.
* Unlike ALB and NLB, **GWLB does not serve user application traffic directly**; it transparently routes and intercepts packets for security inspection and monitoring.


4. **Classic Load Balancer (CLB) — Legacy (Layer 4 & 7)**:
* The previous-generation load balancer spanning both Layer 4 (TCP/SSL) and Layer 7 (HTTP/HTTPS).
* **Status**: Legacy. AWS strongly advises against using CLB for new workloads, recommending ALB or NLB instead.



---

## 12. Mapping Load Balancers to the OSI Network Model

To choose the right load balancer and succeed in architectural exam questions, understand how each ELB aligns with the **7-Layer OSI (Open Systems Interconnection) Model**:

```
 ┌───┬─────────────────────┬────────────────────────────┬────────────────────────┐
 │ # │ OSI Layer           │ Protocol Examples          │ AWS Load Balancer      │
 ├───┼─────────────────────┼────────────────────────────┼────────────────────────┤
 │ 7 │ Application Layer   │ HTTP, HTTPS, HTTP/2, gRPC  │ Application LB (ALB)   │
 │ 6 │ Presentation Layer  │ TLS / SSL, Encoding        │ (ALB / NLB TLS)        │
 │ 5 │ Session Layer       │ RPC, Sockets               │ —                      │
 │ 4 │ Transport Layer     │ TCP, UDP                   │ Network LB (NLB)       │
 │ 3 │ Network Layer       │ IP (IPv4, IPv6), GENEVE    │ Gateway LB (GWLB)      │
 │ 2 │ Data Link Layer     │ Ethernet, MAC Addresses    │ —                      │
 │ 1 │ Physical Layer      │ Fiber, Copper Cables, Air  │ —                      │
 └───┴─────────────────────┴────────────────────────────┴────────────────────────┘
 *Classic Load Balancer (CLB) operates across both Layer 4 and Layer 7 (Legacy).

```

### Layer-by-Layer Breakdown:

* **Layer 3 — Network Layer (IP Layer)**:
* **Role**: Handles routing and addressing—determines how packets travel across network boundaries.
* **ELB Fit**: **Gateway Load Balancer (GWLB)** operates at Layer 3 to intercept IP packets and route them through virtual inspection appliances using the GENEVE protocol.


* **Layer 4 — Transport Layer (TCP / UDP)**:
* **Role**: Responsible for end-to-end communication and packet delivery between source and destination:
* **TCP (Transmission Control Protocol)**: Connection-oriented, provides reliability, handshakes, and packet retransmission checks.
* **UDP (User Datagram Protocol)**: Connectionless ("send-and-forget"), lightweight, optimized for speed and real-time streaming.
* **TLS**: Provides cryptographic security on top of the transport layer.


* **ELB Fit**: **Network Load Balancer (NLB)** operates at Layer 4, handling raw TCP/UDP streams without reading application-layer content.


* **Layer 7 — Application Layer**:
* **Role**: Interacts directly with software applications, formatting and presenting user-facing requests and responses (HTTP methods, URL paths, cookies, status codes).
* **ELB Fit**: **Application Load Balancer (ALB)** operates at Layer 7, inspecting full HTTP requests to execute intelligent content-based routing.



---

## 13. Practical Architectural Comparison: When to Choose What

* **Choose ALB when**:
* Routing HTTP/HTTPS, microservices, REST APIs, or containerized applications.
* Routing decisions depend on request paths (e.g., `/api`), host headers (e.g., `app.domain.com`), or query parameters.
* You need integration with AWS WAF, AWS Cognito authentication, or direct invocation of AWS Lambda functions.


* **Choose NLB when**:
* Workloads require **ultra-low, sub-millisecond latency** or handle extreme request surges (tens of millions of requests per second).
* Applications use non-HTTP protocols (raw TCP, UDP, gaming servers, IoT MQTT brokers).
* Clients require **Static IP addresses** or **Elastic IPs** per Availability Zone for strict firewall allowlisting.
* Exposing backend services privately via AWS VPC PrivateLink.


* **Choose GWLB when**:
* You need to route all ingress/egress VPC traffic transparently through a pool of inline third-party network firewalls (e.g., Palo Alto, Fortinet, Check Point) or IDS/IPS appliances without complex network redesigns.
