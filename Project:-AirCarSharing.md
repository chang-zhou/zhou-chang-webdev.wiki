Imaging you are going to another city for vacation with your family, and you choose to park your car at the airport with parking fee of $ 120 / week. At your destination, you are going to rent a car at $120 / day. What if you can rent a car at a lower price, meanwhile let your own car make money for you and save the parking fee?

AirCarSharing.com provides a solution for sharing cars that are temparorily not in use. Consider AirCarSharing.com as the Airbnb for cars. Car owners can register their cars on the website for rental and get paid. Other customers can search the website to rent cars at a lower price than from car rental companies.

This project will use Bing Map API.

### Potential domain objects:
	(1) User profile -- contains user info, including names and contact info, car info, etc.
	(2) Car rentals -- all registered cars available for rent.
	(3) Car history -- all rental history of a car.
	(4) Customer history -- all rental history of a customer.
### Potential human users:
	(1) Admin.
	(2) Car Owner.
	(3) Customer.
### Goals for the users:
	(1) Admin -- can CRUD car owners and customers, can CRUD registered cars, can CRUD rental history.
	(2) Car Owner -- can CRUD profile, register a car for rent, edit rental info, view car history and customer history.
	(3) Customer -- can CRUD profile, search cars to rent, view car history and customer history.
### Relation among users:
	(1) Admin -- manage car owners, customers.
	(2) Car Owner -- managed by Admin, rent car to customers.
	(3) Customer -- managed by Admin, rent car from car owners.
### Relation between users and domain objects:
	(1) Admin -- CRUD all domain objects, including user profile, registered cars, and history records.
	(2) Car Owner -- CRUD profile, register cars, edit rental info, view car history and customer history.
	(3) Customer -- CRUD profile, search and rent cars, view car history and customer history.
### Relation among domain projects:
	(1) User profile -- for car owners, links to the owner's cars for rental, and links to car history. For customers, links to all cars for rental and customer history. 
	(2) Car rentals -- links to car owner's profile, links to car history.
	(3) Car history -- links to car owner's profile, links to car rentals if available.
	(4) Customer history -- links to customer profile, links to car rentals if available.

This will be a self project.
