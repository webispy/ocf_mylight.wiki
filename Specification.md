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
* RD: Resource Directory
* CTT: Certification Test Tool
* PICS:
* rt: Resource Type
* if: Interface
* di: Device ID
* wk: Wellknown
* RAML: RESTful API Modeling Language
* SSV: String with Space Separated Values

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

# OCF SmartHome v1.0.0
- dmv: ocf.sh.1.0.0

## Light
- Device Type(rt): oic.d.light
- Resource name: Binary Switch
- Resource Type: oic.r.switch.binary (https://www.oneiota.org/revisions/2468)
  - prop: 'value' (boolean) - Status of the switch

