## Help and connectivity tests
```
nc -h                              # Show installed command options
command -v nc                     # Find executable in PATH
man nc                            # Open locally installed manual
nc -vz -w 3 127.0.0.1 8000         # Test TCP connectivity with a three-second timeout
nc -4 -vz 127.0.0.1 8000           # Test TCP connectivity using IPv4
nc -6 -vz ::1 8000                 # Test TCP connectivity using IPv6
nc -n -vz 127.0.0.1 8000           # Test TCP connectivity without resolving names
ss -tln                           # Display listening TCP sockets on the current host
```
## Local text exchange
```
nc -l 127.0.0.1 9000               # Start a listener on the specified address and port
nc 127.0.0.1 9000                  # Connect to a listening TCP service
```
