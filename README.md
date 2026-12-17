# hybrid-server-lab
Hybrid Windows/Linux server administration lab: hardening, automation, and documentation
cat > README.md <<'EOF'
# Hybrid Server Lab: Rocky Linux 10 STIG Hardening

Hardening a Rocky Linux 10 server toward the **DISA STIG for RHEL 10 (V1R3)**, automated with **Ansible**, measured before and after with **OpenSCAP**, and mapped to **NIST SP 800-53** controls.

## Environment
- Rocky Linux 10.3 (aarch64, minimal install) in a UTM virtual machine on an M2 MacBook Air
- ISO verified against the official SHA-256 checksum before install
- Ansible (core 2.22) run from the Mac over SSH with key-based login
- OpenSCAP with SCAP Security Guide 0.1.83, profile `xccdf_org.ssgproject.content_profile_stig`

## Results

| | Before | After |
|---|---|---|
| Rules passed | 158 | **208** |
| Rules failed | 243 | **194** (−49, 20% fewer) |
| OpenSCAP STIG score | 48.48% | **52.65%** |

Full reports are in [`scans/`](scans/). Open the `.html` files in a browser.

The playbook is **idempotent**: a second run reports `changed=0`.

## What the playbook does (`ansible/harden.yml`)

| Area | Change | NIST SP 800-53 |
|---|---|---|
| SSH | Root login disabled, empty passwords blocked, key login set explicitly | AC-6, IA-2, AC-17 |
| SSH | GSSAPI, Kerberos, host-based and .rhosts logins turned off | CM-7, AC-17 |
| SSH | Idle sessions dropped after 10 minutes | AC-12 |
| SSH | Verbose logging of logins | AU-3 |
| SSH | Session keys renegotiated every 1 GB or 1 hour | SC-8 |
| Firewall | firewalld allows SSH only (cockpit and dhcpv6-client removed); everything else rejected | SC-7, CM-7 |
| SELinux | Enforced as enforcing / targeted | AC-3(3) |
| Kernel | Redirects, source routing and forwarding off; reverse path filtering, SYN cookies, martian logging on | SC-5, SC-7 |
| Kernel | Address space randomization, restricted ptrace, BPF and kernel loading | SI-16, CM-6 |
| systemd | Ctrl+Alt+Delete reboot masked, debug shell masked | CM-7 |
| Packages | AIDE, SELinux tools, TLS logging tools installed | SI-7, CM-6 |
| Process | Scan → fix → rescan against a published baseline | CA-2, CM-2, CM-6 |

## SELinux test
To confirm SELinux was really enforcing, I configured SSH to also listen on port 2222.
SELinux blocked it (`avc: denied { name_bind } ... src=2222 ... permissive=0`) even though sshd runs as root.
I fixed it the targeted way with `semanage port -a -t ssh_port_t -p tcp 2222` instead of disabling SELinux, confirmed it worked, then removed the extra port.

## Verified from outside the server
- `nc` from the Mac: port 22 open, port 9090 (cockpit) refused
- `ssh root@server`: denied, with each attempt recorded in the journal

## How to run
```bash
cd ansible
ansible lab -m ping
ansible-playbook harden.yml -K --check   # dry run
ansible-playbook harden.yml -K           # apply
```

## What is left and why
- **auditd rules (~75 fails):** next phase
- **Password and lockout rules (~24):** need careful testing so admins are not locked out
- **Separate disk partitions:** require a reinstall
- **FIPS 140-2 rules:** cannot pass on Rocky Linux, which is not FIPS-validated
- **Windows Server half of the lab:** planned
EOF
