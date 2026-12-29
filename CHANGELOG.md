# Changes to DEB13CIS

## CIS Benchmark 1.1.0
## December 2026 - QA fixes

- 5.2.1: sudo-rs installed by default (deb13cis_sudo_package), classic sudo kept alongside
- 5.2.1: libsss-sudo and sssd installed only when deb13cis_sudo_sssd is true
- 5.2.3: sudo-rs events logged through syslog, sudoers logfile entry commented out
- audit binary syver v0.24.0, optional signature check uses the RSA key
- 6.2.3.3: audit rule path from deb13cis_sudolog_location
- 5.2.4: excluded users matched by whole name, every NOPASSWD tag on a line converted, empty exclude list handled
- 5.3.3.1.1 - 5.3.3.1.3: faillock arguments removed from /usr/share/pam-configs, invalid regex replaced
- 5.3.3.1.3: root_unlock_time under 60 commented out in faillock.conf
- 5.3.3.3.1 - 5.3.3.3.3: missing pam_pwhistory arguments added, skipped when the pam-configs profile does not exist
- 5.4.1.1 - 5.4.1.3: stricter login.defs values kept
- 5.4.1.1: accounts with a shorter maximum age left unchanged
- 5.4.1.5: INACTIVE value compared exactly, stricter value kept
- 5.4.3.3: stricter umask values kept, weak values in /etc/profile.d commented out, set in 50-umask.sh
- 7.1.12: directories included, benchmark mount and path exclusions
- 6.1.2.4: rsyslog configuration file lookup limited to rsyslog paths, warning shown when not managed
- 6.1.2.5, 6.1.2.9, 6.1.2.10: rsyslog restarted after the change
- 2.4.1.1: skipped in check mode when cron is not installed
- handlers: restarts skip stopped services
- fetch audit output: copy mode collects the audit files, failures warn
- check mode: audit runs skipped, audit_only stops the host
- post tasks: ufw sysctl alignment no longer runs on unrelated tags
- ci: aws-actions/configure-aws-credentials 6.3.3
- pre-commit: ansible-lint v26.11.1
- ci: PR pipelines triggered by pull_request, not pull_request_target; fork and Dependabot PRs skipped
- ci: first-interaction welcome job removed
- ci: PR pipelines merged into lockdown_workflow.yml
- ci: each run publishes its result as a pipeline badge
- ci: test instance destroyed unless debug is enabled
- ci: actions.lock added
- ci: actions/checkout 7.0.1, aws-actions/configure-aws-credentials 6.3.2
- README rendered from the canonical template
- README: pipeline badges read the published results
- audit binary moved to syver v0.22.0
- disa galaxy tag removed
- automated/manual classification tags on every control
- molecule: root password task runs under bash with pipefail
- mount option handlers keep the fstab source, type, dump and passno
- 1.1.1.x, 3.1.2, 3.2.x: install lines use /bin/false
- 1.1.1.x, 3.2.x: loaded modules unloaded, in-use or builtin modules flag a reboot
- 1.1.1.11: fs_with_cves.sh exits 99 when modules need review
- 1.1.2.1.2 - 1.1.2.1.4: tmpfs /tmp in fstab gets the mount options
- 1.3.1.2: only apparmor=0 removed, the rest of the kernel command line kept
- 1.4.1: grub user file mode u+rx,go-rwx, password not logged
- 1.4.2: grub.cfg permissions set without creating the file
- 1.5.10: hard core values above 0 commented out in limits.conf and limits.d
- 1.6.9: pam_motd register no longer shared with 1.6.x
- 1.7.1 - 1.7.5: dconf lock files and keyfiles named as in the benchmark
- 1.7.1 - 1.7.5: settings in the previous 00-*/01-* keyfiles commented out
- 1.7.1 - 1.7.5: incorrect settings in other dconf keyfiles commented out
- 1.7.6: XDMCP Enable=true commented out in the [xdmcp] section only
- 1.7.7: WaylandEnable written under [daemon], insertafter anchored
- 2.1.14, 2.1.15, 2.1.18: automation tag typo fixed
- 2.1.21: X server kept when deb13cis_desktop_required is true
- 2.2.4: telnet-ssl removed
- 2.2.6: tnftp, atftp, inetutils-ftp and ftp-ssl removed
- 2.3.2.x, 2.3.3.x, 4.1.2 - 4.1.5: skipped in check mode when the package is not installed
- 3.1.2: wireless driver modules unloaded when deb13cis_disruption_high, reboot flagged otherwise
- 3.2.7: module review fails only on real errors
- 5.1.x: sshd settings written above any Include or Match line, Match blocks untouched
- 5.1.9: sshd restarted after the change
- 5.1.13: weak algorithms removed with KexAlgorithms - in a drop-in, deb13cis_sshd_kex_weak_algorithms replaces deb13cis_sshd_kex_algorithms
- 5.1.14: KexAlgorithms + drop-in 10-cis-sshd.conf, algorithms by OpenSSH version
- 5.1.13, 5.1.14: earlier KexAlgorithms lines commented out
- 5.2.x, 5.3.3.2.x: skipped in check mode when the package is not installed
- 5.4.2.1: other UID 0 accounts locked with deb13cis_disruption_high, warning always
- 5.4.2.2: GID 0 users moved to their own group, no longer deleted
- 5.4.2.2: UID 0 accounts and /root homes warned, not regrouped
- 5.4.2.3: audit task tagged audit
- 6.1.1.1.3: ForwardToSyslog written to zz-forward-to-syslog.conf, the vendor syslog.conf no longer wins
- 6.1.1.1.4: tmpfiles override check reads /etc/tmpfiles.d/systemd.conf
- 6.1.1.1.x: SystemKeepFree 500M, RuntimeKeepFree 50M
- 6.1.3.1: log files found with find -L, classified as in the benchmark
- 6.2.1.3, 6.2.1.4: audit and audit_backlog_limit appended to GRUB_CMDLINE_LINUX in /etc/default/grub.d/40-custom.cfg
- 6.2.1.3, 6.2.1.4: conflicting values removed from GRUB_CMDLINE_LINUX_DEFAULT
- 6.2.3.x: b32 rules added where the benchmark lists them
- 6.2.3.4: /etc/localtime rule added
- 6.2.3.19: chown syscall list filtered by supported syscalls
- 6.2.3.36: rules merged and loaded with augenrules when they differ, reboot flagged when immutable
- 6.2.3.x: auid>= uses UID_MIN from login.defs, auid!=unset
- 6.2.3.x: auditd immutable state read from auditctl -s, changed rules reloaded
- 6.2.4.x: hidden files in the audit log directory included
- 6.3.2: aide runs from the packaged dailyaidecheck timer by default, the cron job is optional
- 6.3.2: dailyaidecheck unit templates removed
- 6.3.2: role aide cron file removed when the timer is used
- 6.1.3.1: logrotate create mode 0640 for the listed files
- 7.2.10, 7.2.11: homes on network filesystems skipped, find -xdev
- 7.2.10, 7.2.11: users taken from the shells listed in /etc/shells, root included
- 1.1.2.1.3, 1.1.2.1.4: tmp.mount task name options corrected
- 7.2.11: .ssh mode go-rwx
- 7.1.11: world-writable search uses the benchmark exclusions, sticky bit set with the file module
- discovery tasks fail on real errors, failed_when false removed
- check_mode false on read-only discovery tasks
- pre and post remediation audit skipped in check mode
- rsyslog, ufw and auditd handlers and imports skipped in check mode when the package is not installed
- route flush and update-grub handlers no longer ignore errors, update-grub skipped in containers
- UID_MIN discovered before the pre-remediation audit, min_int_uid passed to the audit

