## Functional Requirements

1. The event registration system shall allow users to register for events.
2. The event registration system shall allow users to unregister from events.
3. The event registration system shall allow prospective users to create an account.
	3.1. The event registration system shall allow users to create an account by providing their name, email address, and a password.
	3.2. The event registration system shall require passwords to contain at least one letter, at least one digit, and at least one special character.
4. The event registration system shall allow users to create events.
	4.1. The event registration system shall allow users to create events by specifying a name, description, date, start time, an optional end time, a location, and an optional registration limit.
5. The event registration system shall allow users to delete an event they have created.
6. The event registration system shall allow users to view events.
	6.1. The event registration system shall allow users to view the complete list of events. For each event, the name, date, registration limit, and current number of registrants shall be displayed.
	6.2. The event registration system shall allow users to filter the list of events by name.
	6.3. The event registration system shall allow users to filter the list of events by date.
	6.4. The event registration system shall allow users to view the full details for one event.

## Non-Functional Requirement

NFR1) The event registration system shall load the event list page within three seconds, 95% of the time.
NFR2) The event registration system shall keep passwords secure by hashing and salting.
NFR3) The event registration system shall be compatible with Chrome version __, Firefox version __, Safari ___, [...]
NFR4) The event registration system shall be capable of supporting at least 1,000 concurrent users.

NFR5) !!! The event registration system shall be easy to use. !!!
NFR5) The event registration system shall allow users to register for an event in no more than five clicks.
NFR5) The event registration system shall be sufficiently user-friendly that 95% of first-time users successfully create an account within five minutes.
