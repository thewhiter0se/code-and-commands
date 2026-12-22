## Help and configuration
```
nmap --help                                                # Show supported options and syntax for the installed version.
nmap --version                                             # Identify installed release before comparing available features.
nmap --iflist                                              # List local interfaces and routes for troubleshooting.
```
## Target and host discovery
```
nmap -sL -n 127.0.0.1                                      # List the target without probing it or requesting DNS lookups.
nmap -sn 127.0.0.1                                         # Check host availability without scanning ports.
nmap -n 127.0.0.1                                          # Report numeric addresses without DNS name resolution.
nmap -Pn 127.0.0.1                                         # Check ports on a known local host without host discovery.
nmap -6 ::1                                                # Check the IPv6 loopback rather than the IPv4 loopback.
```
## Scan types
```
nmap 127.0.0.1                                             # Standard scan of common TCP ports on the local machine.
nmap -sT 127.0.0.1                                         # Use ordinary TCP connections to inventory local listeners.
nmap -sS -p 22,80,443 127.0.0.1                            # Use TCP SYN probes to examine selected local ports; privileges required.
nmap -sU -p 53,123 127.0.0.1                               # Check UDP services such as DNS and NTP on the local host.
```
## Port selection
```
nmap -p 443 127.0.0.1                                      # Check one specific TCP port.
nmap -p 22,80,443 127.0.0.1                                # Check a set of selected TCP ports.
nmap -p 1-1024 127.0.0.1                                   # Inventory well-known TCP ports on the local machine.
nmap -p- 127.0.0.1                                         # Inventory TCP ports 1 through 65535 on the local machine.
nmap -F 127.0.0.1                                          # Use a smaller set of common ports for a faster local check.
nmap --top-ports 20 127.0.0.1                              # Check the 20 most common ports for the chosen scan type.
nmap -p 8000-8010 --exclude-ports 8005 127.0.0.1           # Check a range while omitting a particular port.
```
## Service identification and OS detection
```
nmap -sV -p 22,80,443 127.0.0.1                            # Identify responding local services and likely software versions.
nmap -sV --version-light -p 8000 127.0.0.1                 # Use fewer service-identification probes on the local test app.
nmap -O 127.0.0.1                                          # Estimate the operating system from network behavior; requires privileges.
nmap --script-help http-title                              # Read the installed HTTP title script documentation without running it.
nmap --script-help ssl-cert                                # Read the installed certificate inspection script documentation without running it.
```
## Output and reporting
```
nmap --open 127.0.0.1                                      # Focus output on open or potentially open ports.
nmap --reason 127.0.0.1                                    # Show why Nmap assigned each reported port state.
nmap -v 127.0.0.1                                          # Show a more detailed progress and results display.
nmap -vv 127.0.0.1                                         # Increase verbosity another level for troubleshooting.
nmap -oN local-scan.txt 127.0.0.1                          # Save normal human-readable output to a file.
nmap -oX local-scan.xml 127.0.0.1                          # Save structured XML output for import into analysis tools.
nmap -oG local-scan.gnmap 127.0.0.1                        # Save legacy grep-friendly output; XML is preferred for new tooling.
nmap -oA local-scan 127.0.0.1                              # Save normal, XML and grep-friendly output under one basename.
nmap --stats-every 5s 127.0.0.1                            # Print periodic progress statistics during a longer local scan.
```
## Local scan reliability and debugging
nmap --host-timeout 30s 127.0.0.1                          # Set a time limit for a local scan; incomplete results may be discarded.
nmap --max-retries 2 127.0.0.1                             # Limit retransmissions; fewer retries may reduce accuracy.
nmap --reason -p 8000 127.0.0.1                            # Diagnose why one local test-service port was classified as it was.
nmap -d -p 8000 127.0.0.1                                  # Enable debug output for investigating scan behavior on a local port.
