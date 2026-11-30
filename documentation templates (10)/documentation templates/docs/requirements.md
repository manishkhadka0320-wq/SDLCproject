**Requirements**

User Needs

**User Stories**
US1: As a Bristol citizen, I need to have access to a map with information about public parks and be able to look up parks based on their postcode and/or names.

US2: As a parent, I need to be able to filter public parks by family-friendly facilities (playground, toilets, and cafes), so that I can organize a comfortable walk with my children.

US3: As a dog owner, I need to be able to filter parks that are friendly to dogs and have places for walks, so that I do not have to check the council by-laws separately.

US4: As a maintainer of the system, I need to be able to monitor the health of APIs and user submitted issues.

**Actors**
Resident / Citizen (Primary Actor): All generic users or visitors who search green space sites in the city of Bristol.

Parent (Primary Actor): A special user group that focuses on finding family oriented park infrastructure (playground, changing rooms, toilet facilities).

Dog Owner (Primary Actor): A special user group that filters parks where dog is allowed to walk and enjoy itself.

Maintainer (Primary Actor): The developer or council official who monitors the availability of the application, checks the API sync logs and sorts out the problem related to facility.

OpenData Bristol Platform (Secondary/External Actor): External Municipal API service which provides Parks and Green Spaces data set.

**Use Cases**
| **UC1** | **Search & View Park Details** |
| **Description** | Allows a user to locate parks via map browsing, GPS, or keyword search and inspect a park's facilities. Derived from US1. |
| **Actors** | Resident / Citizen, Parent, Dog Owner, OpenData Bristol Platform |
| **Assumptions** | **Pre-condition:** The web application is loaded, and park GeoJSON data has been fetched from the OpenData Bristol API (or fallback cache).
                    **Post-condition:** The user views accurate facility details and routing options for a selected park. |
| **Steps** | 1. User opens the Bristol Green Spaces Finder web app.
              2. System renders the interactive map centered on Bristol with park markers
              3. User pans/zooms the map, clicks "Near Me" (GPS), or enters a park name/postcode into the search bar.
              4. User clicks on a specific park marker or boundary polygon.<br>5. System opens the Park Detail Card displaying the park name, site type, available amenities, and a link for external directions. |
| **Variations** | User denies browser GPS permission: System displays a brief prompt advising manual search by postcode and keeps the map centered on Bristol city center. |
| **Non-functional** | Map markers must render within 3 seconds on a 4G connection; UI must adapt cleanly to mobile screens (320px width and wider). |
| **Issues** | None. |

---

| **UC2** | **Filter Parks by Amenities** |

| **Description** | Enables users to narrow down visible parks on the map based on specific required facilities. Derived from US2 and US3. |
| **Actors** | Parent, Dog Owner, Resident / Citizen |
| **Assumptions** | **Pre-condition:** Park dataset with facility attributes is loaded in the client state.
                    **Post-condition:** Only parks matching all selected filter criteria remain highlighted on the map. |
| **Steps** | 1. User opens the Amenity Filter Bar.
              2. User selects one or more facility toggles (e.g., *Playground*, *Public Toilets*, *Dog-Friendly*, *Wheelchair Accessible*).
              3. System filters the active dataset in real time and hides non-matching park markers.<br>4. User selects one of the remaining filtered parks to inspect its details. |
| **Variations** | Zero parks match the selected combination: System displays a "No parks match all selected filters" message with a quick "Reset Filters" button. |
| **Non-functional** | Filter updates must execute client-side in under 200ms without requiring a full page reload. |
| **Issues** | Need to confirm whether Bristol's dataset explicitly tags "dog-friendly" or if it must be inferred from park bylaws/site types. |

---

| **UC3** | **Report Facility Issue or Data Error** |

| **Description** | Allows visitors to flag broken park equipment or outdated facility listings directly from a park's detail card. Derived from US4. |
| **Actors** | Resident / Citizen, Parent, Dog Owner, Maintainer |
| **Assumptions** | **Pre-condition:** User has opened a specific Park Detail Card.
                    **Post-condition:** An issue report is logged and queued for review by the Maintainer. |
| **Steps** | 1. User clicks the "Report an Issue" button inside a Park Detail Card.
              2. System opens a lightweight feedback modal pre-filled with the selected park's ID and name.
              3. User selects an issue category (e.g., *Closed Facility*, *Incorrect Amenity Info*, *Damaged Equipment*) and adds an optional short note.
              4. User submits the form.<br>5. System validates the input, logs the report for the Maintainer, and displays a confirmation message. |
