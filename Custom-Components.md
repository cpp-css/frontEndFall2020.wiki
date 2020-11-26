## Components
A reusable independent, reusable pieces, and think about each piece in isolation.

ClubCard
* A short card that displays the logo of the organization, name, and categories.
* Pressing on the card would display a modal with more information about the organization.
* The modal displays the name, logo, website, description, and categories.

DateModal
* Displays the default day of the week, day, and year
* The client clicks on the date, a modal that allows the client to set the date.

EventCard
* The card displays the title, thumbnail, and categories.
* The component also includes a modal where if the client were to press on the card a modal would appear displaying more information about the particular event.

MainButton
* Due to React's Native button is insanely limited in terms of functionality and customization. We had to come up with our own button that uses TouchableOpacity. This component has a function called "debounceCheck" to prevent the client from pressing the button more than once which could cause unintended behaviors.

SubscribedCard
* This component should be usually used within the Feed's Screen.
* Displays the user a subscribed event with the title, theme, and perks.
* onPress invokes a modal for more information; allows the user to unsubscribed from the event.

TextLabel
* A custom text input that contains a label on the top left of the TextInput.
* Has the same properties as React's Native props for TextInput.

## Screens
They are still technically React components but are used similarly to a webpage. These components usually in-house components that are mentioned above.

App

Clubs

Contact

CreateEvent

Events

Feed

Home

Login

Navigation

Profile

SignUp

UserSettings