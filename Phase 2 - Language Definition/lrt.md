# Language Resource Table

Glosses marked with (*) are ours.

## Etypes and controlled values

| Concept ID | Term | Alignment (LTLO; external) | Gloss |
| --- | --- | --- | --- |
| UKC-45708 | Place | `ltlo:openstreetmap_place` (closest); `schema:Place` | a point located with respect to surface features of some region |
| UKC-45514 | Position | —; `schema:GeoCoordinates` | the particular portion of space occupied by something |
| UKC-43985 | EducationalFacility | under `ltlo:education`; `schema:EducationalOrganization` | an institution dedicated to education |
| UKC-45672 | Stop | under `ltlo:transport`; `gtfs:Stop` | a spot where something halts or pauses |
| UKC-45118 | BusStop | `ltlo:bus_stop`; `schema:BusStop` | a place on a bus route where buses stop to discharge and take on passengers |
| UKC-21898 | TrainStation | under `ltlo:transport` (through Stop); `schema:TrainStation` | terminal where trains load or unload passengers or goods |
| UKC-45485 | Route | `ltlo:route`; `gtfs:Route` | an established line of travel or access |
| `gtfs:Trip` | Trip | —; `gtfs:Trip` | A single scheduled run of a vehicle along a route. (*) |
| `gtfs:StopTime` | StopTime | —; `gtfs:StopTime` | The scheduled passage of a trip at a stop, with its arrival and departure time. (*) |
| UKC-34212 | ServiceCalendar | —; `gtfs:Service` | a schedule listing events and the times at which they will take place |
| `gtfs:Agency` | Agency | —; `gtfs:Agency` | The organisation that operates a public transport service. (*) |
| UKC-45009 | AdministrativeArea | under `ltlo:places`; `schema:AdministrativeArea` | a district defined for administrative purposes |
| TEF26-01 | WalkingConnection | — | A pedestrian connection between an educational facility and a public transport stop, described by the walking distance in metres along the street network. (*) |
| TEF26-02 | EducationLevel | — | A stage of the education system to which an educational facility belongs. (*) |
| UKC-44659 | kindergarten | `ltlo:kindergarten`; `schema:Preschool` | a preschool where children below the age of basic education play and learn |
| UKC-44664 | primary | —; `schema:ElementarySchool` | a school for children where they receive the first stage of basic education |
| UKC-44643 | lowerSecondary | —; `schema:MiddleSchool` | a secondary school where students learn about complex math, history, geography, physical science and other subject |
| UKC-44642 | upperSecondary | —; `schema:HighSchool` | a secondary school where students can chose their field of study (area of interest) like science, humanities or commerce |
| TEF26-03 | vocational | — | Vocational training provided by the Province (*formazione professionale*), at the level of upper secondary school. (*) |
| UKC-44043 | university | `ltlo:university`; `schema:CollegeOrUniversity` | an educational institution of higher education and research which grants academic degrees in a variety of subjects and provides both undergraduate education and postgraduate education |

## Object properties

| Concept ID | Term | Alignment | Gloss |
| --- | --- | --- | --- |
| `gtfs:route` | has_route | `gtfs:route` | Links a trip to the route it belongs to. (*) |
| UKC-101797 | has_serviceCalendar | `gtfs:service` | travel a route regularly |
| `gtfs:trip` | has_trip | `gtfs:trip` | Links a stop time to its trip. (*) |
| `gtfs:stop` | has_stop | `gtfs:stop` | Links a stop time, or a walking connection, to the stop it refers to. (*) |
| UKC-104688 | has_agency | `gtfs:agency` | direct or control; projects, businesses, etc. |
| TEF26-04 | has_servedStop | — | Links a route to a stop where at least one of its trips stops. (*) |
| `schema:geo` | has_position | `schema:geo` (LTLO) | Links a place to its geographic position. (*) |
| UKC-85982 | has_administrativeArea | `schema:containedInPlace` | situated in a particular spot or position |
| `schema:containedInPlace` | has_parentArea | `schema:containedInPlace` | Links an administrative district to its parent municipality. (*) |
| TEF26-05 | has_walkingConnection | — | Links an educational facility to a walking connection that starts from it. (*) |
| TEF26-06 | has_educationLevel | — | Links an educational facility to its level of education. (*) |
| `gtfs:routeType` | has_routeType | `gtfs:routeType` | Links a route to its transport mode. (*) |
| `gtfs:wheelchairAccessible` | has_wheelchairAccessibility | `gtfs:wheelchairAccessible` (defined for stops; extended to trips) | Links a stop or a trip to its wheelchair accessibility. (*) |

