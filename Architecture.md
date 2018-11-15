### Architecture diagram
![](https://raw.githubusercontent.com/varunsinghal/soen-341/master/docs/architecture/architecture-sprint5.png)

### Description
Architecture followed: Object-oriented style
* Model - are the domain objects which define the business objects revolving inside the application
* Service - enables to give abstraction to work on the models. It is used by the controllers and most of the time have access to repository objects of the model.
* Repository - extends the CRUD repository interface which provides runtime declaration of crud operations on any model object.
* Controller - has access to views and service methods to manipulate the data.