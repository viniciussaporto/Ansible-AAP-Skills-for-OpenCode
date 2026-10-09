---
name: ansible-windows
description: "Managing Windows hosts with Ansible - the ansible.windows, community.windows, microsoft.ad and chocolatey.chocolatey collections; connection setup and troubleshooting for WinRM, PSRP and OpenSSH (Kerberos, NTLM, CredSSP, certificate auth, double-hop, ansible_shell_type); become/runas; win_shell vs win_command vs win_powershell; win_updates and win_reboot; path and quoting rules; DSC; execution environments with pypsrp/pywinrm/krb5 for AAP. Use for any task targeting Windows or mentioning win_* modules, WinRM, PSRP, PowerShell, Active Directory, IIS or Windows Update, and for errors such as 'the specified credentials were rejected', 'winrm or requests is not installed', HTTP 401/500 from WinRM, 'Server not found in Kerberos database' or 'Access is denied' on network shares."
metadata:
  version: "1.0.0"
---

# Ansible for Windows

## Overview
Windows targets differ in three ways that cause most failures: the transport (WinRM/PSRP/SSH and their auth layers), the shell (Windows PowerShell 5.1 executes the modules), and privilege (no sudo; `runas` and the network-credential double-hop). Get the connection matrix right first; module work is easy afterwards.

## Connection matrix
| Transport | Connection var | Auth options | Pick when |
|---|---|---|---|
| **PSRP** (recommended) | `ansible_connection: psrp` (`pypsrp`) | basic, certificate, negotiate, kerberos, ntlm, credssp | Anything new; faster and more robust than winrm; same server-side setup |
| WinRM | `ansible_connection: winrm` (`pywinrm`) | same set | Existing inventories |
| SSH | `ansible_connection: ssh` + `ansible_shell_type: powershell` | keys, password | Win32-OpenSSH already deployed; simplest firewall story; no double-hop problem |

Domain hosts → Kerberos (`kinit` on the execution node, or an AAP Machine credential with `user@REALM`). Workgroup or lab → NTLM or basic over HTTPS. Never basic over HTTP outside a lab.

`group_vars/windows.yml`:
```yaml
ansible_connection: psrp
ansible_psrp_protocol: https
ansible_port: 5986
ansible_psrp_auth: kerberos            # negotiate | ntlm | credssp | basic | certificate
ansible_psrp_cert_validation: ignore   # only until listeners carry CA-issued certificates
ansible_psrp_connection_timeout: 30
ansible_psrp_operation_timeout: 60
ansible_psrp_read_timeout: 90          # must exceed operation_timeout
ansible_user: svc-ansible@CORP.EXAMPLE.COM   # realm in UPPER CASE for Kerberos
# winrm equivalents: ansible_winrm_transport, ansible_winrm_scheme, ansible_winrm_server_cert_validation,
#   ansible_winrm_operation_timeout_sec, ansible_winrm_read_timeout_sec, ansible_winrm_kerberos_delegation
```
Target prerequisites: PowerShell 5.1+, an HTTPS listener (`New-Item WSMan:\localhost\Listener -Transport HTTPS -Address * -CertificateThumbPrint <thumb>`, firewall 5986), `Set-Item WSMan:\localhost\Service\Auth\Kerberos $true`, and `WSMan:\localhost\Shell\MaxMemoryPerShellMB` raised to 2048 for large installs or updates. The old `ConfigureRemotingForAnsible.ps1` is legacy: configure the listener via GPO or DSC, or use SSH.
SSH: `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`, start `sshd`, optionally set the `DefaultShell` registry value to `powershell.exe`. `ansible_shell_type: powershell` is mandatory, otherwise Ansible assumes `sh`.

## Execution environment for Windows targets
```
# requirements.txt
pypsrp[kerberos,credssp]
pywinrm[kerberos,credssp]      # only while winrm connections remain
# bindep.txt
krb5-devel [platform:rpm]
krb5-workstation [platform:rpm]
gcc [platform:rpm compile]
# requirements.yml
collections:
  - ansible.windows
  - community.windows
  - microsoft.ad
  - chocolatey.chocolatey
```
Add `/etc/krb5.conf` (realm, KDCs, `dns_lookup_kdc = true`) via `additional_build_steps`. In AAP a Machine credential whose username is `user@REALM` makes the job obtain a Kerberos ticket before running; execution nodes need DNS and KDC reachability and clocks within Kerberos tolerance.

