Using a [Legacy Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html), multiple coercions can be applied on an incoming / outgoing dataset which follows a pre-defined cascaded sequence of application of these coercions based on configured fields in the rule.

**Note : Not every field in a [Legacy Archive Attribute Coercion](https://dcm4chee-arc-cs.readthedocs.io/en/latest/networking/config/archiveAttributeCoercion.html) can be used for every DIMSE transaction / Role.**

Applicable coercions for each DIMSE transaction / Role is explained in detail in following links.

- [[Coerce incoming C-STORE requests on receive of studies to archive]]
- [[Coerce outgoing C-STORE requests on sending studies from archive]]
- [[Coerce incoming (MWL) C-FIND requests to archive]]
- [[Coerce outgoing (MWL) C-FIND responses sent from archive]]
- [[Coerce incoming (MWL) C-FIND responses to archive and outgoing (MWL) C-FIND requests from archive]]
- [[Coerce incoming MPPS N-CREATE requests to archive]]