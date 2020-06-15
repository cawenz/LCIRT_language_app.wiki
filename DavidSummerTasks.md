## *Boilerplate* React Native App
There are MANY React Native starter kits out there. I found [this medium article](https://blog.bitsrc.io/react-native-starter-kits-review-for-2020-f683b3607a6e) quite helpful in laying out a number of options. Pepperoni seems like a good option because it has a focus on the structure of application code. However, I am open to any starter kit/boilerplate that you think will set us up for a successful project! 

Once you find a good starter app: 
* Clone/fork it as a branch of this Repository
* Edit/Create a ReadME for that branch so it includes anything we should know about the boilerplate. 

## Basics of the app
I don't know how much you remember about the app, but the basics are: 
1. Users make "cards" for words. That's the "top-level" data and a card can be created with just a title (i.e the word).
2. Users can then add to each card: 
* Definitions (plain text) and a card should be able to have multiple definitions (because words can be used in lots of ways) 
* Photos/gifs -- that represent the word
* Videos/gifs -- to (in particular) store and play back sign language usage of the word
* Examples (text) -- to store examples of the word used in context

3. Cards can then be tagged as a sorting mechanism. 
* So I could add my "apple" card to a **fruit** tag along with oranges, pears, peaches etc. 
* Cards can have multiple tags

Here is a very crude drawing of the data we want to store and access: 
![Data structure of app](https://github.com/cawenz/LCIRT_language_app/blob/master/DataDrawing.JPG)
### Some basics that can be sorted out based on what we want the app to be able to do: 
1. App will need to be able to access the phone's camera to take a picture or video
2. App will need to be able to add photo/video files stored locally

To my knowledge, there is standard code out there for building in this functionality -- I may have some bookmarks, or starred projects in GitHub (I'll take a look). 

#### Database
We have gone back and forth about what kind of database to use for this app. It is important that users be able to store all of their data locally (because the app may be used in a place without reliable network access). [Firebase](https://firebase.google.com/docs/android/setup/?gclid=EAIaIQobChMImNDw782E6gIVFopaBR3Frwm7EAAYASAAEgLvCPD_BwE) seems like a decent option because it's a one-stop shop for authentication, local storage and cloud storage. BUT, this is REALLY not my area at all. [This article](https://www.simform.com/react-native-database-selection-guide/) lays out a bunch of options for React Native databases. Again I am open to anything that you think will work best. Here are some eventual goals of the app that may help guide the choice/build of a database:
* It would be nice if users could share their cards. 
    * Similarly, it would be cool if teachers could eventually share a list of "cards" that could be added to a student's data. So, teacher sends a list with only the card "title" (i.e. the word in text, like "apple") probably with a "tag" or some top-level structure tying them together. Then the user would fill in the other elements (pictures, gif, video, text). 
* As I mentioned above: we can't rely solely on cloud storage, but having the option to store/backup local data on the cloud would be good. 


