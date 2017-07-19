## Version
* 1.2.1
  * OIC Certification support.
  * OCF Certification not support.
* 1.3.x
  * OCF Certification support.

## Tools
* ACL JSON(e.g. oic_svr_db_server.json) Guideline
  * https://wiki.iotivity.org/acl_guideline
  * Wildcard("*") can be used for each property to match any value
  * subjectuuid: UUID of the device to which the ACE applies
  * permission: CRUDN bitmask
    * 0b00000: No permission
    * 0b00001: Create
    * 0b00010: Read
    * 0b00100: Update
    * 0b01000: Delete
    * 0b10000: Notify
* JSON to DAT(e.g. oic_svr_db_server.dat) Converting
  ```sh
    $ scons RELEASE=true SECURED=1 (build iotivity with secured option)
    $ ./out/linux/x86_64/release/resource/csdk/security/tool/json2cbor <json_file_name> <cbor_file_name>
```