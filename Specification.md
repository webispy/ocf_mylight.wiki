# OCF v1.0.0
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

## Core Resources
- /oic/res (rt=oic.wk.res, if=oic.if.ll) - Default
  - prop: 'n' (string) - Name
  - prop: 'links' (array) - Links
  - prop: 'mpro' (ssv) - Messaging Protocol
- /oic/p (rt=oic.wk.p, if=oic.if.r) - Platform
  - prop: 'pi' (string) - Platform ID
  - prop: 'mnmn' (string) - Manufacturer Name
  - prop: 'mnml' (uri) - Manufacturer Details Link
  - prop: 'mnmo' (string) - Model Number
  - prop: 'mndt' (date) - Date of Manufacturer
  - prop: 'mnpv' (string) - Platform Version
  - prop: 'mnos' (string) - OS Version
  - prop: 'mnhw' (string) - Hardware Version
  - prop: 'mnfv' (string) - Firmware Version
  - prop: 'mnsl' (uri) - Support Link
  - prop: 'st' (date-time) - System Time
  - prop: 'vid' (string) - Vendor ID
- /oic/d (rt=oic.wk.d{, device-specific-rt}, if=oic.if.r) - Device
  - prop: 'n' (string) - Device Name
  - prop: 'icv' (string) - Spec Version
  - prop: 'di' (uuid) - Device ID
  - prop: 'dmv' (csv) - Data Model Version
  - prop: 'piid' (uuid) - Protocol Independent ID
  - prop: 'ld' (array) - Localized Descriptions
  - prop: 'sv' (string) - Software Version
  - prop: 'dmn' (array) - Manufacturer Name
  - prop: 'dmno' (string) - Model Number
- no pre-defined uri (e.g. /example/oic/con) (rt=oic.wk.con, oic.wk.con.p, if=oic.if.rw) - Configuration
- /oic/mnt (rt=oic.wk.mnt, if=oic.if.rw) - Maintenance
  - prop: 'fr' (boolean) - Factory_Reset
  - prop: 'rb' (boolean) - Reboot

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

