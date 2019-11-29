**MOODS**
- US 01.01.01 (Completed)
  - Requirements
    - I want to add a mood event [Date, Time, Emotional state (Required), reason(optional) and social situation (optional)] to give detail and context for each mood

  - Low Risk
  - SP - 0

- US 01.02.01 (Completed)
  - Requirements
    - I want to have consistent usage of emoticons and colour to represent emotional state as it is easy and understandable to express to users

  - Low Risk
  - SP - 10

- US 01.03.01 (Completed)
  - Requirements
    - I want a detailed view of a specific mood event so that anyone can understand the reason for me being in that mood by reading the description.

  - Low Risk
  - SP - 5

- US 01.04.01 (Completed)
  - Requirements
    - I want to edit a specific mood event so that it is easy to change any mood specific details of an event.

  - Low Risk
  - SP - 10

- US 01.05.01 (Completed)
  - Requirements
    - I want to delete a specific mood event which I feel unnecessary.

  - Low Risk
  - SP - 0
    
**OTHER MOOD DETAILS**
- US 02.01.01 (Completed)
  - Requirements
    - I want to have a brief explanation of a mood event so that anyone can understand the summary of a mood event by going over the description.
    - Max 20 characters or 3 words

  - Low Risk
  - SP - 10

- US 02.02.01 (Completed)
  - Requirements
    - I want to add photos to a mood event so that I can have a visual representation of my event.

    - High Risk
  - SP - 50

- US 02.03.01 (Completed)
  - Requirements
    - I want to make social situation be one of:
      - Alone
      - with one other person
      - with 2 or more people
      - with a crowd

  - Low Risk
  - SP - 10
    
    
**PROFILE**
- US 03.01.01 (Complete)
  - Requirements
    - I want to have a user specific profile page so that anyone can visit my profile and view my latest mood events.
    - I want to have a unique nickname so it’s distinguishable from other users

  - Low Risk
  - SP - 20

**MOOD HISTORY**
- US 04.01.01 (Complete)
  - Requirements
    - List of mood history so I can easily find past moods
    - Sort by date and time to increase the ease of finding a specific mood
    - Most recent on top so it’s initially sorted in a logical manner

  - Medium Risk
  - SP - 50

- US 04.02.01 (Complete)
  - Requirements
    - I want to filter mood history for a certain emotional state to easily view a desired type of mood

  - Medium Risk
  - SP - 50
    

**MOOD FOLLOWING & SHARING**
- US 05.01.01 (Complete)
  - Requirements
    - I want to send a follow request to another user so that I can make a social interaction with friends and people I know and know about their moods.

  - High Risk
  - SP - 80

- US 05.02.01 (Complete)
  - Requirements
    - I want to accept a follow request from another user to allow them to see my moods

  - High Risk
  - SP - 80

- US 05.03.01 (Complete)
  - Requirements
    - I want to have a list of following users’ most recent mood events to see how my followed users are feeling
    - Sorted by date and time
    - Most recent on top

  - High Risk
  - SP - 80

**GEOLOCATION & MAPS**
- US 06.01.01 (Complete)
  - Requirements
    - I want to have the option to pin current location to a mood event so that anyone can view where my most recent mood event occurred

  - High Risk
  - SP - 100

- US 06.02.01 (Partially Complete)
  - Requirements
    - I want to have a map of mood events (showing emotional state) from the users mood history list to see locations and trends if a user’s moods
Only show on map if it has a location

  - High Risk
  - SP - 100

- US 06.03.01 (Partially Complete)
  - Requirements
    - I want to have a map of most recent mood events from the following list to see where and what my followed list is feeling
    - Shows the username and emotional states
    - Only show on map if it has a location

  - High Risk
  - SP - 100

### User Stories Done for Halfway
* 01.01.01
* 01.02.01
* 01.03.01
* 01.04.01
* 02.02.01
* 03.01.01
* 04.01.01

**NOTES:**
- Custom logo in the login screen
- MoodView picture has a default background
- Setting button in MoodView top right? or under picture to the left?
- Optional mass delete
- Sidebar opens to a map with locations of moods
- Add tag to each mood to ownership so friends can't edit your mood
- Fragment in friends list and user profile of their moods
- Careful of memory wipe per change of intent
- Search fragment only searches users
- User Profile
- Needs a drop down filter mood button

**Naming Convention:**
- Class    ActivityName
- XML        content_name/activity_name
- id        visualtype_parentname_uniquename
