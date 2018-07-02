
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
- [x] Create a key called `dropzones` that will return in the format below:
- [ ] Create dropzone profile components, based on places api json file.
- [ ] Add additional fields to data, based on input values below.
	State: Dropzone data from Places API
```
  "dropzones" :[ {
    "id":"d1",
    "name" : "Florida Skydiving Center",
    "address": "440 S Airport Rd, Lake Wales, FL 33859, USA",
    "lat":"27.897454",
    "lng":"-81.61841452010728",
    "phone": "(813)783-9399",
    "web": "http://floridaskydiving.com/ ",
    "googlePlacesId": "ChIJ9X7mBSQP3YgRlSH1LSob9Nc",
    "photoURL": "https://maps.googleapis.com/maps/api/place/photo?maxwidth=550&photoreference=CmRaAAAAR_-TIhFTPgSD-X12VIj671pDm_URgjMDCRswBeyvyAq7Oc_AGiC9M6zWmcfx2T1FGeJdWuS1L0k3w9JzuLNF-sQJyEaZ3xGNaoVCab6ljWOJ46lxa2TRQf2XDUX8x3YSEhAw74FyWRfIH4HxQ44X2lTTGhQPzh4uBTfOY0IXzXcHiwt80T-ftw&key=AIzaSyCiLnAnf7lO4xjE_s2mVKRqPDHwK6mWeXw",
    "usersIds": ["1", "2"],
    "rating":"5"
  }, {
    "id":"d2",
    "name" : "Skydive Monterey Bay",
    "address": "3261 Imjin Road, Marina, CA 93933 ",
    "lat":"36.6818783",
    "lng":"-121.7623475",
   :
   :
```



## Create Sub Component List of Users
- [ ] Separate list (List of Wingsuiters) from /users/ on firebase
- [x] Create a key called `users` that will return dummy data of users in this format:
```
"users" : [ {
    "id":"1",
    "email" : "marisolbowers@zenthall.com",
    "flyingStyle" : [ "acro", "perf", "flock", "xrw" ],
    "homeDropZone" : "Oregon",
    "isCoach" : 0,
    "name" : "Marisol Bowers",
    "phoneNumber" : "+1 (934) 409-2480",
    "state" : "Mississippi",
    "suitType" : 1
  }, {
    "id":"2",
    "email" : "wilcoxnorris@zenthall.com",
    "flyingStyle" : [ "acro", "perf", "flock", "xrw" ],
    "homeDropZone" : "Maryland",
  :
  :
```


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

