# mssql role - Install, configure, and start Microsoft SQL Server

- [Entry point `main` - Install, configure, and start Microsoft SQL Server](#entry-point-main---install-configure-and-start-microsoft-sql-server)

  - [Synopsis](#synopsis)

  - [Parameters](#parameters)

  - [Attributes](#attributes)

  - [Examples](#examples)

  - [Return Variables](#return-variables)

  - [Authors](#authors)

## Entry point `main` - Install, configure, and start Microsoft SQL Server

### Synopsis

- The `mssql` role installs, configures, and starts Microsoft SQL Server. It also optimizes the operating system to improve performance and throughput for SQL Server by applying the `mssql` Tuned profile.

- **Requirements**: SQL Server requires a machine with at least 2000 megabytes of memory.

- **SQL Server versions**: The role supports installing and configuring SQL Server versions 2017, 2019, 2022, and 2025. Supported versions per platform: EL 7 supports 2017 and 2019; EL 8 supports 2017, 2019, and 2022; EL 9 supports 2022 and 2025; EL 10 supports 2025 only. SQL Server 2025 is supported only on EL 9 and EL 10 hosts. The role does not support downgrading SQL Server. SQL Server does not support a direct upgrade from 2017 to 2022; to upgrade, first upgrade 2017 to 2019, and then upgrade 2019 to 2022.

- **SELinux**: On RHEL 9 and later, SQL Server supports running as a confined application with SELinux enabled in the `enforcing` mode.

- The role can also input T-SQL statements and stored procedures, configure TLS encryption, configure Always On availability groups for high availability, and configure SQL Server to authenticate with a Microsoft Active Directory (AD) server.

### Parameters

| Parameter                                                              | Comments |
| ---------------------------------------------------------------------- | --- |
| **mssql_accept_microsoft_cli_utilities_for_sql_server_eula** *boolean* | Set to `true` to accept the EULA for installing the `mssql-tools` package. The license terms can be downloaded from <http://go.microsoft.com/fwlink/?LinkId=746949> and are found locally in `/usr/share/doc/mssql-tools/LICENSE.txt`. **Choices:** `false` (default), `true` |
| **mssql_accept_microsoft_odbc_driver_for_sql_server_eula** *boolean*   | Set to `true` to accept the End User License Agreement (EULA) for installing the `msodbcsql17` and `msodbcsql18` packages. For version 17, the license terms are online at <https://aka.ms/odbc17eula> and locally in `/usr/share/doc/msodbcsql17/LICENSE.txt`. For version 18, the license terms are online at <https://aka.ms/odbc18eula> and locally in `/usr/share/doc/msodbcsql18/LICENSE.txt`. **Choices:** `false` (default), `true` |
| **mssql_accept_microsoft_sql_server_standard_eula** *boolean*          | Set to `true` to accept the EULA for using Microsoft SQL Server. The license terms can be found in `/usr/share/doc/mssql-server` or downloaded from <https://go.microsoft.com/fwlink/?LinkId=2104078&clcid=0x409>. The privacy statement can be viewed at <https://go.microsoft.com/fwlink/?LinkId=853010&clcid=0x409>. **Choices:** `false` (default), `true` |
| **mssql_ad_configure** *boolean*                                       | Set to `true` to configure for AD Server authentication. Setting this to `false` does not remove an existing AD Server authentication configuration. The role uses the `fedora.linux_system_roles.ad_integration` role to join SQL Server with the AD server. To join to the AD server, also provide `ad_integration_realm`, and optionally `ad_integration_user` to obtain a Kerberos ticket when **`mssql_ad_kerberos_user`** is not provided, and `ad_integration_password` to authenticate `ad_integration_user`. See the `fedora.linux_system_roles.ad_integration` role documentation for the prerequisites for joining, and for further variables it accepts, such as DNS management with `ad_integration_manage_dns`. For the Microsoft documentation prerequisites, see [Join SQL Server on a Linux host to an Active Directory domain](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-active-directory-join-domain?view=sql-server-ver15#prerequisites) and [Troubleshoot Active Directory authentication for SQL Server on Linux and containers](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-ad-auth-troubleshooting?view=sql-server-ver15). To avoid the issue with canonicalization of the Kerberos principal returned by the KDC described in [Executing privileged commands against MS ADS fails with error 15404](https://access.redhat.com/solutions/7134391), the role sets `krb5_canonicalize=false` when joining to the AD realm. After configuring AD authentication, create the Active Directory-based SQL Server logins in Transact-SQL as described in [Create Active Directory-based SQL Server logins in Transact-SQL](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-ad-auth-adutil-tutorial?view=sql-server-ver16#create-active-directory-based-sql-server-logins-in-transact-sql). You can write a T-SQL script that creates the logins and input it with **`mssql_post_input_sql_file`** or **`mssql_post_input_sql_content`**. To verify that logging in to SQL Server works from your Linux machine after you complete the configuration and create the logins, use the `<sqluser>` account: log in to the `<client.domain.com>` machine as the `<sqluser>@<domain.com>` user with `ssh`, obtain a Kerberos ticket for the Administrator user with `kinit Administrator@<DOMAIN.COM>`, and run `/opt/mssql-tools/bin/sqlcmd -S. -Q 'SELECT SYSTEM_USER'` to get the current user. **Choices:** `false` (default), `true` |
| **mssql_ad_join** *boolean*                                            | Whether to run the `ad_integration` role to join managed nodes to the AD server. Set to `false` when you have already joined managed nodes to AD and want to skip running the `ad_integration` role. **Choices:** `false`, `true` (default) |
| **mssql_ad_kerberos_password** *string*                                | The password to use for obtaining the Kerberos ticket for the **`mssql_ad_kerberos_user`** user. By default, the role uses the `ad_integration_password` password if you define the `ad_integration_user` variable; otherwise it uses the **`mssql_ad_sql_password`** password. **Default:** `"{{ ad_integration_password if ad_integration_user is defined else mssql_ad_sql_password \| d(none) }}"` |
| **mssql_ad_kerberos_user** *string*                                    | The user for obtaining the Kerberos ticket for creating the **`mssql_ad_sql_user`** user and keytab. By default, the role uses the `ad_integration_user` user if you define it; otherwise it uses the `mssql_ad_sql_user` user. **Default:** `"{{ ad_integration_user if ad_integration_user is defined else mssql_ad_sql_user \| d(none) }}"` |
| **mssql_ad_keytab_file** *path*                                        | Use this variable if you do not want the role to generate a keytab file and instead want to pass a pre-created keytab file to SQL Server. A keytab file must be pre-created on the AD Server as described in [Tutorial: Use Active Directory authentication with SQL Server on Linux](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-active-directory-authentication?view=sql-server-ver16). Ensure that the keytab file is created for the hostname of the managed node and for the user provided with **`mssql_ad_sql_user`**. |
| **mssql_ad_keytab_remote_src** *boolean*                               | Applicable only when using **`mssql_ad_keytab_file`**. If `false`, the role searches for the **`mssql_ad_keytab_file`** file on the controller node. If `true`, the role searches for it on the managed nodes. **Choices:** `false` (default), `true` |
| **mssql_ad_sql_password** *string*                                     | The password to be set for the **`mssql_ad_sql_user`** user. Not required when using **`mssql_ad_keytab_file`**. |
| **mssql_ad_sql_user** *string*                                         | User to be created in SQL Server and used for authentication. The role configures this user with `Kerberos AES 128 bit encryption` and `Kerberos AES 256 bit encryption` enabled. |
| **mssql_ad_sql_user_dn** *string*                                      | AD distinguished name to create the **`mssql_ad_sql_user`** at. Set this variable if your AD server stores user accounts in a custom OU rather than in the `Users` OU. By default, the role builds the distinguished name from the name of the user created in AD (the `CN=<user>` part), the `CN=Users` OU where AD stores users by default, and the DC portions of the AD domain name provided with the `ad_integration_realm` variable, for example `CN=sqluser,CN=Users,DC=DOMAIN,DC=COM`. **Default:** `"CN={{ mssql_ad_sql_user \| d('') }}, CN=Users, {{ (ad_integration_realm \| d('')).split(\".\") \| map(\"regex_replace\", \"^\", \"DC=\") \| join(\",\") }}"` |
| **mssql_client_repository** *string*                                   | The URL to the Microsoft production repository. When you do not provide this variable, the role uses the default value from the `vars/` directory based on the operating system. |
| **mssql_datadir** *path*                                               | The path to the directory that SQL Server must use to store data. When defined, the role creates the provided directory and ensures correct permissions and ownership for it. If you change this path, the previously used directory and all of its content remain at the original path. |
| **mssql_datadir_mode** *string*                                        | The permissions to be set for the **`mssql_datadir`** path, in the format of the Ansible `file` module `mode` parameter. Quote the mode like `'755'` so Ansible parses it as a string to avoid conflicts with octal numbers. **Default:** `"755"` |
| **mssql_debug** *boolean*                                              | Whether to print the output of `sqlcmd` commands when inputting T-SQL statements and procedures. **Choices:** `false` (default), `true` |
| **mssql_edition** *string*                                             | The edition of SQL Server to install. Required when running the role to install SQL Server. Use a named edition, or a product key in the form `#####-#####-#####-#####-#####`, where `#` is a number or a letter. For more information, see [Configure SQL Server settings with environment variables on Linux](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-configure-environment-variables?view=sql-server-ver16). |
| **mssql_enable_sql_agent** *boolean*                                   | Whether to enable the SQL agent. Set to `true` to enable it, `false` to disable it, or leave unset to leave the current setting unchanged. **Choices:** `false`, `true` |
| **mssql_ha_ag_cluster_type** *string*                                  | The cluster type to configure. When set to `external`, the role configures the Always On availability group for high availability with Pacemaker as described in [Configure SQL Server Always On Availability Group for high availability on Linux](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-availability-group-configure-ha). When set to `none`, the role configures the Always On availability group for read-scale without Pacemaker as described in [Configure a SQL Server Availability Group for read-scale on Linux](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-availability-group-configure-rs?view=sql-server-ver15). **Choices:** `"external"` (default), `"none"` |
| **mssql_ha_ag_is_contained** *boolean*                                 | Whether to configure the availability group provided with **`mssql_ha_ag_name`** as contained. This is supported since SQL Server version 2022. **Choices:** `false` (default), `true` |
| **mssql_ha_ag_name** *string*                                          | The name of the availability group to configure. |
| **mssql_ha_ag_read_only_routing_list** *string*                        | A host variable that specifies the value of the `READ_ONLY_ROUTING_LIST` setting of the `PRIMARY_ROLE` option for the primary replica. Enclose the value in parentheses, as a comma-separated list of quoted replica names, optionally nested to group replicas; it is required for Ansible to render the value correctly. If you do not define this variable, the role does not set the `READ_ONLY_ROUTING_LIST` setting. For more information, see [Configure read-only routing for an Always On availability group](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/configure-read-only-routing-for-an-availability-group-sql-server?view=sql-server-ver16). |
| **mssql_ha_ag_reuse_system_db** *boolean*                              | Applicable only when **`mssql_ha_ag_is_contained`** is `true`. Whether to configure the availability group provided with **`mssql_ha_ag_name`** with the `reuse_system_db` setting. This is supported since SQL Server version 2022. **Choices:** `false` (default), `true` |
| **mssql_ha_ag_secondary_role_allow_connections** *string*              | A host variable that specifies the value of the `ALLOW_CONNECTIONS` setting of the `SECONDARY_ROLE` option for the replica. Leave unset or `null` for the SQL Server default, which is `ALL`. **Choices:** `"ALL"`, `"READ_ONLY"`, `"NO"`, `"None"` |
| **mssql_ha_cert_name** *string*                                        | The name of the certificate used to secure transactions between members of an Always On availability group. |
| **mssql_ha_configure** *boolean*                                       | Set to `true` to configure an SQL Server Always On availability group for high availability. Setting this to `false` does not remove an existing high availability configuration. Configuring for high availability is not supported on RHEL 7 because the `fedora.linux_system_roles.ha_cluster` role does not support RHEL 7. Ensure that hosts meet the prerequisites in [Configure SQL Server Always On Availability Group for high availability on Linux](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-availability-group-configure-ha), notably DNS resolution configured so that hosts can communicate using short names. To configure high availability, set **`mssql_ha_replica_type`** for each host in the inventory. Optionally, create one or more databases in SQL Server for replication and list them with **`mssql_ha_db_names`**. When set to `true`, the role opens the **`mssql_ha_endpoint_port`** firewall port, enables the `high-availability` firewall service, enables AlwaysOn Health events, creates a certificate on the primary replica and distributes it to the other replicas, configures the endpoint and the availability group with the type based on **`mssql_ha_ag_cluster_type`**, and joins the nodes to the configured availability group. When **`mssql_ha_prep_for_pacemaker`** is `true`, the role also configures the nodes for Pacemaker. **Choices:** `false` (default), `true` |
| **mssql_ha_db_names** *list / elements=string*                         | An optional variable. The list of names of one or more existing SQL databases to replicate in the cluster. The role backs up the databases provided if no backup newer than 3 hours exists to the `/var/opt/mssql/data/` directory. When you do not provide this variable and you are configuring a new SQL Server, the role creates a cluster without replicating databases in it. The role does not remove databases that are not listed with this variable from existing SQL Server clusters. To create databases for replication, write a T-SQL script that creates the databases and input it with **`mssql_pre_input_sql_file`**; this way the role runs your script to create the databases after ensuring that SQL Server is running, and then replicates the databases for high availability. **Default:** `[]` |
| **mssql_ha_endpoint_name** *string*                                    | The name of the endpoint to configure. |
| **mssql_ha_endpoint_port** *integer*                                   | The TCP port used to replicate data for an Always On availability group. Due to a SQL Server limitation, it is not possible to change an endpoint port number on an existing availability group when the availability group contains a configuration-only replica; re-create the availability group to change the port. If **`mssql_manage_firewall`** is `false`, open the firewall port defined with this variable prior to running this role. **Default:** `5022` |
| **mssql_ha_login** *string*                                            | The user created for Pacemaker in SQL Server. The SQL Server Pacemaker resource agent uses this user to connect to SQL Server to perform regular database health checks and to manage state transitions from a replica to primary when needed. |
| **mssql_ha_login_password** *string*                                   | The password for the **`mssql_ha_login`** user in SQL Server. |
| **mssql_ha_master_key_password** *string*                              | The password to set for the master key used with the certificate. |
| **mssql_ha_prep_for_pacemaker** *boolean*                              | Whether to configure SQL Server for Pacemaker. Applicable only when **`mssql_ha_ag_cluster_type`** is `external`. If set to `true`, the role configures the virtual IP in SQL Server, creates a user for Pacemaker in SQL Server, stores credentials for the Pacemaker user in `/var/opt/mssql/secrets/passwd`, and runs the `fedora.linux_system_roles.ha_cluster` role to configure Pacemaker. By default, this variable is `true` when **`mssql_ha_ag_cluster_type`** is not `none`, and `false` otherwise. **Choices:** `false`, `true` |
| **mssql_ha_private_key_password** *string*                             | The password to set for the private key used with the certificate. |
| **mssql_ha_replica_type** *string*                                     | A host variable that specifies the type of the replica to configure on this host. You must set this variable to `primary` for exactly one host, and you can set it to `witness` for a maximum of one host. Required when **`mssql_ha_configure`** is `true`; leave unset or `null` otherwise. **Choices:** `"primary"`, `"synchronous"`, `"asynchronous"`, `"witness"`, `"absent"`, `"None"` |
| **mssql_ha_reset_cert** *boolean*                                      | Whether to reset the certificates used by an Always On availability group. **Choices:** `false` (default), `true` |
| **mssql_ha_virtual_ip** *string*                                       | The virtual IP address to be configured for the SQL cluster. The role creates an availability group listener using the port provided with **`mssql_tcp_port`**, the IP address provided with this variable, and the `255.255.255.0` subnet mask. |
| **mssql_install_fts** *boolean*                                        | Set to `true` or `false` to install or remove the `mssql-server-fts` package that provides full-text search. Leave unset to leave the package unchanged. **Choices:** `false`, `true` |
| **mssql_install_powershell** *boolean*                                 | Set to `true` or `false` to install or remove the `powershell` package that provides PowerShell. Leave unset to leave the package unchanged. **Choices:** `false`, `true` |
| **mssql_ip_address** *string*                                          | The IP address that SQL Server listens on. When you set this variable, the role configures SQL Server with the defined IP address. When you do not define this variable when installing SQL Server, the role configures SQL Server to listen on the default IP address `0.0.0.0`, that is, to listen on every available network interface. When you do not define this variable when configuring a running SQL Server, the role does not change the IP address setting. |
| **mssql_logdir** *path*                                                | The path to the directory that SQL Server must use to store logs. When defined, the role creates the provided directory and ensures correct permissions and ownership for it. If you change this path, the previously used directory and all of its content remain at the original path. |
| **mssql_logdir_mode** *string*                                         | The permissions to be set for the **`mssql_logdir`** path, in the format of the Ansible `file` module `mode` parameter. Quote the mode like `'755'` so Ansible parses it as a string to avoid conflicts with octal numbers. **Default:** `"755"` |
| **mssql_manage_firewall** *boolean*                                    | Whether to open the firewall ports required by this role. When set to `true`, the role enables the firewall even if it was not enabled. The role uses the `fedora.linux_system_roles.firewall` role to manage the firewall, hence only firewall implementations supported by the `fedora.linux_system_roles.firewall` role work. When set to `false`, open the required ports prior to running this role. **Choices:** `false` (default), `true` |
| **mssql_manage_ha_cluster** *boolean*                                  | Whether to run the `fedora.linux_system_roles.ha_cluster` role from this role to configure Pacemaker. The `fedora.linux_system_roles.ha_cluster` role replaces the HA cluster configuration on the specified nodes: any settings not specified in the role variables are lost. To work around this, the `mssql` role does not set any variables for the `fedora.linux_system_roles.ha_cluster` role by default, to ensure that any existing Pacemaker configuration is not re-written. Set this variable to `true` and provide the variables for the `fedora.linux_system_roles.ha_cluster` role with the `mssql` role invocation to configure Pacemaker from this role. When you do not provide names or addresses, the `fedora.linux_system_roles.ha_cluster` role uses the play targets, and the high availability setup requires Pacemaker to be configured with short names; therefore, when you define hosts in the inventory by FQDN or IP address, or the default host IP address differs from the address Pacemaker must use, set the corresponding `fedora.linux_system_roles.ha_cluster` role variables such as `node_name`, `pcs_address`, or `corosync_addresses`. Set it to `false` when you want to run the `fedora.linux_system_roles.ha_cluster` role independently of the `mssql` role. **Choices:** `false` (default), `true` |
| **mssql_manage_selinux** *boolean*                                     | Applicable only on RHEL 9 and later when running as a SELinux-confined application. Whether to manage SELinux. When set to `true`, the role ensures the `mssql_port_t` SELinux port type for **`mssql_tcp_port`**, configures the SELinux context `mssql_db_t` for **`mssql_datadir`** and `mssql_var_t` for **`mssql_logdir`** when you define them, and ensures the `mssql_port_t` SELinux port type for **`mssql_ha_endpoint_port`** when you set **`mssql_ha_configure`** to `true`. **Choices:** `false` (default), `true` |
| **mssql_password** *string*                                            | The password for the database `sa` user. Required when running the role to install SQL Server. The password must have a minimum length of 8 characters, and include uppercase and lowercase letters, base 10 digits, or non-alphanumeric symbols. Do not use single quotes, double quotes, or spaces in the password because `sqlcmd` cannot authorize when the password includes those symbols. When running the role on a host that has SQL Server installed, **`mssql_password`** overwrites the existing `sa` user password to the one you specify. |
| **mssql_post_input_sql_content** *list / elements=string*              | SQL scripts to input at the end of the role invocation. Use a single-element list to input one script. When using this variable, also set **`mssql_password`** because authentication is required. **Default:** `[]` |
| **mssql_post_input_sql_file** *list / elements=path*                   | Paths to files containing SQL scripts to input at the end of the role invocation. To input T-SQL statements and stored procedures from files, create a file with the `.sql` extension that contains the SQL statements and procedures; example SQL scripts are in the `tests/files` directory of the role. Use a single-element list to input one file. When using this variable, also set **`mssql_password`** because authentication is required. **Default:** `[]` |
| **mssql_pre_input_sql_content** *list / elements=string*               | SQL scripts to input immediately after the role configures SQL Server. Use a single-element list to input one script. When using this variable, also set **`mssql_password`** because authentication is required. **Default:** `[]` |
| **mssql_pre_input_sql_file** *list / elements=path*                    | Paths to files containing SQL scripts to input immediately after the role configures SQL Server. To input T-SQL statements and stored procedures from files, create a file with the `.sql` extension that contains the SQL statements and procedures; example SQL scripts are in the `tests/files` directory of the role. Use a single-element list to input one file. When using this variable, also set **`mssql_password`** because authentication is required. **Default:** `[]` |
| **mssql_rpm_key** *string*                                             | The URL or path to the Microsoft RPM GPG keys. **Default:** `"https://packages.microsoft.com/keys/microsoft.asc"` |
| **mssql_rpm_key_2025** *string*                                        | The URL or path to the Microsoft RPM GPG key used to sign SQL Server 2025 and later packages. The role imports this key in addition to **`mssql_rpm_key`** only when **`mssql_version`** is 2025 or later. **Default:** `"https://packages.microsoft.com/keys/microsoft-2025.asc"` |
| **mssql_run_selinux_confined** *boolean*                               | Whether to run SQL Server as a confined application. If set to `true`, the role installs the `mssql-server-selinux` package. If set to `false`, the role removes the `mssql-server-selinux` package. SQL Server supports this functionality only on RHEL 9 and later running SQL Server version 2022 or 2025. See [Install SQL Server on RHEL 9](https://learn.microsoft.com/en-us/sql/linux/quickstart-install-connect-red-hat?view=sql-server-ver16&tabs=rhel9) for more information. By default, this variable resolves from the internal `__mssql_confined_supported` fact, which the role sets to `true` on RHEL 9 and later managed nodes and to `false` on older managed nodes. **Choices:** `false`, `true` |
| **mssql_secure_logging** *boolean*                                     | Set to `true` to suppress potentially sensitive output from tasks that handle credentials, secrets, and other sensitive data by setting `no_log: true` on those tasks. This prevents passwords, API tokens, SA passwords, and similar sensitive information from appearing in Ansible logs and console output. To debug issues with credential handling or secret management, temporarily set this variable to `false` to see the full output from these tasks; this may expose sensitive information in logs, so use it only in development or troubleshooting scenarios. **Choices:** `false`, `true` (default) |
| **mssql_server_repository** *string*                                   | The URL to the Microsoft SQL Server repository. Set a custom URL to fetch packages from your own location, for example a proxy server. When you do not provide this variable, the role uses the default value from the `vars/` directory based on the operating system. |
| **mssql_tcp_port** *integer*                                           | The port that SQL Server listens on. If **`mssql_manage_firewall`** is `false`, open the firewall port defined with **`mssql_tcp_port`** prior to running this role. To change the TCP port, set this variable to a different port. When **`mssql_manage_firewall`** is `true` and you change the TCP port, the role closes the previously opened firewall port. **Default:** `1433` |
| **mssql_tls_cert** *path*                                              | The path to the certificate file to copy to SQL Server for TLS encryption. Used together with **`mssql_tls_private_key`** instead of **`mssql_tls_certificates`**. You are responsible for creating and securing the certificate and private key files; it is assumed you have a CA that can issue these files. |
| **mssql_tls_certificates** *list / elements=dictionary*                | Use this variable to generate the certificate and private key for TLS encryption using the `fedora.linux_system_roles.certificate` role. The value of **`mssql_tls_certificates`** is set to the `certificate_requests` variable in the `certificate` role, so each element describes a certificate request. For example, an element with `name` `FILENAME`, `dns` `*.example.com`, and `ca` `self-sign` generates `FILENAME.crt` in `/etc/pki/tls/certs` and `FILENAME.key` in `/etc/pki/tls/private`. For more information, see the `certificate_requests` section in the `certificate` role documentation. When you set this variable, do not set **`mssql_tls_cert`** and **`mssql_tls_private_key`**. **Default:** `[]` |
| - **auto_renew** *boolean*                                             | Whether the certificate is renewed automatically before it expires. **Choices:** `false`, `true` (default) |
| - **ca** *string / required*                                           | The CA that issues the certificate, for example `self-sign` or `ipa`. |
| - **common_name** *string*                                             | The Common Name requested for the certificate subject. |
| - **contact_email** *string*                                           | The contact email requested for the certificate subject. |
| - **country** *string*                                                 | The country code requested for the certificate subject. |
| - **dns** *any*                                                        | A domain name or a list of domain names to include in the certificate Subject Alternative Name (SAN). |
| - **email** *any*                                                      | An email address or a list of email addresses to include in the certificate Subject Alternative Name (SAN). |
| - **extended_key_usage** *list / elements=string*                      | The Extended Key Usage attributes for the certificate. **Default:** `["id-kp-serverAuth", "id-kp-clientAuth"]` |
| - **group** *string*                                                   | The group name or group ID for the certificate and key files. |
| - **ip** *any*                                                         | An IP address or a list of IP addresses to include in the certificate Subject Alternative Name (SAN). |
| - **issuer** *string*                                                  | The issuer certificate nickname or template name. |
| - **key_size** *integer*                                               | The key size in bits. |
| - **key_usage** *list / elements=string*                               | The allowed Key Usage extensions for the certificate. **Choices:** `"digitalSignature"` (default), `"nonRepudiation"`, `"keyEncipherment"` (default), `"dataEncipherment"`, `"keyAgreement"`, `"keyCertSign"`, `"cRLSign"`, `"encipherOnly"`, `"decipherOnly"` |
| - **locality** *string*                                                | The locality requested for the certificate subject. |
| - **mode** *any*                                                       | The file system permissions for the certificate and key files. Accepts a string such as `0644` or an integer. |
| - **name** *string / required*                                         | The name of the certificate. A full path can be used to choose the directory where the files are stored. |
| - **organization** *string*                                            | The organization requested for the certificate subject. |
| - **organizational_unit** *string*                                     | The organizational unit requested for the certificate subject. |
| - **owner** *string*                                                   | The user name or user ID for the certificate and key files. |
| - **principal** *any*                                                  | A Kerberos principal or a list of Kerberos principals. |
| - **provider** *string*                                                | The underlying method used to request and manage the certificate. **Default:** `"certmonger"` |
| - **run_after** *string*                                               | A command to run after saving the certificate. |
| - **run_before** *string*                                              | A command to run before saving the certificate. |
| - **state** *string*                                                   | The state requested for the certificate subject. |
| **mssql_tls_enable** *boolean*                                         | Set to `true` or `false` to enable or disable TLS encryption. When set to `true`, the role copies or generates the TLS certificate and private key files in `/etc/pki/tls/certs/` and `/etc/pki/tls/private/` respectively, and configures SQL Server to encrypt connections using them. When set to `false`, the role configures SQL Server to not use TLS encryption. The role does not remove the existing certificate and private key files when this variable is set to `false`. **Choices:** `false`, `true` |
| **mssql_tls_force** *boolean*                                          | Set to `true` to replace the existing certificate and private key files on the host, if they exist in `/etc/pki/tls/certs/` and `/etc/pki/tls/private/` respectively. **Choices:** `false` (default), `true` |
| **mssql_tls_private_key** *path*                                       | The path to the private key file to copy to SQL Server for TLS encryption. Used together with **`mssql_tls_cert`** instead of **`mssql_tls_certificates`**. You are responsible for creating and securing the certificate and private key files; it is assumed you have a CA that can issue these files. |
| **mssql_tls_remote_src** *boolean*                                     | Applicable only when using **`mssql_tls_cert`** and **`mssql_tls_private_key`**. If `false`, the role searches for the **`mssql_tls_cert`** and **`mssql_tls_private_key`** files on the controller node. If `true`, the role searches for them on the managed nodes. **Choices:** `false` (default), `true` |
| **mssql_tls_self_sign** *boolean*                                      | Whether the certificates you use are self-signed. Based on this, the role decides whether to run `sqlcmd` with the `-C` argument to trust the certificates. **Choices:** `false` (default), `true` |
| **mssql_tls_version** *float*                                          | The TLS protocol version to use, as a number such as `1.2`. **Default:** `1.2` |
| **mssql_tools_versions** *list / elements=integer*                     | Versions of the SQL Tools package (`mssql-tools`) to install and to use `sqlcmd` from. The role uses `sqlcmd` to check the password for the `sa` user and to run the T-SQL scripts given with **`mssql_pre_input_sql_file`**, **`mssql_post_input_sql_file`**, **`mssql_pre_input_sql_content`**, and **`mssql_post_input_sql_content`**. By default, the role installs and uses the latest version, `18`. Set this variable to `[17, 18]` to install two versions in parallel. When this variable contains multiple elements, the role installs each version but uses `sqlcmd` from the latest provided version. The role does not remove `mssql-tools` packages when you unset a version with this variable. If you use version 18 and **`mssql_tls_enable`** with self-signed certificates, set **`mssql_tls_self_sign`** to `true`. **Default:** `[18]` |
| **mssql_tune_for_fua_storage** *boolean*                               | Set to `true` or `false` to enable or disable settings that improve performance on hosts that support the Forced Unit Access (FUA) capability. Only set this variable to `true` if your hosts are configured for FUA capability. When set to `true`, the role enables trace flag 3979 as a startup parameter, sets `control.alternatewritethrough` to `0`, and sets `control.writethrough` to `1`. When set to `false`, the role disables trace flag 3979 as a startup parameter and sets `control.alternatewritethrough` and `control.writethrough` to `0`. For more details, see the SQL Server and Forced Unit Access (FUA) I/O subsystem capability section in [Performance best practices and configuration guidelines for SQL Server on Linux](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-performance-best-practices?view=sql-server-ver15). **Choices:** `false`, `true` |
| **mssql_upgrade** *boolean*                                            | Set to `true` to upgrade SQL Server to the version set with **`mssql_version`**. **Choices:** `false` (default), `true` |
| **mssql_version** *integer*                                            | The version of SQL Server to configure, as an integer such as `2022`. When not set, the role sets this variable to the currently installed SQL Server version. The supported versions per platform are listed in the Synopsis section. |

### Attributes

| Attribute      | Support                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Description |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| **idempotent** | **partial** Package installation, configuration, storage paths, TLS files, and firewall ports are applied idempotently. The SQL script input tasks are **not** idempotent; the role inputs SQL scripts whenever **`mssql_pre_input_sql_file`**, **`mssql_post_input_sql_file`**, **`mssql_pre_input_sql_content`**, or **`mssql_post_input_sql_content`** is set. Creating AD users with the `adutil` tool is **not** idempotent; it always reports a changed status. The `fedora.linux_system_roles.ha_cluster` role is not idempotent and always returns a changed state. | When run twice in a row with the same arguments, the second run reports no change. This assumes the managed host has not changed in a relevant way between runs. |
| **platforms**  | **full** `Fedora` `RHEL` and compatible Enterprise Linux 7, 8, 9, and 10, including `CentOS`, `AlmaLinux`, and `Rocky Linux` `SLES` 15 SP5 `openSUSE Leap` 15.5                                                                                                                                                                                                                                                                                                                                                                                                             | Target operating systems. |

### Examples

```yaml
- name: Install and configure SQL Server with the minimum required variables
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2019
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
  roles:
    - linux-system-roles.mssql

- name: Run SQL Server as a confined application on RHEL 9 or later
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2022
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_run_selinux_confined: true
    mssql_manage_selinux: true
  roles:
    - linux-system-roles.mssql

- name: Input SQL script files and SQL script content to SQL Server
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2019
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_pre_input_sql_file:
      - script0.sql
    mssql_post_input_sql_file:
      - script1.sql
      - script2.sql
    mssql_pre_input_sql_content:
      - |-
        USE master;
        IF NOT EXISTS (
          SELECT name FROM sys.server_principals
          WHERE name = '<mydomain>\<myADlogin>'
        )
        BEGIN
          PRINT 'A <mydomain>\<myADlogin> login does not exist, creating';
          CREATE LOGIN [<mydomain>\<myADlogin>] FROM WINDOWS;
          PRINT 'The <mydomain>\<myADlogin> login created successfully';
        END
        ELSE
        BEGIN
          PRINT 'A <mydomain>\<myADlogin> login already exists, skipping'
        END
    mssql_post_input_sql_content:
      - CREATE DATABASE ExampleDB1
      - |-
        IF NOT EXISTS(
          SELECT name
          FROM sys.databases
          WHERE name = 'ExampleDB2'
        )
        BEGIN
          PRINT 'Creating the ExampleDB2 database';
          CREATE DATABASE ExampleDB2;
          PRINT 'The ExampleDB2 database created successfully';
        END
        ELSE
        BEGIN
          PRINT 'The ExampleDB2 database already exists, skipping';
        END
        GO
  roles:
    - linux-system-roles.mssql

- name: Configure SQL Server with a custom IP address and TCP port
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2019
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_ip_address: 0.0.0.0
    mssql_tcp_port: 1433
    mssql_manage_firewall: true
  roles:
    - linux-system-roles.mssql

- name: Configure TLS encryption with existing certificate files
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2019
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_manage_firewall: true
    mssql_tls_enable: true
    # The certificate files must exist on the controller node.
    # Set mssql_tls_remote_src to true if they exist on the managed node.
    mssql_tls_cert: mycert.pem
    mssql_tls_private_key: mykey.key
    mssql_tls_version: 1.2
    mssql_tls_force: false
  roles:
    - linux-system-roles.mssql

- name: Configure TLS encryption with the certificate role
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2019
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_manage_firewall: true
    mssql_tls_enable: true
    mssql_tls_certificates:
      - name: cert_name
        dns: "*.example.com"
        ca: self-sign
  roles:
    - linux-system-roles.mssql

- name: Configure an availability group with the none cluster type for read-scale without Pacemaker
  # Set mssql_ha_replica_type for each host in the inventory, for example:
  #   all:
  #     hosts:
  #       client-mssql-1:
  #         mssql_ha_replica_type: primary
  #       client-mssql-2:
  #         mssql_ha_replica_type: asynchronous
  #       client-mssql-3:
  #         mssql_ha_replica_type: asynchronous
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2022
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_manage_firewall: true
    mssql_ha_configure: true
    mssql_ha_ag_cluster_type: none
    mssql_ha_endpoint_port: 5022
    mssql_ha_cert_name: ExampleCert
    mssql_ha_master_key_password: "p@55w0rD1"
    mssql_ha_private_key_password: "p@55w0rD2"
    mssql_ha_reset_cert: false
    mssql_ha_endpoint_name: Example_Endpoint
    mssql_ha_ag_name: ExampleAG
    mssql_ha_db_names:
      - ExampleDB1
      - ExampleDB2
  roles:
    - linux-system-roles.mssql

- name: Configure an availability group with Pacemaker on bare metal
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2019
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_manage_firewall: true
    mssql_ha_configure: true
    mssql_ha_ag_cluster_type: external
    mssql_ha_endpoint_port: 5022
    mssql_ha_cert_name: ExampleCert
    mssql_ha_master_key_password: "p@55w0rD1"
    mssql_ha_private_key_password: "p@55w0rD2"
    mssql_ha_reset_cert: false
    mssql_ha_endpoint_name: Example_Endpoint
    mssql_ha_ag_name: ExampleAG
    mssql_ha_db_names:
      - ExampleDB1
      - ExampleDB2
    mssql_ha_login: ExampleLogin
    mssql_ha_login_password: "p@55w0rD3"
    mssql_ha_virtual_ip: 192.0.2.1
    mssql_manage_ha_cluster: true
    ha_cluster_cluster_name: "{{ mssql_ha_ag_name }}"
    ha_cluster_hacluster_password: "p@55w0rD4"
    ha_cluster_sbd_enabled: true
    ha_cluster_cluster_properties:
      - attrs:
          - name: cluster-recheck-interval
            value: 2min
          - name: start-failure-is-fatal
            value: true
          - name: stonith-enabled
            value: true
          - name: stonith-watchdog-timeout
            value: 10
    ha_cluster_resource_primitives:
      - id: ag_cluster
        agent: ocf:mssql:ag
        instance_attrs:
          - attrs:
              - name: ag_name
                value: "{{ mssql_ha_ag_name }}"
        meta_attrs:
          - attrs:
              - name: failure-timeout
                value: 60s
      - id: virtualip
        agent: ocf:heartbeat:IPaddr2
        instance_attrs:
          - attrs:
              - name: ip
                value: "{{ mssql_ha_virtual_ip }}"
        operations:
          - action: monitor
            attrs:
              - name: interval
                value: 30s
    ha_cluster_resource_clones:
      - resource_id: ag_cluster
        promotable: yes
        meta_attrs:
          - attrs:
              - name: notify
                value: true
    ha_cluster_constraints_colocation:
      - resource_leader:
          id: ag_cluster-clone
          role: Promoted
        resource_follower:
          id: virtualip
        options:
          - name: score
            value: INFINITY
    ha_cluster_constraints_order:
      - resource_first:
          id: ag_cluster-clone
          action: promote
        resource_then:
          id: virtualip
          action: start
  roles:
    - linux-system-roles.mssql

- name: Configure an availability group with Pacemaker on VMWare
  hosts: all
  # Note that production environments require Pacemaker configured with
  # fencing agents; this example configures the stonith:fence_vmware_soap
  # agent.
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2019
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_manage_firewall: true
    mssql_ha_configure: true
    mssql_ha_ag_cluster_type: external
    mssql_ha_endpoint_port: 5022
    mssql_ha_cert_name: ExampleCert
    mssql_ha_master_key_password: "p@55w0rD1"
    mssql_ha_private_key_password: "p@55w0rD2"
    mssql_ha_reset_cert: false
    mssql_ha_endpoint_name: Example_Endpoint
    mssql_ha_ag_name: ExampleAG
    mssql_ha_db_names:
      - ExampleDB1
      - ExampleDB2
    mssql_ha_login: ExampleLogin
    mssql_ha_login_password: "p@55w0rD3"
    mssql_ha_virtual_ip: 192.0.2.1
    mssql_manage_ha_cluster: true
    ha_cluster_cluster_name: "{{ mssql_ha_ag_name }}"
    ha_cluster_hacluster_password: "p@55w0rD4"
    ha_cluster_cluster_properties:
      - attrs:
          - name: cluster-recheck-interval
            value: 2min
          - name: start-failure-is-fatal
            value: true
          - name: stonith-enabled
            value: true
    ha_cluster_resource_primitives:
      - id: vmfence
        agent: stonith:fence_vmware_soap
        instance_attrs:
          - attrs:
              - name: username
                value: vmware_Login
              - name: passwd
                value: vmware_password
              - name: ip
                value: vmware_ip
              - name: ssl_insecure
                value: 1
      - id: ag_cluster
        agent: ocf:mssql:ag
        instance_attrs:
          - attrs:
              - name: ag_name
                value: "{{ mssql_ha_ag_name }}"
        meta_attrs:
          - attrs:
              - name: failure-timeout
                value: 60s
      - id: virtualip
        agent: ocf:heartbeat:IPaddr2
        instance_attrs:
          - attrs:
              - name: ip
                value: "{{ mssql_ha_virtual_ip }}"
        operations:
          - action: monitor
            attrs:
              - name: interval
                value: 30s
    ha_cluster_resource_clones:
      - resource_id: ag_cluster
        promotable: yes
        meta_attrs:
          - attrs:
              - name: notify
                value: true
    ha_cluster_constraints_colocation:
      - resource_leader:
          id: ag_cluster-clone
          role: Promoted
        resource_follower:
          id: virtualip
        options:
          - name: score
            value: INFINITY
    ha_cluster_constraints_order:
      - resource_first:
          id: ag_cluster-clone
          action: promote
        resource_then:
          id: virtualip
          action: start
  roles:
    - linux-system-roles.mssql

- name: Configure an availability group with Pacemaker on Azure
  hosts: all
  # For the Azure prerequisites, such as creating the fencing resources
  # and the load balancer probe port, see the Microsoft documentation:
  # https://docs.microsoft.com/en-us/azure/virtual-machines/workloads/sap/high-availability-guide-rhel-pacemaker#1-create-the-stonith-devices
  # https://docs.microsoft.com/en-us/azure/azure-sql/virtual-machines/linux/rhel-high-availability-stonith-tutorial?view=azuresql
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2019
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_manage_firewall: true
    mssql_ha_configure: true
    mssql_ha_ag_cluster_type: external
    mssql_ha_endpoint_port: 5022
    mssql_ha_cert_name: ExampleCert
    mssql_ha_master_key_password: "p@55w0rD1"
    mssql_ha_private_key_password: "p@55w0rD2"
    mssql_ha_reset_cert: false
    mssql_ha_endpoint_name: Example_Endpoint
    mssql_ha_ag_name: ExampleAG
    mssql_ha_db_names:
      - ExampleDB1
      - ExampleDB2
    mssql_ha_login: ExampleLogin
    mssql_ha_login_password: "p@55w0rD3"
    # Set mssql_ha_virtual_ip to the frontend IP address configured in
    # the Azure load balancer.
    mssql_ha_virtual_ip: 192.0.2.1
    mssql_manage_ha_cluster: true
    ha_cluster_cluster_name: "{{ mssql_ha_ag_name }}"
    ha_cluster_hacluster_password: "p@55w0rD4"
    ha_cluster_extra_packages:
      - fence-agents-azure-arm
    ha_cluster_cluster_properties:
      - attrs:
          - name: cluster-recheck-interval
            value: 2min
          - name: start-failure-is-fatal
            value: true
          - name: stonith-enabled
            value: true
          - name: stonith-timeout
            value: 900
    ha_cluster_resource_primitives:
      - id: rsc_st_azure
        agent: stonith:fence_azure_arm
        instance_attrs:
          - attrs:
              - name: login
                value: ApplicationID
              - name: passwd
                value: servicePrincipalPassword
              - name: resourceGroup
                value: resourceGroupName
              - name: tenantId
                value: tenantID
              - name: subscriptionId
                value: subscriptionID
              - name: power_timeout
                value: 240
              - name: pcmk_reboot_timeout
                value: 900
      - id: azure_load_balancer
        agent: azure-lb
        instance_attrs:
          - attrs:
              # The probe port configured in Azure.
              - name: port
                value: 59999
      - id: ag_cluster
        agent: ocf:mssql:ag
        instance_attrs:
          - attrs:
              - name: ag_name
                value: "{{ mssql_ha_ag_name }}"
        meta_attrs:
          - attrs:
              - name: failure-timeout
                value: 60s
      - id: virtualip
        agent: ocf:heartbeat:IPaddr2
        instance_attrs:
          - attrs:
              - name: ip
                value: "{{ mssql_ha_virtual_ip }}"
        operations:
          - action: monitor
            attrs:
              - name: interval
                value: 30s
    ha_cluster_resource_groups:
      - id: virtualip_group
        resource_ids:
          - azure_load_balancer
          - virtualip
    ha_cluster_resource_clones:
      - resource_id: ag_cluster
        promotable: yes
        meta_attrs:
          - attrs:
              - name: notify
                value: true
    ha_cluster_constraints_colocation:
      - resource_leader:
          id: ag_cluster-clone
          role: Promoted
        resource_follower:
          id: azure_load_balancer
        options:
          - name: score
            value: INFINITY
    ha_cluster_constraints_order:
      - resource_first:
          id: ag_cluster-clone
          action: promote
        resource_then:
          id: azure_load_balancer
          action: start
    # Open the probe port configured in Azure in the firewall.
    firewall:
      - port: 59999/tcp
        state: enabled
        permanent: true
        runtime: true
  roles:
    - fedora.linux_system_roles.firewall
    - linux-system-roles.mssql

- name: Configure AD authentication with general parameters
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2022
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_manage_firewall: true
    mssql_ad_configure: true
    mssql_ad_sql_user: sqluser
    mssql_ad_sql_password: "p@55w0rD1"
    ad_integration_realm: domain.com
    ad_integration_user: Administrator
    ad_integration_password: Secret123
    ad_integration_manage_dns: true
    ad_integration_dns_server: 1.1.1.1
    ad_integration_dns_connection_name: eth0
    ad_integration_dns_connection_type: ethernet
    mssql_post_input_sql_content: |-
      USE master;
      IF NOT EXISTS (
        SELECT name FROM sys.server_principals
        WHERE name = '<mydomain>\<myADlogin>'
      )
      BEGIN
        PRINT 'A <mydomain>\<myADlogin> login does not exist, creating';
        CREATE LOGIN [<mydomain>\<myADlogin>] FROM WINDOWS;
        PRINT 'The <mydomain>\<myADlogin> login created successfully';
      END
      ELSE
      BEGIN
        PRINT 'A <mydomain>\<myADlogin> login already exists, skipping'
      END
  roles:
    - linux-system-roles.mssql

- name: Configure AD authentication with a pre-created keytab file
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2022
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_manage_firewall: true
    mssql_ad_configure: true
    mssql_ad_keytab_file: /path/to/file
    mssql_ad_keytab_remote_src: false
    mssql_ad_sql_user: sqluser
    ad_integration_realm: domain.com
    ad_integration_user: Administrator
    ad_integration_manage_dns: true
    ad_integration_dns_server: 1.1.1.1
    ad_integration_dns_connection_name: eth0
    ad_integration_dns_connection_type: ethernet
  roles:
    - linux-system-roles.mssql

- name: Configure AD authentication without joining to AD
  hosts: all
  vars:
    mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true
    mssql_accept_microsoft_cli_utilities_for_sql_server_eula: true
    mssql_accept_microsoft_sql_server_standard_eula: true
    mssql_version: 2022
    mssql_password: "p@55w0rD"
    mssql_edition: Evaluation
    mssql_manage_firewall: true
    mssql_ad_configure: true
    mssql_ad_join: false
    mssql_ad_sql_user: sqluser
    mssql_ad_kerberos_user: user_administrator
    mssql_ad_kerberos_password: Secret123
    ad_integration_realm: domain.com
  roles:
    - linux-system-roles.mssql
```

### Return Variables

The following variables are set by this role:

| Key                              | Description |
| -------------------------------- | --- |
| **mssql_tls_cert** *path*        | The path to the TLS certificate file, either as provided by the user, or generated by the `fedora.linux_system_roles.certificate` role from the `name` of the first entry in **`mssql_tls_certificates`**. **Returned:** When TLS is configured. **Sample:** `"cert_name.crt"` |
| **mssql_tls_private_key** *path* | The path to the TLS private key file, either as provided by the user, or generated by the `fedora.linux_system_roles.certificate` role from the `name` of the first entry in **`mssql_tls_certificates`**. **Returned:** When TLS is configured. **Sample:** `"cert_name.key"` |
| **mssql_version** *integer*      | The SQL Server version currently installed on the host. The role sets this variable when the user does not define it, so that later tasks and plays can use the installed version. **Returned:** Always. **Sample:** `2022` |

### Authors

- Sergei Petrosian (@spetrosi)
