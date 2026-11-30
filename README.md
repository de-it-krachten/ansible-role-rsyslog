[![CI](https://github.com/de-it-krachten/ansible-role-rsyslog/workflows/CI/badge.svg?event=push)](https://github.com/de-it-krachten/ansible-role-rsyslog/actions?query=workflow%3ACI)


# ansible-role-rsyslog

Install/manages rsyslog on various platforms 



## Dependencies

#### Roles
None

#### Collections
None

## Platforms

Supported platforms

- Red Hat Enterprise Linux 8<sup>1</sup>
- Red Hat Enterprise Linux 9<sup>1</sup>
- Red Hat Enterprise Linux 10<sup>1</sup>
- RockyLinux 8
- RockyLinux 9
- RockyLinux 10
- OracleLinux 8
- OracleLinux 9
- OracleLinux 10
- AlmaLinux 8
- AlmaLinux 9
- AlmaLinux 10
- Debian 12 (Bookworm)
- Debian 13 (Trixie)
- Ubuntu 20.04 LTS
- Ubuntu 22.04 LTS
- Ubuntu 24.04 LTS
- Ubuntu 26.04 LTS
- Fedora 43
- Fedora 44<sup>1</sup>

Note:
<sup>1</sup> : no automated testing is performed on these platforms


## Role Variables
### defaults/main.yml
<pre><code>
# Packages to install
rsyslog_packages:
  - rsyslog

# List of services
rsyslog_services:
  - rsyslog

# Rsyslog config template
# rsyslog_conf_template: templates/rsyslog.conf.j2

# Rsyslog main config file
rsyslog_conf: /etc/rsyslog.conf

# Rsyslog default log location
# rsyslog_log_path: /var/log/syslog

# Custom configuration
rsyslog_confd: []
</pre></code>




## Example Playbook
### molecule/default/converge.yml
<pre><code>
- name: sample playbook for role 'rsyslog'
  hosts: all
  become: 'yes'
  vars:
    molecule_driver: '{{ lookup(''env'', ''MOLECULE_DRIVER_NAME'') }}'
    rsyslog_log_path: /var/log/syslog
  tasks:
    - name: Include role 'rsyslog'
      ansible.builtin.include_role:
        name: rsyslog
</pre></code>
