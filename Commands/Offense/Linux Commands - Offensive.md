### HTTP - Inspect Web requests
```
curl --version  
curl -I http://127.0.0.1:8000/  
curl -i http://127.0.0.1:8000/
curl -v http://127.0.0.1:8000/
curl --max-time 5 http://127.0.0.1:8000/
curl -o local-response.html http://127.0.0.1:8000/
```
### Query DNS Records
```
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
dig example.com TXT
dig example.com SOA
host example.com
nslookup example.com
```
### Certificates and cryptography inspection
```
openssl version
openssl x509 -in certificate.pem -noout -subject -issuer -dates
openssl x509 -in certificate.pem -noout -fingerprint -sha256
openssl x509 -in certificate.pem -noout -text
openssl verify -CAfile trusted-ca.pem certificate.pem
openssl dgst -sha256 sample.bin
```
### Local lab setup
```
python -m http.server 8000 --bind 127.0.0.1 --directory ./lab-public
curl -I http://127.0.0.1:8000/
ss -tln
python -m json.tool sample.json
jq . sample.json
```