## Data properties

| Concept ID | Term | Alignment | Gloss |
| --- | --- | --- | --- |
| UKC-38423 | has_identifier | `schema:identifier` | a symbol that establishes the identity of the one bearing it |
| UKC-2 | has_name | `ltlo:name`; `schema:name` | a language unit by which a person or thing is known |
| UKC-45004 | has_address | `schema:address` | the place where a person or organization can be found or communicated with |
| UKC-45423 | has_latitude | part of `ltlo:coordinates`; `schema:latitude` | the angular distance between an imaginary line around a heavenly body parallel to its equator and the equator itself |
| UKC-45429 | has_longitude | part of `ltlo:coordinates`; `schema:longitude` | the angular distance between a point on any meridian and the prime meridian at Greenwich |
| UKC-31362 | has_schoolType | — | a subdivision of a particular kind of thing |
| TEF26-07 | has_unitType | — | The type of a university structure: department or university centre. (*) |
| `gtfs:code` | has_stopCode | `gtfs:code` | The short code that identifies a stop to passengers. (*) |
| `gtfs:shortName` | has_shortName | `gtfs:shortName` | The short public name of a route, e.g. its number or train category. (*) |
| `gtfs:longName` | has_longName | `gtfs:longName` | The full name of a route, usually its end points. (*) |
| `gtfs:headsign` | has_headsign | `gtfs:headsign` | The destination shown to passengers on the vehicle of a trip. (*) |
| UKC-45756 | has_direction | `gtfs:direction` | a line leading to a place or point |
| UKC-44849 | has_stopSequence | `gtfs:stopSequence` | serial arrangement in which things follow in logical order or a recurrent pattern |
| UKC-73119 | has_arrivalTime | `gtfs:arrivalTime` | the time at which a public conveyance is scheduled to arrive at a given destination |
| UKC-73120 | has_departureTime | `gtfs:departureTime` | the time at which a public conveyance is scheduled to depart from a given point of origin |
| UKC-73032 | has_monday | `gtfs:monday` | the second day of the week; the first working day |
| UKC-73033 | has_tuesday | `gtfs:tuesday` | the third day of the week; the second working day |
| UKC-73034 | has_wednesday | `gtfs:wednesday` | the fourth day of the week; the third working day |
| UKC-73035 | has_thursday | `gtfs:thursday` | the fifth day of the week; the fourth working day |
| UKC-73036 | has_friday | `gtfs:friday` | the sixth day of the week; the fifth working day |
| UKC-73037 | has_saturday | `gtfs:saturday` | the seventh and last day of the week; observed as the Sabbath by Jews and some Christians |
| UKC-73031 | has_sunday | `gtfs:sunday` | first day of the week; observed as a day of rest and worship by most Christians |
| `schema:startDate` | has_startDate | `schema:startDate` | The first day on which a service calendar is valid. (*) |
| `schema:endDate` | has_endDate | `schema:endDate` | The last day on which a service calendar is valid. (*) |
| TEF26-08 | has_walkingDistance | — | The length, in metres, of the shortest walking path of a walking connection. (*) |
| TEF26-09 | has_istatCode | under `schema:identifier` | The six-digit ISTAT code of the municipality in which an area lies. (*) |
