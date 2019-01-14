# Web application implemented in spring mvc

## Running the application

From the cloned directory run the following command

        $ mvn clean install && cd pokemon-spring-mvc && mvn cargo:run

The web application is accessible at http://localhost:8080/pa165/. The whole
application is localized to 3 languages English (as default), Slovak and Hungarian.

The application requires visitors to log in, except some pages like pokemon
species. The following accounts are already created.

username: "mrGoodshow", password "admin1123"

username: "ash", password "ash123"

username: "brock", password "brock123"

username: "misty", password "misty123"


They differ in privileges, Ash is admin and gym leader, Brock is gym leader
and Misty is a just trainer.
