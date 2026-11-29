# vitess guide - transport security model

[[Vitess]]

https://vitess.io/docs/17.0/user-guides/configuration-advanced/transport-security-model/

https://vitess.io/docs/archive/14.0/reference/features/transport-security-model/

> ## Protocols involved [#](https://vitess.io/docs/archive/14.0/user-guides/configuration-advanced/transport-security-model/#protocols-involved)
> 
> Of all the data, meta-data and control paths enumerated above, they use one of three protocols:
> 
> - MySQL binary protocol
> - gRPC (using HTTP/2 as transport)
> - HTTP

> - application → vtgate
> 	- TCP port 3306 or 15306 (MySQL)
> 	- TCP port 15999 (gRPC)

- Server side config:
	- generate CA private key and cert
		- this is the root of your hierarchy
	- generate private key for specific component
	- use that to generate a CSR
		- CSR = Certificate Signing Request https://en.wikipedia.org/wiki/Certificate_signing_request
	- Install server cert and private key to the component
		- pretty sure this just means passing the correct flags
- Server side auth, configure client side
	- install the CA
- Client authentication
	- [[mTLS]]
	- [[MySQL Protocol]]: username/password

not clear what the difference is between "Server authentication" and "Client authentication". They both mention client-side

## walk through

recommends https://github.com/OpenVPN/easy-rsa

section: https://vitess.io/docs/archive/14.0/user-guides/configuration-advanced/transport-security-model/#application-to-vtgate

DN = "Distinguished Name"

-  `easyrsa gen-req` to create
	- `.key`
	- `.req`
- `easyrsa sign-req` to create from teh request
	- `.crt`

copy to config dir, and pass args to vtgate binary

```
  --mysql_server_ssl_key ~/config/vtgate1.key --mysql_server_ssl_cert ~/config/vtgate1.crt --mysql_server_require_secure_transport
```


> If TLS was not setup on the vtgate at all, an error like this could have resulted:
> 
> ```
>   ERROR 2026 (HY000): SSL connection error: SSL is required but the server doesn't support it
> ```

This is the error I was getting when trying to connect via Sequel Ace