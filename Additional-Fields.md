If passive dns software developers require new extension, the registration of additional field is done on this page (fetch, modify and pull). The additional fields requested will be reviewed before being merged.

The registration process follows the recommendations from [RFC6648](tools.ietf.org/search/rfc6648) regarding extension registration.

Additional Field name  | Description | Requester
-----------------------|-------------|----------
sensor_id | This field returns the sensor information where the record was seen. The sensor_id is an opaque byte string as defined by <xref target="RFC5001"> RFC 5001 in section 2.3</xref>.  | CERT.at
zone_time_first | This field returns the first time that the unique tuple (rrname, rrtype, rdata) record has been seen via zone file import. The date is expressed in seconds (decimal ascii) since 1st of January 1970 (unix timestamp). The time zone MUST be UTC. | DNSDB
zone_time_last | This field returns the last time that the unique tuple (rrname, rrtype, rdata) record has been seen via zone file import. The date is expressed in seconds (decimal ascii) since 1st of January 1970 (unix timestamp). The time zone MUST be UTC. | DNSDB