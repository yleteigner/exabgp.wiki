This fork brings initial implementation of BGP Link State to exabgp. Not all TLVs are yet supported, neither is decoding at this point, but you should be able to bring up a BGP session and send the most common BGP LS TLVs to the neighbor.

To enable the Link State family, use the below neighbor configuration:
```
    family {
        traffic_engineering ls_unicast;
    }
```

Then the messages sent to exabgp need to be prefixed by `announce ls_unicast`, followed by any of the following attributes:

| attribute | value |
|-----------|-------|
| local_node | IPv4 |
| remote_node | IPv4 |
| link_local_identifier | Integer |
| link_remote_identifier | Integer | 
| ipv4_interface_address | Integer |
| ipv4_neighbor_address | Integer |

`local_node` is used for both Link and Node NRLI, whereas the other attributes are used exclusively for Link NRLI.

Then, if you are advertising a Node NRLI, you can add a Link State attribute which can comprise any of the following TLVs:

| TLV Code Point | Name                         | Prefix   | Value | Reference                                        |
|----------------|------------------------------|----------|-------|---------------------------------------------------------|
|1026            |Node Name                     | nn       | String | [RFC7752 3.3.1.3](http://www.iana.org/go/rfc7752#section-3.3.1.3) |
|1027            |ISIS Area Identifier          | iai      | String | [RFC7752 3.3.1.2](http://www.iana.org/go/rfc7752#section-3.3.1.2) |
|1028            |IPv4 Local Node Router-ID     | lridv4   | IPv4 | [RFC5305 4.3](http://www.iana.org/go/rfc5305#section-4.3) |

Or, if you are sending a Link NRLI, you can use any of the following attributes:

| TLV Code Point | Name                         | Prefix   | Value | Reference                                        |
|----------------|------------------------------|----------|-------|---------------------------------------------------------|
|1028            |IPv4 Local Node Router-ID     | lridv4   | IPv4 | [RFC5305 4.3](http://www.iana.org/go/rfc5305#section-4.3) |
|1089            |Maximum link bandwidth        | mlb      | Integer | [RFC5305 3.4](http://www.iana.org/go/rfc5305#section-3.4) |
|1090            |Max. reservable link bandwidth| mrlb     | Integer | [RFC5305 3.5](http://www.iana.org/go/rfc5305#section-3.5) |
|1091            |Unreserved bandwidth          | ub       | 8 colon separated Integer | [RFC5305 3.6](http://www.iana.org/go/rfc5305#section-3.6) |
|1092            |TE default metric             | tem      | Integer | [RFC5305 3.7](http://www.iana.org/go/rfc5305#section-3.7) |
|1095            |IGP Metric                    | im       | Integer | [RFC7752 3.3.2.4](http://www.iana.org/go/rfc7752#section-3.3.2.4) |
|1096            |SRLG                          | srlg     | Integer | [RFC7752 3.3.2.5](http://www.iana.org/go/rfc7752#section-3.3.2.5) |


In summary, this is how you would advertise a Node NRLI:<br/>
```announce ls_unicast local_node 11.0.0.101 next-hop 192.168.201.1 origin igp as-path [ ] local-preference 100 link-state [ nn:PE1.00 iai:470001 lridv4:11.0.0.101 ]```

And to advertise a Link NRLI:<br/>
```announce ls_unicast local_node 11.0.0.108 remote_node 11.0.0.104 link_local_identifier 10 link_remote_identifier 11 ipv4_interface_address 11.104.107.2 ipv4_neighbor_address 11.104.107.1 next-hop 192.168.201.1 origin igp as-path [ ] local-preference 100 link-state [ mlb:10000000000 mrlb:10000000000 ub:10000000000:10000000000:10000000000:10000000000:10000000000:10000000000:10000000000:10000000000 tem:10 im:10 srlg:407 ]```

