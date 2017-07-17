# OIC v1.1.2

## URI
- `oic://<Authority>/<Path>?<Query>`
- Authority: `<host>:<port>`
- Namespace: URI prefix "/oic/" is reserved as a namespace for URIs defined in OCP specifications.

## Secutiy
- /oic/sec/doxm - Device Owner Transfer Resource (OTM method, Owned, Device uuid, Device owner uuid, etc...)
- /oic/sec/pstat - Provisioning Status Resource (Onboarding state, Is operational, etc...)
- /oic/sec/acl - ACL Resource (Access control list entries)
- /oic/sec/amacl - Access Manager ACL Resource
- /oic/sec/sacl - Signed ACL Resource
- /oic/sec/cred - Credential Resource
  - Pair-wise shared key: Owner PSK
  - Asymmetric key w/ cert: Manufacturer Injection key
  - Trust root certificate
- /oic/sec/crl - Certificate Revocation List
- /oic/sec/svc - Security Services Resource