## Module map (verify options with `ansible-doc <fqcn>`; modules move between collections)
| Need | Module | Notes |
|---|---|---|
| Ping, facts | `ansible.windows.win_ping`, `ansible.windows.setup` | `gather_subset` supported |
| Run PowerShell, structured | `ansible.windows.win_powershell` | `$Ansible.Changed`, `$Ansible.Result`, `$Ansible.Failed`; `parameters:`; `executable: pwsh` for PowerShell 7 |
| Run command or script | `ansible.windows.win_shell` (PowerShell: pipes, `$env:`) / `win_command` (no shell; `argv`) | always `changed_when`; `creates`/`removes` supported |
| Files | `win_copy`, `win_template`, `win_file`, `win_stat`, `win_find`, `win_get_url`, `win_acl`, `win_owner`; `community.windows.win_lineinfile` | |
| Packages | `win_package` (MSI/EXE; `product_id`, `arguments`, `expected_return_code`), `win_feature`, `win_optional_feature`, `chocolatey.chocolatey.win_chocolatey` | `win_package` needs `product_id` or `creates_path` for idempotency |
| Services, tasks | `win_service`, `win_service_info`, `win_wait_for`; `community.windows.win_scheduled_task`, `win_wait_for_process` | |
| Updates, reboot | `win_updates` (`category_names`, `state`, `reboot`, `reboot_timeout`, `log_path`), `win_reboot` (`post_reboot_delay`, `test_command`) | never `win_updates` without a reboot plan |
| Registry, environment | `win_regedit`, `win_reg_stat`, `win_environment`, `win_path` | explicit `type: dword` etc. |
| Local users and rights | `win_user`, `win_group`, `win_group_membership`, `win_user_right` | local accounts only |
| Domain and AD | `microsoft.ad.membership`, `domain`, `domain_controller`, `user`, `group`, `computer`, `ou`, `object_info`; inventory plugin `microsoft.ad.ldap` | `ansible.windows.win_domain*` and `community.windows.win_domain_*` are deprecated - migrate |
| Firewall, IIS, DNS, certificates | `community.windows.win_firewall_rule`, `win_iis_website`, `win_iis_webapppool`, `win_dns_record`; `ansible.windows.win_certificate_store` | |
| DSC | `ansible.windows.win_dsc` (`resource_name` + resource properties) | idempotent by design; install the DSC module first with `community.windows.win_psmodule` |
| Compliance | `community.windows.win_audit_policy_system`, `win_security_policy`, `win_hotfix` | |

## Patterns
Package with honest idempotency:
```yaml
- name: Install monitoring agent
  ansible.windows.win_package:
    path: '\\fileserver\share\agent.msi'     # UNC path needs delegation, CredSSP or become
    product_id: '{12345678-1234-1234-1234-123456789012}'
    arguments: /qn /norestart
    state: present
```
Structured PowerShell instead of parsing text:
```yaml
- name: Read TLS 1.2 server setting
  ansible.windows.win_powershell:
    script: |
      $key = 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Server'
      $r = Get-ItemProperty $key -ErrorAction SilentlyContinue
      $Ansible.Result = @{ enabled = [bool]$r.Enabled }
      $Ansible.Changed = $false
  register: tls
- name: Assert TLS 1.2 is enabled
  ansible.builtin.assert:
    that: tls.result.enabled
```
Patch cycle:
```yaml
- name: Install security and critical updates
  ansible.windows.win_updates:
    category_names: [SecurityUpdates, CriticalUpdates, UpdateRollups]
    state: installed
    reboot: true
    reboot_timeout: 1800
    log_path: C:\ProgramData\ansible\win_updates.log
  register: wu
- name: Reboot if still required
  ansible.windows.win_reboot:
    post_reboot_delay: 60
    test_command: powershell.exe -c "Get-Service WinRM"
  when: wu.reboot_required
```
Long installs: `async` + `poll` works for most modules; check the `win_updates` documentation for the installed `ansible.windows` version before wrapping it in `async` - behaviour has changed across releases.

