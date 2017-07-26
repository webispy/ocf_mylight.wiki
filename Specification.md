- https://openconnectivity.org/developer/specifications

## Terminology
* ACL: Access Control List
* SACL: Signed Access Control List
* ACE: Access Control Entry
* SRM: Secure Resource Manager
* BS: Bootstrap Server
* BC: Bootstrapping Credential
* BP: Bootstrapping Parameters
* icv: Spec version of the core specification this device is implemented to. (e.g. ocf.1.1.0)
* dmv: Data Model Version. Spec version of the Resource Specification to which this device data model is implemented. (e.g. ocf.res.1.0.0, ocf.sh.1.0.0)
* OTM: Ownership Transfer Methods
* doxm: Device Owner Transfer Method
* OBT: Onboarding Tool
* RD: Resource Directory
* rt: Resource Type
* if: Interface
* p: Policy
* bm: bitmask corresponds to a specific Policyt rule.
  * Bit 0 (discoverable flag)
  * Bit 1 (observable flag)
* di: Device ID
* wk: Wellknown
* RAML: RESTful API Modeling Language
* SSV: String with Space Separated Values
* BSP: Blank(i.e. space) separated list of values encoded within a string.
* CSV: Comma separated list of values encoded within a string.

## Interfaces
- oic.if.baseline (baseline) - RETRIEVE, UPDATE
- oic.if.ll (links list) - RETRIEVE
- oic.if.b (batch) - RETRIEVE, UPDATE
- oic.if.r (read-only) - RETRIEVE
- oic.if.rw (read-write) - RETRIEVE, UPDATE
- oic.if.a (actuator)- CREATE, RETRIEVE, UPDATE
- oic.if.s (sensor) - RETRIEVE

## Mapping of CRUDN to CoAP
- RETRIEVE: GET
- CREATE: POST or PUT
- UPDATE: POST
- DELETE: DELETE

## CoAP over TCP
- KeepAlive
  - '/oic/ping' (rt=oic.wk.ping, if=oic.if.rw) - Ping
    - prop: 'in' (integer) - Interval

## Versioning
- OIC 1.1 Client <-- OK --> OIC 1.1 Server
  - GET /oic/res with application/cbor
  - Response /oic/res per OIC 1.1
- OIC 1.1 Clinet <-- OK --> OCF 1.0 Server
  - GET /oic/res with application/cbor
  - Response /oic/res per OIC 1.1
- OCF 1.0 Client <-- OK --> OCF 1.0 Server
  - GET /oic/res with application/vnd.ocf+cbor
  - Response /oic/res per OCF 1.0
- retry with fallback case
  - Try 1) OCF 1.0 Client <--> OIC 1.1 Server
    - GET /oic/res with application/vnd.ocf+cbor
    - Response with error
  - Try 2) OCF 1.0 Client <--> OIC 1.1 Server
    - GET /oic/res with application/cbor
    - Response with OIC 1.1
