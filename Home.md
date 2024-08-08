# Web Application Firewall (WAF) for Muraqib POC Cluster on OCI

## Overview

The Web Application Firewall (WAF) for the **Muraqib POC Cluster** on Oracle Cloud Infrastructure (OCI) is designed to protect web applications by filtering and monitoring HTTP/HTTPS requests. Our WAF is deployed behind our **safee Gateway** and in front of the **Load Balancer**, providing a robust security layer that ensures application availability and prevents common web vulnerabilities.

### WAF Architecture

- **safee Gateway**: Directs traffic to the WAF for inspection before reaching the Load Balancer.
- **WAF**: Inspects incoming traffic, applies predefined rules, and filters malicious requests.
- **Load Balancer**: Balances the load between multiple application servers, ensuring high availability and reliability.

<!--- *Below is a diagram illustrating the flow of traffic through the safee Gateway, WAF, and Load Balancer.* -->
<!--- this is a comment -->
[comment]: # (this is a comment)
[//]: # (this is a comment)
[comment]: comment

![waf_logs_function_events](https://github.com/user-attachments/assets/f2f97869-38cb-44ce-974c-3499a4fc3606)

## Policies

### All Recommended Protection Capabilities

- **Rule Name**: `all-recommended-protection-capabilities`
- **Protection Capabilities**: 20
- **Default Action Name**: Pre-configured 401 Response Code Action
- **Body Inspection**: Enabled

This policy enforces a comprehensive set of protection capabilities, inspecting request bodies to detect and block a wide range of potential threats.

## Protection Rules

### SQL Injection (SQLi)

- **Rule ID**: `942270`
  - Common SQLi attacks for various databases.
  - Body Inspection: **No**
- **Rule ID**: `9420000`
  - Collaborative SQLi Filters for multiple database systems.
  - Body Inspection: **Yes**

### Cross-Site Scripting (XSS)

- **Rule ID**: `941140`
  - Filters for Category 4 XSS attempts.
  - Body Inspection: **No**
- **Rule ID**: `9410000`
  - Collaborative XSS Filters for HTTP requests.
  - Body Inspection: **Yes**

### Remote Code Execution (RCE)

- **Rule ID**: `9320001`
  - Windows RCE Filters.
  - Body Inspection: **Yes**
- **Rule ID**: `9320000`
  - Unix RCE Filters.
  - Body Inspection: **Yes**

### Local File Inclusion (LFI)

- **Rule ID**: `930120`
  - OS File Access.
  - Body Inspection: **No**
- **Rule ID**: `9300000`
  - Collaborative LFI Filters.
  - Body Inspection: **Yes**

### HTTP Protocol Protection

- **Rule ID**: `920320`
  - Missing User-Agent Header.
  - Body Inspection: **No**
- **Rule ID**: `920300`
  - Missing Accept Header.
  - Body Inspection: **No**

### Miscellaneous Protection

- **Rule ID**: `200000`
  - Enable XML request body parser.
  - Body Inspection: **No**
- **Rule ID**: `200001`
  - Enable JSON request body parser.
  - Body Inspection: **No**
