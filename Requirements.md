## Functional Requirements

- FR1) The event registration system shall allow users to register for events.
- FR2) The event registration system shall allow users to unregister from events.
- FR3) The event registration system shall allow prospective users to create an account.
    - FR3.1) The event registration system shall allow users to create an account by providing their name, email address, and a password.
    - FR3.2) The event registration system shall require passwords to contain at least one letter, at least one digit, and at least one special character.
    - FR3.3) The event registration application shall record the date of registration for all new users.
- FR4) The event registration system shall allow users to schedule events.
    - FR4.1) The event registration system shall allow users to schedule an in-person event by specifying a name, an optional description, a date, a start time, an optional end time, a location, and an optional registration limit.
    -  FR4.2) The event registration system shall allow users to schedule an online event by specifying a name, an optional description, a date, a start time, an optional end time, a URL, and an optional registration limit.
- FR6) The event registration system shall allow users to view events.
	- FR6.1) The event registration system shall allow users to view the complete list of events. For each event, the name, date, registration limit, and current number of registrants shall be displayed.
	- FR6.2) The event registration system shall allow users to filter the list of events by name.
	- FR6.3) The event registration system shall allow users to filter the list of events by date.
	- FR6.4) The event registration system shall allow users to view the full details for one event.

## Non-Functional Requirements

- NFR1) The event registration system shall load the event list page within three seconds, 95% of the time.
- NFR2) The event registration system shall encrypt users' passwords to prevent unauthorized access to the password.
- NFR3) The event registration system shall be compatible with Chrome version 121 and up, Firefox version 115 and up, Edge version 120 and up, and Safari version 17 and up.
- NFR4) The event registration system shall be capable of supporting at least 1,000 concurrent users.
- NFR5) ~The event registration system shall be easy to use~ (vague, not measurable). Instead, use one or more of the following:
    - The event registration system shall allow users to register for an event in no more than five clicks.
    - The event registration system shall be sufficiently user-friendly that 95% of first-time users successfully create an account within five minutes.
    - etc.