## Privilege and the double-hop
- No sudo: `become: true`, `become_method: runas`, `become_user: SYSTEM` (or an admin account with `ansible_become_password`). The connecting user must be a local Administrator.
- **Double-hop** (`Access is denied` reaching a UNC share, SQL or AD from an otherwise working session): the WinRM/PSRP logon carries no network credential. Fixes, in order of preference:
  1. `become` with `become_flags: logon_type=new_credentials logon_flags=netcredentials_only` and the same user and password
  2. CredSSP (`ansible_psrp_auth: credssp`, enabled on both sides)
  3. Kerberos unconstrained delegation (`ansible_winrm_kerberos_delegation: true` plus the host trusted for delegation) - security review required
  4. SSH, which has no such limitation
- Scheduled tasks and services created by Ansible run under a service account, not the connecting user.

## Paths, quoting, encoding
- YAML: single-quote Windows paths (`'C:\Temp\x'`) or use forward slashes; in double quotes `\t` and `\n` become escapes.
- Environment variables: `%TEMP%` expands in most module args (`win_copy`, `win_file`), `$env:TEMP` in `win_shell`; `win_command` expands neither.
- `win_shell` runs Windows PowerShell 5.1: `$LASTEXITCODE` for native executables; `executable: cmd` for batch.
- Quote values with `{{ var | ansible.windows.quote }}`; `win_command` with `argv` needs no quoting.
- Facts: `ansible_facts.os_name`, `os_version`, `windows_domain`, `powershell_version`, `architecture2`.
- `win_template` writes `\r\n` by default (`newline_sequence`); use `\n` for files consumed by Linux tools.
- `win_stat` returns `stat.exists` and `stat.checksum` (sha1 by default).

## Troubleshooting (ordered by frequency)
| Symptom | Cause → check |
|---|---|
| `winrm or requests is not installed` / `pypsrp ... not installed` | EE lacks the library → `requirements.txt`, rebuild |
| `the specified credentials were rejected by the server` | wrong auth type, user, password or realm case; NTLM disabled; no Kerberos ticket → `klist`, `ansible_psrp_auth`, realm in upper case |
| `Server not found in Kerberos database` | SPN/DNS mismatch → connect with the FQDN matching the host SPN; `dns_lookup_kdc`; CNAMEs |
| HTTP 401 on `https://host:5986/wsman` | auth method not enabled on the service → `Get-Item WSMan:\localhost\Service\Auth\*` |
| HTTP 500 or out-of-memory mid-task | `MaxMemoryPerShellMB` too low; `MaxTimeoutms` |
| connection attempt failed / timeouts | port 5986 blocked; no listener (`winrm enumerate winrm/config/listener`); TLS certificate rejected → `cert_validation` |
| `Access is denied` on shares or AD from a working session | double-hop → section above |
| `MODULE FAILURE` with a PowerShell stack trace | newer PS/.NET or a PS module required → run the snippet via `win_powershell` by hand |
| Facts empty or play hangs on gather | wrong `ansible_shell_type` on SSH; operation timeout too low |
| `win_updates` loops or fails in check mode | `state: searched` for dry runs; cap `reboot_timeout`; inspect the pending-reboot registry keys |
| Works from a laptop, fails in AAP | execution node cannot reach KDC or host; EE lacks `krb5.conf`; credential username without `@REALM` |
Reproduce from an execution node with the same EE: `ansible-navigator run win.yml --eei <ee> -m stdout -vvv -l host`.

## Testing
No containers: Molecule with `driver: default` (delegated) against a lab VM, or a dedicated Windows test inventory in AAP with a check-mode JT. Most `ansible.windows` modules support check mode; `win_shell` and `win_command` do not, so guard them with `check_mode: false` only when read-only. Idempotence still applies: `win_package` without `product_id`/`creates_*`, `win_shell` without `changed_when`, and `win_regedit` with the wrong `type` all report `changed` forever.