| **Variations** | User submits an empty form without selecting a category: System highlights the required category field and prevents submission. |
| **Non-functional** | Form submission must include basic rate-limiting/spam protection without requiring user account creation. |
| **Issues** | Decide whether issue reports route via email notification to the Maintainer or store in a lightweight database table. |

---

| **UC4** | **Sync & Monitor Open Data Feed** |
| :--- | :--- |
| **Description** | Automated ingestion of park data from Bristol Open Data and system health monitoring by the Maintainer. Derived from US4. |
| **Actors** | Maintainer, OpenData Bristol Platform |
| **Assumptions** | **Pre-condition:** Valid API endpoint URL from OpenData Bristol.
                    **Post-condition:** Application serves up-to-date park boundaries and attributes. |
| **Steps** | 1. System requests the latest GeoJSON/JSON payload from the OpenData Bristol *Parks and Green Spaces* API. 
              2. System validates the schema and updates the active map layer
              3. Maintainer periodically checks the system health status and reviews incoming user issue reports from UC3. |
| **Variations** | OpenData Bristol API times out or returns an HTTP 500 error: System automatically falls back to the last known valid cached GeoJSON file and logs an alert for the Maintainer. |
| **Non-functional** | System must maintain 99.5% availability even during upstream council API outages. |
| **Issues** | Confirm API rate limits on the OpenData Bristol ArcGIS endpoint. |


**UseCase Diagram**
<img width="896" height="1094" alt="use case diagram" src="https://github.com/user-attachments/assets/1b82240e-b7e0-4118-99c8-17aeec502987" />

## Software Requirements Specification

### Functional Requirements
* **FR1:** The system shall render an interactive map centered on Bristol displaying pins or boundary polygons for all public parks retrieved from the dataset. *(Derived from UC1)*
* **FR2:** The system shall provide a "Near Me" button that requests browser GPS permissions and centers the map on the user's live coordinates, falling back to a manual postcode prompt if denied. *(Derived from UC1)*
* **FR3:** The system shall allow users to search for parks by name or Bristol postcode via a search bar with real-time autocomplete suggestions. *(Derived from UC1)*
* **FR4:** The system shall open a Park Detail Card when a user selects a park, displaying the park's name, site type, available amenities, and a direct link for external directions. *(Derived from UC1)*
* **FR5:** The system shall provide an Amenity Filter Bar allowing users to toggle multiple facility filters simultaneously (e.g., *Playground*, *Public Toilets*, *Dog-Friendly*, *Wheelchair Accessible*) and dynamically hide non-matching parks. *(Derived from UC2)*
* **FR6:** The system shall display a "No parks match all selected filters" message along with a one-click "Reset Filters" button whenever an active filter combination returns zero results. *(Derived from UC2)*
* **FR7:** The system shall include a "Report an Issue" button on every Park Detail Card that opens a validation-checked feedback modal allowing users to flag broken equipment or incorrect facility data. *(Derived from UC3)*
* **FR8:** The system shall automatically fetch, validate, and parse GeoJSON/JSON data from the OpenData Bristol *Parks and Green Spaces* API endpoint, falling back to a cached dataset if the external API fails. *(Derived from UC4)*

### Non-Functional Requirements
* **NFR1 (Performance / Time Behaviour):** The initial map view and park markers shall load within 3 seconds on a standard 4G mobile connection, and client-side amenity filtering shall execute in under 200ms without a page reload. *(Derived from UC1, UC2)*
* **NFR2 (Usability & Portability):** The user interface shall adapt cleanly to mobile screens (minimum width 320px) with touch-friendly controls usable one-handed outdoors. *(Derived from UC1, UC2)*
* **NFR3 (Reliability / Availability):** The application shall maintain 99.5% availability by automatically serving the last known valid cached GeoJSON file if the OpenData Bristol API times out or returns an HTTP 500 error. *(Derived from UC4)*
* **NFR4 (Security & Privacy):** The system shall process user GPS coordinates strictly client-side in the browser without storing personal tracking logs, and shall apply basic rate-limiting/spam protection on the issue reporting form without requiring user accounts. *(Derived from UC1, UC3)*
