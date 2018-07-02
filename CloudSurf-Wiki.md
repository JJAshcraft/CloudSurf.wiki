
# Components

## Create Map Component
- [ ] Create base U.S. Map component 
	State: List of Dropzones
	Display a map with icons for dropzones
	Toggle to display events instead of dropzones -enhancement

## Dropzone Icon
- [ ] Create dropzone icon for Google Map
	SVG
	
## Create Dropzone Profile Component
- [ ] Create dropzone profile components, based on places api json file.
- [ ] Add additional fields to data, based on input values below.
	State: Dropzone data from Places API
	{ name: '', 
          address: '',
          lat: '',
          long: '',
          website: '',
          phone: '',
          googlePlacesId: '',
          photoURL: ''
         }



## Create Sub Component List of Users
- [ ] Separate list (List of Wingsuiters) from /users/ on firebase


## Create User Profile Component
- [ ]  User (color option for fun flyer or coach), badge or rating system
	State: Coming from Facebook Auth, Form
	Avator
	Name
	Email
	Home Dropzone
	Phone number(optional)
	
	Type of Suit - Beginner, intermediate, advanced made from radio buttons
	Preferred flying style - (Acrobatics, Performance, Flocking, XRW) - checkboxes
	Coach - Boolean 


## Events
	Keep events within the app for user retention
	Calendar and have events mapped to dates

	### Event Model
		Name
		Date
		Description
		Organizer
		Coaches Involved
		Cost
		Dropzone Location
		Number of People 

## Chat Features 
	Grab some open source solution first or maybe roll our own
	Facebook login, potentially use Facebook chat
		Ability to add friends 

## NewUser
	State: keep track of form fields, submit handlers provided by User
	Relevant fields


## Event Profile
-[ ] Create Events Profile Component: 
Create as Class, so we can add state later if needed.
Optional State: List of events from Firebase
	Calendar Object
	Name
	Description
	Date
	Location
	Cost
	Organizer
	Max number of flyers -enhancement
	


## Create Styled Components
Style components with the following basic guide
### Type Guide
Main Headings: font-family: 'Roboto', sans-serif;
Bodys: font-family: 'Markazi Text', serif;


### Font Sizing 
Html base font size: 62.5%
Golden ratio rems:


### Color Palette: For black, use #262626 
Primary Color:
Secondary Color:

### Full Palette:

Margin/Padding/LineSpacing

