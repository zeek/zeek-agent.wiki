## Audit configuration

* The auditd daemon must be enabled and running: `systemctl enable --now auditd`
* The `AF UNIX` audisp plugin must be set to **active** in `/etc/audisp/plugins.d/af_unix.conf`. Changing this setting requires a restart of the service: `systemctl restart auditd`

The following system call should be active in the auditd configuration: execve, execveat, fork, vfork, clone, connect, bind.

This can be achieved using the command line:

```
syscall_name_list=(execve execveat fork vfork clone connect bind)

for syscall_name in "${syscall_name_list[@]}" ; do
  echo "Enabling: ${syscall_name}"
  sudo auditctl -a exit,always -F arch=b64 -S "${syscall_name}"
done
```

or with a `10-zeek_agent.rules` file within the `/etc/audit/rules.d` folder:

```
-a exit,always -F arch=b64 -S execve
-a exit,always -F arch=b64 -S execveat
-a exit,always -F arch=b64 -S fork
-a exit,always -F arch=b64 -S vfork
-a exit,always -F arch=b64 -S clone
-a exit,always -F arch=b64 -S connect
-a exit,always -F arch=b64 -S bind
```

## Agent configuration

The configuration file is located at the following location: `/etc/zeek-agent/config.json`. Comments are **NOT** supported inside this file and should be removed.

```
{
  // Address of the Zeek instance
  "server_address": "127.0.0.1",
  "server_port": 9999,

  // Local folder for the Zeek Agent logs
  "log_folder": "/var/log/zeek",

  // Maximum amount of rows that can be queued for each table.
  // The queue is emptied whenever the table is queried by the
  // Zeek instance. Once the limit is reached, older items are
  // dropped to make room for the new ones.
  "max_queued_row_count": 10000,

  // If osquery support is enabled, this is the Thrift socket for
  // extensions. Inside osquery, it can be configured with the
  // following flag: --extensions_socket=/path/to/socket
  "osquery_extensions_socket": "/var/osquery/osquery.em",

  // List of Zeek groups that are joined on startup
  "group_list": [
    "group0",
    "group1"
  ],

  // Authentication settings, not yet supported by the osquery framework
  "authentication": {
    "certificate_authority": "/path/to/certificate_authority.crt",
    "client_certificate": "/path/to/client_certificate.crt",
    "client_key": "/path/to/client_key.key"
  }
}
```

**Sample configuration**

```
{
  "server_address": "127.0.0.1",
  "server_port": 9999,

  "log_folder": "/var/log/zeek",
  "max_queued_row_count": 5000,
  "osquery_extensions_socket": "/var/osquery/osquery.em",

  "group_list": [
    "site01"
  ]
}
```

## Installing Zeek and the Zeek scripts

Follow the install instructions found at the following repository: [osquery framework](https://github.com/zeek/osquery-framework#prerequisites)

## Running Zeek Agent

Both **Zeek** and **auditd** should be running. If [osquery](https://github.com/osquery/osquery) support was enabled at build time, then it should also be started. Make sure the extensions socket passed to osquery matches the path set in the Zeek Agent configuration.

Here's an example on how to start osquery:

```
osqueryd --verbose --disable_extensions=false --extensions_socket=/var/osquery/osquery.em
```

The above settings can also be specified in the [osquery flagfile](https://osquery.readthedocs.io/en/stable/installation/cli-flags).
