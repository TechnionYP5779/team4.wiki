# Yearly Project Ideas
This wiki will hold all our ideas for subjects for the yearly project.
Every team member is welcome to suggest his own idea, by the structure below:

## Idea #[i]: [title]
A general, short description regarding the idea

### Target Audience
Who is this idea directed at? who are the users? describe the fields of interest this idea regards

### Technologies
What technological means will be needed in order to develop this idea? Make sure you do a research regarding the techs, and that the knowledge on how to implement the ideas is valid

***

## Idea #1: Apartment Finder (by A'meer A'mer)
When trying to find a new apartment, what's outside the apartment is as important as to what's inside it.
The idea is to give users listings that describe the environment and the neighbourhood of apartments, and find the **best** apartments which suffice the users's requirements, (i.e. distance from workplace).

### Novelty
As you probably know, there are many apps out there for finding an apartment. All of those apps have a limitation in that they rely on Queried Data, they pick apartments dependent on factors such as: Number of partners, Floor of apartment, Are pets allowed?, Is there a backyard. And so on... 

What they lack, is Spatial Analysis and Optimisation Computations based on factors of the outside environment, which takes into consideration the location of the apartment related to other layers of objects and buildings surrounding it, Schools, Bus stations, Entertainment places, Restaurants, Hospitals, Synagogue (Or other places of worship).
The app can find apartments based on many factors such as:
- Distance from workplace.
- Distance from kindergartens (if user has kids).
- Distance from train station.
- Is there a bus station next to the apartment which leads to workplace.
- Are there Entertainment places which can be reached by foot.
- Is the kindergarten on the way to workplace.

And many other factors. The user can be given questions when first introduced to the app, about his age, married/not married, kids and their ages, religious/not religious, his workplace and so on, then the app computes best apartments based on default factors, or, the user can be given advanced search options to fill his exact requirements.

Another feature we can implement is showing heat maps that describe the environment based on some factors(i.e. traffic load). This can help the user get a deep understanding of the surrounding area.

A similar app is called Trulia, which is only available in the U.S. and it shows for example, a heat map of how much **crime** is noted in the area.
Trulia presents many features I described, only on the U.S., a link to the website:
[Trulia](https://www.trulia.com)

### Technologies
To implement this, we first need data about apartments along the country. We can retrieve such data by sampling it, and some of it is available at [Open Street Map](https://www.openstreetmap.org/#map=7/31.438/35.074).
Data about the surroundings of apartments can be retrieved from Google Maps and Google Places, or using the GIS department at Israel ([GIS](https://en.wikipedia.org/wiki/Geographic_information_system)) which holds many data about annotated buildings along Israel, Schools, Entertainment places etc..

With the data in hand, the way to find the best apartments is by giving a score for each one dependent on the factors the user required. There are many algorithms and heuristics today to find the best values that maximises a formula that expresses a score.

Moreover, we can use Machine Learning to learn about the likings of the user and include that in the score, we can give the user the ability to evaluate apartments and learn about what he likes to give him recommendations.

***