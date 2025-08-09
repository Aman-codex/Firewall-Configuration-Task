# Firewall Configuration Task


## 🎯 Objective
Configure and test basic firewall rules to allow or block specific network traffic.

---

## 🛠 Tools Used
- **Linux**: UFW (Uncomplicated Firewall)


This project shows how to block and allow specific ports using UFW in Linux.

## Commands Used:
sudo ufw enable

* sudo ufw deny 23/tcp

* sudo ufw allow 22/tcp

* sudo ufw status numbered

* sudo ufw delete deny 23/tcp

Screenshots:
See the screenshots folder for proof of commands run.


# Summarize how firewal filters traffic.



A firewall filters traffic by checking each data packet that tries to enter or leave your system against a set of rules.

* If the packet matches an "allow" rule, it’s let through.

* If it matches a "deny" rule, it’s blocked.

* Inbound rules control traffic coming into your system.

* Outbound rules control traffic going out of your system.
