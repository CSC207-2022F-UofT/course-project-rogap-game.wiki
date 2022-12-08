## Introduction
The following is a guide to the clean architecture we implemented in our game, all credit to Uncle Bob!
<img width="836" alt="Screenshot 2022-12-08 at 14 32 12" src="https://user-images.githubusercontent.com/94993837/206550135-dbea9a03-5caa-4406-bdbc-434758119363.png">


## A typical scenario
The following is a typical scenario for a local java system when accessing the database in RoGap; 
The {view, UI} gathers input from the user and passes it to the controller. the controller packages the data into a plain java object and passes it through {input boundary} to the {use case interactor}. the {use case interactor} interprets that data and uses it to control the density of the entities and uses the {data access interface} to bring data associated with the entities from the {database}. upon completion, the {use case interactor} gathers data from the entities and constructs it as another java object. the output data is then passed through the {output boundary interface} to the presenter which repackages the output data into a viewable model as a view model. the view finally moves the data from the view model to the screen!