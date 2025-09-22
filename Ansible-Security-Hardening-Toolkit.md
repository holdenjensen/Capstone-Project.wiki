# Project Idea 2: Ansible Security Hardening Toolkit

## Problem Statement
Organizations often struggle to consistently enforce secure configurations across their systems. Manual hardening is error-prone and time consuming, leaving gaps that attackers can exploit. Standards such as the CIS Benchmarks provide guidance, but applying them manually to every system is not realistic in large or dynamic environments.  
**The problem is the lack of an automated and reliable method for applying baseline security controls across Linux servers.**

## Proposed Solution
This project will develop an Ansible-based toolkit to automate system hardening according to selected CIS Benchmark controls. Using a set of playbooks, administrators will be able to apply consistent configurations across Rocky Linux servers. The toolkit will include tasks for enforcing password policies, configuring logging, and disabling unnecessary services. This solution provides a scalable way to improve security posture with minimal manual intervention.

## Scope
- Develop Ansible playbooks for Rocky Linux 8.6.  
- Implement a small set of CIS controls (password policy, logging, service configuration).  
- Test the toolkit on a controlled lab environment.  
- Provide documentation on how to run the playbooks.  
- Will not include full CIS coverage, Windows systems, or enterprise deployment.  

## References
1. Center for Internet Security. (2024). *CIS Benchmarks*. Retrieved from https://www.cisecurity.org/cis-benchmarks  
2. Red Hat. (2024). *Ansible Documentation*. Retrieved from https://docs.ansible.com/  
3. NIST. (2020). *Guide to General Server Security* (SP 800-123).  