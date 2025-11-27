This page delivers the user acceptance test criteria for the three main web features that have been implemented so far in the project. The criteria specifies the test steps that need to be followed as part of the User Acceptance Tests (UATs) and forms the basis for the implementation of manual as well as automated UATs. The objective of UAT is to ensure full feature implementation, simulating user workflows and verifying both functionality and correct output. 

### 1. Student Event Experience
- Navigate to the student event browsing page/dashboard.
- Apply a filter by date and verify that only events on or after the selected date show.
- Apply a filter by category and verify that only events of that category show.
- Apply a sorting of the events using Sort By filter and verify that the events are sorted based on the type.
- Clear all filters and verify all events show.
- Select an event from the list and open its details page.
- Verify the event details (title, description, date, location, ticket availability) display correctly.
- Click “Save to Calendar” and check the event is added to the personal calendar.
- Click on “Claim Ticket” for a free/paid event.
- Confirm a digital ticket with a unique QR code is displayed under 'Tickets".
- Verify the ticket can be saved or downloaded.

### 2. Organizer Event Management

- Log in as an organizer.
- Navigate to the “Create Event” page.
- Enter all required event details:
  - Title
  - Description
  - Date and time
  - Location
  - Ticket Type
  - Category
- Click “Submit” and confirm the event creation success message.
- Navigate to organizer dashboard and verify the new event appears in the list.
- Open the event analytics dashboard.
- Check statistics for tickets issued, attendance, and remaining capacity are displayed and accurate.
- Export the attendee list and confirm the CSV file downloads and contains correct data.
- Use the integrated QR scanner to scan a ticket QR code and confirm it validates the ticket successfully.

### 3. Administrator Dashboard & Moderation

- Log in as an administrator.
- Navigate to the user management page.
- Select a pending organizer account.
- Approve the organizer account and confirm the status changes.
- Navigate to the event moderation page.
- Review event listings and approve or reject events.
- Verify rejected events are not visible on the student interface.
- Open the platform-wide analytics dashboard.
- Verify overall statistics: total events, tickets issued, participation trends.
- Navigate to the organization management page.
- Add a new organization with required fields (name, description, contact email).
- Assign roles to users within organizations.
- Confirm all changes save successfully and show correctly in the system.

### 4. Additional Feature(s)

- Log in as an Organizer.
- Navigate to the "Create Event" page.
- Scroll down to the "Generate Event Image with AI" user box
- Enter text to describe the image you want the GenAI to generate
- The image will be generated and shown in the user box
- Click "Use Generated Image" button to upload it to imagebb storage 
- finish other details for the event and click "create event"
- the image is now shown with the corresponding event.