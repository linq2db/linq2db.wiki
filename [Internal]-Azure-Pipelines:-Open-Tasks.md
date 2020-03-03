Azure pipelines TODO list

- Providers: configure SAP HANA testing
- Providers: low-priority - configure other missing provider/platform/version combinations from azure test matrix
- move to own images at least for problematic/missing databases. E.g. for Sybase we miss utf-8
- flaky test: TruncateIdentityNoResetTest("Oracle.11.Managed") Expected 4, got 22
- docker run download error. need to check return code and retry. Observed for: Firebird3, Oracle11, mssql2017 (probably universal connectivity issue)
- docker for mac: docker doesn't start ("docker info" check fails) in time. Probably should kill process and restart
- probably incorrect healthcheck for pgsql windows container. Sometimes fails when pgsql restarts. Need more robust procedure
- "container is not running" error. Need to detect and restart docker run. Observer: pgsql 12
- docker for mack install failed. Detect and restart brew command
- modern versions of docker for mac doesn't work. probably just wait for fix from docker and use old version
- rewrite docker startup scripts to powershell. bash is bad, mkay?