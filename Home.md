Welcome to the DBMS-Project wiki!

### Rent-a-Movie 

**Problem Statement**:
Currently for renting a movie, a user needs to access multiple sources to check the ratings such as IMDB and Rotten Tomatoes and YouTube for trailers before selecting a movie. This project proposes a system where a user has access to all the information regarding movies in a single application. The user can search for movies and also have access to it’s ratings across multiple sites. Similar movies based on the user’s previous orders are also provided as recommendation. The system also provides an employee to add or remove movies from the system based on popularity of the movies.

**Proposed Solution**: 
The proposed system is an database application using MongoDB and Node.js. The movie data is obtained from the IMDB database .The IMDB database is one of the largest movie databases with exhaustive details such as genre , movie’s IMDB link ,user rating etc.For movie recommendation,the application uses TMDb(The Movie Database) API which provides a list of movies based on the movie title provided.The application includes a login page for the users. The users must be registered as a customer to get access to the Movie Titles. The employees are assigned multiple roles and based on their role they are able to add or remove movies. The Employee Manager has the access to add employees and based on their roles, they can add coupons to the system which can be availed by the users.

**How to configure and run the project locally**: 

1.Clone git repository locally-https://github.ccs.neu.edu/kushagramttl/DBMS-Project.git

2.Import the project into IntelliJ.

3.In the folder containing the project , open cmd and run the following command-

```console
npm install
```
4.Navigate to the code structure where the excel files MovieDataFinal.csv and ProductionHouse.csv are present,
open another command terminal and run the following command one by one-

```console
mongoimport -d MovieRental -collection movies --type csv --file MovieDataFinal.csv --headerline
mongoimport  -d MovieRental -collection productionhouse --type csv --file ProductionHouse.csv --headerline
```
5.In the file path containing the server.js file ,open a command terminal and run the following command-

```console
node server.js
```
6.Navigate to the code and launch the index.html file in Chrome.The Home Page appears which will provide the log-in options.This is the start of the application.

Youtube Link:-https://youtu.be/zWj6PhFqNd4




