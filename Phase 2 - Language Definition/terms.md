# Terms

## Entity types

| Initial label | Final term | Action |
| --- | --- | --- |
| Train Stop | TrainStation | renamed |
| Walking Distance | WalkingConnection | renamed |
| Area | AdministrativeArea | renamed; covers municipalities, districts and the logical external area |

## Controlled values

| Class | Origin | Individuals used |
| --- | --- | --- |
| `tef:EducationLevel` | new, TEF26-02 | kindergarten, primary, lowerSecondary, upperSecondary, vocational, university |
| `gtfs:RouteType` | reused | `gtfs:Bus` (GTFS type 3 and NeTEx bus), `gtfs:Rail` (GTFS type 2 and NeTEx rail) |
| `gtfs:WheelchairBoardingStatus` | reused | `gtfs:WheelchairAccessible`, `gtfs:NotWheelchairAccessible` |

## Object properties

Labels in parentheses were data properties in the Purpose Definition.

| Initial label | Final term | Action |
| --- | --- | --- |
| of route; runs on; of trip; operated by; serves stop; has position; has walking distance | has_route; has_serviceCalendar; has_trip; has_agency; has_servedStop; has_position; has_walkingConnection | renamed |
| at stop, to stop | has_stop | merged |
| located in | has_administrativeArea | renamed |
| part of | has_parentArea | renamed; links a district to its parent municipality |
| (school level) | has_educationLevel | data property turned into a link to EducationLevel |
| (route type) | has_routeType | data property turned into a link to `gtfs:RouteType` |
| (wheelchair boarding, wheelchair accessible) | has_wheelchairAccessibility | data properties turned into a link to `gtfs:WheelchairBoardingStatus` |

## Data properties

| Initial label | Final term | Action |
| --- | --- | --- |
| Facility ID, Stop ID, Route ID, Trip ID, Service ID, Agency ID, Area ID | has_identifier | one term for every etype |
| Trip ID and stop sequence (StopTime) | has_identifier, has_stopSequence | split |
| weekday flags | has_monday ... has_sunday | split into seven terms |
| name (of Area) | has_name | now an attribute of AdministrativeArea |
| school level, route type, wheelchair boarding, wheelchair accessible | — | became object properties |
| measurement unit | — | removed; the unit is in the gloss of has_walkingDistance |
| unit type | has_unitType (EducationalFacility) | retained for D4 |
| address (of Place) | has_address (EducationalFacility) | moved; no transport feed gives the address of a stop |