## CIS Benchmark 1.1.0
## November 2026 - syver 0.16.0

- audit binary moved to syver v0.16.0
- syver release checksums signature verified with sqv before download
- AUDIT_FILE set to syver.yml
- goss_template tag renamed syver_template
- route flush handlers use sysctl -w, no longer write route.flush to /etc/sysctl.conf
- 98_auditd_exception.rules.j2 excludes the listed users, was excluding everyone else
- tmp.mount enabled and unmasked when deb13cis_tmp_svc is true
- handlers flushed after 5.3.x so a later failure cannot leave pam-auth-update profiles unenabled
- 1.2.1.1: apt sources converted to deb822 with Signed-By via apt modernize-sources, new deb13cis_apt_modernize_sources toggle
- 6.2.3.34: -c written to 01-initialize.rules so it loads before every other rules file (addresses https://github.com/ansible-lockdown/DEBIAN13-CIS/pull/25) - Thank you @seven-beep
- 2.4.1.9: cron.allow group owned by crontab when the group exists, root otherwise (addresses https://github.com/ansible-lockdown/DEBIAN13-CIS/pull/26) - Thank you @seven-beep
- syver release signature check optional, off by default (audit_bin_verify_signature)
- 7.2.2: empty-password accounts locked, loop passed a nested list
- audit immutable handler requests a reboot when -e 2 was already loaded
- 5.4.3.1: nologin line in /etc/shells commented out, was left as a bare path
- 5.2.2: Defaults !use_pty in sudoers files changed to use_pty
- 5.2.6: timestamp_timeout replace matches -1, spaces and decimals
- 6.1.3.1: lastlog, wtmp and btmp names anchored, failed_when guard on each log file loop
- 7.2.9: permissions and ACLs only on home directories that exist
- 5.4.2.7: system accounts selected by UID, new deb13cis_system_users_shell exception list
- interactive user filters exclude /usr/bin/false and match whole account names
- 5.4.1.x, 5.4.2.8: user lists matched by line, connecting user from SUDO_USER
- 5.4.2.2: GID 0 account names anchored
- 1.1.2.x.1: partition absent warnings fire
- 1.2.2.1: package cache refreshed before upgrade
- 2.1.19: nginx-plus removed with nginx
- playbook user shadow check matches the exact account, skipped for NOPASSWD-excluded users
- 3.1.2: wireless modules only captured when an adapter exists
- set -o pipefail on the 1.2.1.11 and 7.2.11 shell tasks

## Based on CIS v1.1.0 - Branch benchmark_1.1.0

- benchmark_1.1.0 branch
  - Upgraded to CIS Debian Linux 13 Benchmark v1.1.0, 350/350 controls
  - Retired 11 controls dropped or merged, including the 1.7.x GDM merges
  - Renumbered 48 controls, mapped by control title
  - Added 21 new controls
  - 6.1.1.2 subsection removed, its control folded into 6.1.1.1.x
  - 1.2.1.3, 3.3.1.1, 5.1.9 and 5.1.10 moved to Level 1 per v1.1.0
  - Added deb13cis_sshd_banner_file, used by 1.6.5, 1.6.10 and 5.1.6
  - October 2026 QA fixes carried forward, mapped by control title
  - deb13cis_rule_5_3_1_4 added to vars/is_container.yml
  - audit binary switched from goss v0.6.0 to syver v0.13.0
  - 3.2.7: net module discovery shell fixed, tagged level 1
  - 1.3.1.4: sysctl.d search matches the kernel. prefix
  - 1.2.1.3: covers /etc/apt/trusted.gpg.d, no longer changes sources files
  - 1.2.1.10 and 1.2.1.11: http rewrite handles deb [options] lines
  - 1.6.4: dynamic pam_motd disabled in sshd, login, su and gdm-password
  - 1.7.x: dconf settings use the user profile
  - 1.7.1 and 1.7.2: lock files added
  - uas removal gated on 1.1.1.10 usb-storage
  - 7.2.11: skipped when no interactive home directories exist
  - 5.1.1 and 6.3.3 task names given PATCH
  - 5.1.1 and 5.1.2 modes symbolic
  - journal-upload variables and handler removed
  - 6.1.1.1.2 and 6.1.1.1.3 toggles moved under 6.1.1.1
  - stale control comments in defaults and templates corrected
  - blank lines removed from five tags lists
  - 1.2.1.3: Signed-By key files outside the keyring dirs covered
  - 1.2.1.11: every http URI on deb822 URIs lines rewritten
  - 7.2.10 and 7.2.11: owner and group taken from the matching home directory
  - deb13cis_sshd_config_file passed to the audit
  - check_mode false on 48 read-only discovery tasks
  - unused community.crypto collection removed
  - empty vars/Debian.yml include removed
  - unused modprobe.conf.j2 and gdm.d/01-banner-message.j2 templates removed
  - 1.3.1.4 and 1.6.4: comment-out regexes no longer match across a blank line
  - 1.2.1.3: Signed-By search allows a missing sources.list
  - 1.1.1.11: discovery script run with the script module, works in check mode
  - Goss binary moved to krameff v0.6.0 with updated checksums
  - 6.1.1.1.7: journald Compress wrote to a .j2 suffixed file
  - prelim journald dir gate corrected to the rules that write there
  - 6.1.1.1.3 gated on syslog rsyslog, was failing on journald only hosts
  - 6.1.1.1.2, 1.6.11 and 1.6.12 use the package presence ternary
  - Section 2.1.x mask tasks use the package presence ternary
  - 2.1.4 and 2.1.19: corrected bind9 and nginx unit name typos
  - 5.4.2.8: create_home false, irc home on tmpfs broke idempotency
  - Sub task names aligned to their control titles
  - dot notation update for facts
  - Audit variables moved to defaults/main/audit.yml so inventory and play vars can override them
  - Ported the September v1.0.0 fixes that the v1.1.0 branch was cut before
  - 3.1.x and 3.2.x modprobe loops converted to per-item regexp and line pairs
  - Removed the duplicate 3.2.3 dccp block
  - 7.1.13 SUID/SGID find corrected, was passing without scanning
  - 1.3.1.4 and 1.2.1.2 invalid Jinja conditionals corrected
  - set -o pipefail and shell executable added to piped shell tasks
  - auditd privileged commands registered as discovered_privilege_processes, the name the template reads
  - uas blacklist given a regexp, create and mode, was appending on every run
  - 7.2.7 duplicate user warning referenced an undefined register
  - no_log added to the sudo user password check
  - 2.3.1.1 mask task uses ansible.builtin.systemd, service rejects masked and daemon_reload and aborted the play
  - pam-configs templates no longer carry the managed-by-ansible header, pam-auth-update skipped the profile
  - pam_unix.j2 Password line ends {% endif +%}, trim_blocks was joining it to Password-Initial
  - pam_unix profile renamed to unix so it overrides the stock Debian profile instead of adding a second Primary
  - pwquality.j2 rebuilt to match the reference, Password-Initial had no module line so pam-auth-update dropped the profile
  - Bridge emits deb13cis_remote_log_server and deb13cis_config_aide so the audit can mirror the remediation gates


## CIS Benchmark v1.0.0
## December 2026 - QA fixes

- ci: PR pipelines triggered by pull_request, not pull_request_target; fork and Dependabot PRs skipped
- ci: first-interaction welcome job removed
- ci: PR pipelines merged into lockdown_workflow.yml
- ci: each run publishes its result as a pipeline badge
- ci: test instance destroyed unless debug is enabled
- ci: Dependabot update target set to the 1.0.0 benchmark line
- ci: actions.lock added
- ci: actions/checkout 7.0.1, aws-actions/configure-aws-credentials 6.3.2
- README rendered from the canonical template
- README: pipeline badges read the published results
- community.crypto collection removed, unused
- disa galaxy tag removed
- automated/manual classification tags on every control
- task titles match the benchmark
- mount option handlers keep the fstab source, type, dump and passno
- 1.1.1.x, 3.1.2, 3.2.x: install lines use /bin/false
- 1.1.1.x, 3.2.x: loaded modules unloaded, in-use or builtin modules flag a reboot
- 1.1.1.10: uas discovery gated on 1.1.1.10, was 1.1.1.9
- 1.1.1.11: fs_with_cves.sh exits 99 when modules need review
- 1.1.2.1.2 - 1.1.2.1.4: tmpfs /tmp in fstab gets the mount options
- 1.3.1.2: only apparmor=0 removed, the rest of the kernel command line kept
- 1.4.1: grub user file mode u+rx,go-rwx, password not logged
- 1.5.11: hard core values above 0 commented out in limits.conf and limits.d
- 1.4.2: grub.cfg permissions set without creating the file
- 1.7.7, 1.7.9: dconf lock files named as in the benchmark
- 1.7.10: XDMCP Enable=true commented out in the [xdmcp] section only
- 2.1.21: X server kept when deb13cis_desktop_required is true
- 2.3.2.x, 2.3.3.x, 4.1.2 - 4.1.5: skipped in check mode when the package is not installed
- 3.1.2: wireless driver modules unloaded when deb13cis_disruption_high, reboot flagged otherwise
- 5.1.x: sshd settings written above any Include or Match line, Match blocks untouched
- 5.1.8: sshd restarted after the change
- 5.2.x, 5.3.3.2.x: skipped in check mode when the package is not installed
- 5.4.2.1: other UID 0 accounts locked with deb13cis_disruption_high, warning always
- 5.4.2.2: GID 0 users moved to their own group, no longer deleted
- 5.4.2.2: UID 0 accounts and /root homes warned, not regrouped
- 5.4.2.3: audit task tagged audit
- 6.1.1.1.4, 6.1.2.3: ForwardToSyslog written to zz-forward-to-syslog.conf, the vendor syslog.conf no longer wins
- 6.1.1.1.x: SystemKeepFree 500M, RuntimeKeepFree 50M
- 6.1.3.1: log files found with find -L, classified as in the benchmark
- 6.2.1.3, 6.2.1.4: audit and audit_backlog_limit written to GRUB_CMDLINE_LINUX
- 6.2.3.x: auid>= uses UID_MIN from login.defs, auid!=unset
- 6.2.3.x: auditd immutable state read from auditctl -s, changed rules reloaded
- 6.2.4.x: hidden files in the audit log directory included
- 6.3.2: aide runs from the dailyaidecheck timer by default, the cron job is optional
- 7.1.11: world-writable search uses the benchmark exclusions, sticky bit set with the file module
- discovery tasks fail on real errors, failed_when false removed
- check_mode false on read-only discovery tasks
- rsyslog, ufw and auditd handlers and imports skipped in check mode when the package is not installed
- route flush and update-grub handlers no longer ignore errors, update-grub skipped in containers
- UID_MIN discovered before the pre-remediation audit, min_int_uid passed to the audit
- 1.1.2.1.3, 1.1.2.1.4: tmp.mount task name options corrected

## CIS Benchmark v1.0.0
## November 2026 - fixes

- 6.2.3.35: -c written to 01-initialize.rules so it loads before every other rules file (addresses https://github.com/ansible-lockdown/DEBIAN13-CIS/pull/25) - Thank you @seven-beep
- 2.4.1.9: cron.allow group owned by crontab when the group exists, root otherwise (addresses https://github.com/ansible-lockdown/DEBIAN13-CIS/pull/26) - Thank you @seven-beep
- route flush handlers use sysctl -w, no longer write route.flush to /etc/sysctl.conf
- 98_auditd_exception.rules.j2 excludes the listed users, was excluding everyone else
- tmp.mount enabled and unmasked when deb13cis_tmp_svc is true
- handlers flushed after 5.3.x so a later failure cannot leave pam-auth-update profiles unenabled
- 1.2.1.1: apt sources converted to deb822 with Signed-By via apt modernize-sources, new deb13cis_apt_modernize_sources toggle
- 1.2.1.1: warning counted against 1.2.1.1, was 1.1.2.1
- 7.2.2: empty-password accounts locked, loop passed a nested list
- audit immutable handler requests a reboot when -e 2 was already loaded
- 5.4.3.1: nologin line in /etc/shells commented out, was left as a bare path
- 5.2.2: Defaults !use_pty in sudoers files changed to use_pty
- 5.2.6: timestamp_timeout replace matches -1, spaces and decimals
- 6.1.3.1: lastlog, wtmp and btmp names anchored, failed_when guard on each log file loop
- 7.2.9: permissions and ACLs only on home directories that exist
- 5.4.2.7: system accounts selected by UID, new deb13cis_system_users_shell exception list
- 5.4.2.8, 7.2.2: locked accounts no longer get a home directory created
- interactive user filters exclude /usr/bin/false and match whole account names
- 5.4.1.x, 5.4.2.8: user lists matched by line, connecting user from SUDO_USER
- 5.4.2.2: GID 0 account names anchored
- 1.1.2.x.1: partition absent warnings fire
- 1.2.2.1: package cache refreshed before upgrade
- 2.1.19: nginx-plus removed with nginx
- 2.1.19: nginx mask service name typo fixed
- 2.1.4: bind9 mask service name typo fixed
- 2.1.x: mask tasks only stop and disable services that are installed
- playbook user shadow check matches the exact account, skipped for NOPASSWD-excluded users
- 3.1.2: wireless modules only captured when an adapter exists
- check_mode false on the partition and wireless discovery tasks
- syver pinned to 0.16.1
- benchmark vrsion now benchmark_1.0.0 when using audit to mninise disruption for syver work

## CIS Benchmark v1.0.0
## October 2026 - QA fixes

- 2.2.1 nis removal gated on deb13cis_nis_client_required
- 5.4.1.5 deb13cis_inactivelock_include_root added to apply the inactive lock to root
- 6.1.1.1.x journald config directory created whatever the syslog choice (addresses public issue 21) - Thank you @moritzrp
- 6.1.1.1.6 dest no longer ends .j2, stray 60-journald.conf.j2 removed (addresses pblic issue 22) - Thank you @moritzrp
- 6.1.1.1.4 ForwardToSyslog=no applied only when deb13cis_syslog is journald
- 6.1.2.3 ForwardToSyslog change restarts journald
- 6.1.1.1.1 and 6.1.1.1.2 tagged patch
- 2.3.1.1 mask task uses ansible.builtin.systemd
- 2.2.1, 2.3.2.2 and 2.3.3.3 given the patch tag
- 1.3.1.4 sysctl.d find uses a glob pattern
- 1.3.1.3 reports changed only when the enforce count changes
- 1.5.9 find searches for kernel.randomize_va_space
- 1.2.1.6 auth.conf.d files set to 0640
- prelim apt repo file find uses a regex pattern
- prelim UID 0 discovery no longer fails when extra accounts exist
- 5.1.12 runs when 5.1.13 is skipped
- 5.1.13 KexAlgorithms line fixed, validated and restarts sshd
- 5.1.13 guarded when openssh-server is not installed
- 6.1.3.1 log file tasks match on item.path, stray failed_when removed
- 7.2.10 skipped when no interactive home directories exist
- pam-configs templates: managed-by-ansible header removed
- pam_unix.j2 Password line ends {% endif +%}
- pwquality.j2 Password-Initial module line added
- level tags corrected from the benchmark profiles (26 controls)
- uas removal moved out of tags: always, tagged rule_1.1.1.9
- section 5 rule toggles added to vars/is_container.yml
- 99_auditd.rules mode o-rwx
- Boot type detection moved before the pre-remediation audit
- Container discovery guarded when virtualization_type is undefined
- ansible_env and ansible_local replaced with ansible_facts
- compliance facts refresh reads post_audit_results
- no_log on the sudo user password hash lookup
- audit_bin_validate_certs wired to the binary download
- deb13cis_remote_log_server and deb13cis_config_aide passed to the audit
- 7.1.12 unowned search path no longer double-wrapped in the audit bridge
- unused registers removed
- stale section comments in defaults corrected
- Company name updated to MindPoint Group - A Quantum Sky Company
- audit binary switched from goss to syver v0.13.0
- prelim_goss_available renamed prelim_audit_bin_available
- README audit section describes syver
- changelog update

## Based on CIS v1.0.0 - Branch sept26_update

- sept26_update branch
  - 7.1.13 find used -perm \( ... or ... \); find read \( as the mode and never returned a
    file, so the SUID/SGID review passed vacuously. Now \( -perm -02000 -o -perm -04000 \)
  - 1.1.1.6 blacklisted overlayfs, which has not existed since the 3.x kernels. Now overlay,
    host-verified: modprobe -n -v overlay went from loading overlay.ko.xz to install /bin/true
  - 1.2.1.2 and 1.3.1.4 when: expressions were invalid Jinja (unquoted path, and not used as a
    binary operator) - both now quoted comparisons
  - prelim apt.conf.d find used patterns: .* as a glob, matching only dotfiles, so 1.2.1.2
    processed nothing. Added use_regex: true - host-verified 0 of 6 files matched before, 6 after
  - 3.2.1-3.2.6 modprobe tasks looped two lines against one fixed regexp, so the second item
    overwrote the first. Each item now carries its own regexp
  - 3.2.x install regexps were single-quoted, so \\s stayed literal and never matched
  - 3.1.2 wrote "install <mod> true" with a regexp naming "true"; now /bin/true and the module
  - 6.1.1.2.2 notified Restart journald, restarting the wrong service; now
    Restart systemd_journal_upload, which was previously unreachable
  - 7.2.7 warning referenced discovered_user_username_check, which is defined nowhere
  - removed a verbatim duplicate 3.2.3 dccp block
  - ansible_facts dot notation converted to bracket notation, 37 occurrences across 17 files
  - check_prereqs.yml when: reflowed to double quotes, the bracket form collides with a single-quoted scalar
  - deb13cis_shell_executable added to vars/main.yml, the role had no shell executable var
  - set -o pipefail and args executable applied to all 64 shell tasks
  - 4 folded '>' shell scalars in prelim.yml converted to literal '|', pipefail cannot work in a folded block
  - 34 hardcoded executable /bin/bash replaced with the role var
  - risky-shell-pipe removed from the .ansible-lint skip_list, the role now passes with it enabled
  - fixed the collection of audit privileged commands
  - 6.2.3.10 registered discovered_privileged_commands but the template reads discovered_privilege_processes, so no rules were written
  - Audit: 6.2.3.10 placeholder replaced with conf and running checks

## Based on CIS v1.0.0 - Branch align_1.0.0

- 7.2.9 set default ACLs on home directories but never removed excessive permissions from the
  directory itself, so /home/<user> stayed at 0755 while the audit expects 0750 or tighter
- Fix 12 audit files gated on the wrong deb13cis_rule_* toggle
- Align 2.1.22 title with the benchmark and correct the leading ID in the audit title
- 1.1.2.1.1 /tmp fix thans to @tomtrix PR #8
- Remove /etc/sysctl.conf from section 1.5 sysctl handling, no longer honored on Debian 13, and add /etc/ufw/sysctl.conf (thanks @seven-beep, PR #6)
- Remove three dead duplicate-named 1.5.4 / 1.5.8 / 1.5.9 replace tasks (thanks @seven-beep, PR #6)
- Fix self-referential changed_when / failed_when on the 1.5.1, 1.5.2 and 1.5.5 replace tasks, now driven by a stat check
- Write 5.1.16 MACs to deb13cis_sshd_config_file instead of a hardcoded path, and disambiguate duplicate 5.1.1 task names (thanks @seven-beep, PR #5)
- Guard the /etc/network/interfaces audit rule behind a stat check so rule load no longer fails on cloud images (thanks @seven-beep, PR #7)
- Make /tmp handlers mutually exclusive on deb13cis_tmp_svc, and reload tmp.mount rather than restart it (thanks @seven-beep, PR #4)
- Fix 5.4.1.1 discovery awk comparing PASS_MAX_DAYS against deb13cis_pass_min_days, users with a max age between 1 and 364 were never detected
- Fix unbalanced quote in the 5.4.1.1 Warn count task name
- Remove 3 ghost toggles with no task body - deb13cis_force_user_maxdays, _mindays, _warnage
- Correct 5 inverted automated/manual tags in section 6.1.2
- Relabel deb13cis_passwd_hash_algo as 5.4.1.4 and deb13cis_bash_umask as 5.4.3.3, and move both into their correct section blocks
- Rename audit bridge template ansible_vars_goss.yml.j2 to lockdown_audit.yml.j2
- Add missing file_managed_by_ansible header to 6 templates
- Correct variable name in the UAS warning message, debian13cis_uas_remove -> deb13cis_uas_remove
- Inline a single-item when: list in prelim.yml
- Correct the social badge label from "Twitter URL" to "X URL"
- Add test_inv to .gitignore
- Bump actions/checkout to v7.0.0 in both pipeline workflows
- Update 7.2.9 acl check to use interactive users only
- Populate prelim_interactive_users in prelim.yml, it was an empty list so the 7.2.9 ACL tasks silently never applied
- Add gated PRELIM install of acl, Debian minimal does not ship it
- Notify the ipv4/ipv6 route flush handlers from post.yml, 3.3.1.16 and 3.3.1.17 were written to /etc/sysctl.d but never applied at runtime
- Move Reload sysctl above both flush handlers, handlers run in definition order so the flush ran before the values it applies
- Align the two log_martians entries in /etc/ufw/sysctl.conf from post.yml, ufw reverted 3.3.1.16 and 3.3.1.17 at every boot
- Parameterise 5.4.1.5 account selection against deb13cis_inactivelock_lock_days, skip locked accounts, and correct the title to "is configured"
- Apply 6.2.4.1 mode to the audit log files rather than recursing the log directory, which left /var/log/audit at 0640
- Set 6.2.4.4 mode to u+rwx,g+rx,g-w,o-rwx so it converges on 0750 and repairs hosts already left at 0640
- Glob /usr/share/pam-configs/* in 5.3.3.4.2 and 5.3.3.4.3, the hardcoded pam_unix path does not exist on stock Debian 13
- audit variable moved to defaults/main/audit.yml for easier override
- fixed optional uas #12 thanks @masterjanic
- README updates and updated contributing and contributors

## Based on CIS v1.0.0 - Branch 2026_MAY_QA

- Update min_ansible_version to 2.16.1
- Remove incorrect 'stig' galaxy tag
- Fix LICENSE company name casing (MindPoint)
- Standardize changelog filename to CHANGELOG.md
- Remove export_badges_public.yml from private repo
- Add community.docker.docker to container detection
- Rewrite is_container.yml with correct Deb13 CIS rule IDs
- Add missing handlers: Update_Initramfs, Restart syslog service
- Add container guards to auditd handlers
- Add sshd -t validation to Restart sshd handler
- Fix circular register/failed_when in Auditd rules reload handler
- Add args: executable: /bin/bash to piped shell commands (Debian uses dash)
- Fix register order (register after changed_when/failed_when)
- Add no_log to shadow file tasks
- Add file_managed_by_ansible header to audit template
- Fix SELinux references to AppArmor
- Fix sudoers use_pty backrefs silent skip on fresh systems
- Remove duplicate Restart rsyslog handler (orphaned)
- Convert sshd handler from block to listen pattern (Ansible 2.19 compatibility)
- Add ufw to molecule prepare packages
- Add kernel module, AppArmor GRUB, wireless/network rules to is_container.yml
- Update meta author to Ansible-Lockdown Team
- Create molecule scenarios (default, localhost, wsl) with audit enabled
- Fix check_prereqs.yml: replace libselinux with python3-apt

### March 2026 - Common alignment and validation

- Synced common files
- Titles and company references aligned
- fixed meta
- variable naming aligned across remediate and audit
  - deb13cis_gui variable renamed to deb13cis_desktop_required
  - deb13_time_pool_name to deb13cis_time_pool
- standard common file updates
- unique variable naming
- some tasks and handlers updated

## 1.0.0 Initial
