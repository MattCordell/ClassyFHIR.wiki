Initial development involved defining 8 "buckets"
A little effort at disjointness is made, but not verified.

|"Bucket"|ECL definition|
|---|---|
|Inflammatory (NEC)|<<128139000 MINUS (<< 118238000 OR << 106048009 OR << 40733004 OR << 74732009 OR <<118940003 OR << 106063007 OR << 399981008 )|
|Urogenital (excluding infection)|<<118238000 MINUS (<<40733004)          |
|All Respiratory problems (including infections)|<<106048009|
|Infectious disease (NEC)|<<40733004 MINUS ( << 106048009 OR << 74732009 OR <<118940003  OR << 106063007 OR << 399981008 OR << 106028002)|
|Mental illness|<<74732009 MINUS (<<118940003)|
|Neurological disorder|<<118940003|
|Cardiovascular problems (excluding Neoplasms)|<<106063007 MINUS (<<399981008)|
|Neoplasms and hamartomas|<<399981008|
|Orthopedic problems (NEC)|<<106028002 MINUS ( << 128139000 OR << 118238000 OR << 106048009 OR << 40733004 OR << 74732009 OR <<118940003 OR << 106063007 OR << 399981008 )|

IDs used named below (and align closely with the "buckets"). The ECL really just separates the contents of each bucket.
* 128139000| Inflammatory disorder |
* 118238000| Urogenital finding(finding)|
* 106048009|Respiratory finding (finding)|
* 40733004| Infectious disease(disorder)|
* 74732009| Mental disorder(disorder)|    
* 118940003| Disorder of nervous system (disorder)|
* 106063007| Cardiovascular finding(finding)|
* 399981008| Neoplasm and / or hamartoma(disorder) |
* 106028002|Musculoskeletal finding (finding)|

And arbitrary set of "problems" created
"heart murmur","oral candida", "mouth ulcer", "open femoral fracture", "acute anxiety", "hemilateral" palsy"

Analysis performed to see what buckets yielded _some_ matches. Then a score was calculated for all the synonyms of the top match on each.
This will be used to define the bucketing process.
The results are detailed below.

Generally, there was not a lot of spread in the results for the different methods. Initially, the lowest N-gram score will be used.


