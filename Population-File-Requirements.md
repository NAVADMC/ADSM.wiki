Plain text comma-delimited (*.csv) population files intended for import by ADSM must have a header row with the following field names:

Field name	Data type	Description
Productiontype	Text	Name of production type
Unitsize or herdsize	Integer	Number of animals in the unit
Lat	Real (floating point) number	Latitude of the unit, between -90 and 90 inclusive.
Lon	Real (floating point) number	Longitude of the unit, between -180 and 180 inclusive.
Status	Text or integer	Disease transition state at the beginning of the simulation, from valid status codes provide below.
Daysinstate	Number	Optional, null or -1 indicate no days
Daysleftinstate	number	Optional, null or -1 indicate no days

Codes used for disease transition states. 
Transition state	Single character code	Numeric code
Susceptible	S	0
Latent	L	1
Subclinical	B	2
Clinical	C	3
Naturally Immune	N	4
Vaccine Immune	V	5
Destroyed	D	6

Comma-delimited population files intended for import by ADSM may contain other fields, such as a Herd ID. Fields with names that do not correspond to one of those listed above will be concatenated in the order provided and loaded into the “User Notes” field. This field cannot be filtered.
