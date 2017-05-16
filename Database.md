**The Database** of this web application is mainly made up of 6 tables:
* FLIGHT - containing information related to a specific flight (such as length, destination, etc.)
* TICKET - in which there are stored the price, seat, luggage info
* PASSENGER - containing personal data about a USER that picks up a offer/ticket
* EMPLOYEE - same as the PASSENGER table, the difference being made by the extra info regarding the salary and the ID of the employee
* USER - in which are stored all the users that get over the Sign Up process
* EMPLOYEE_FLIGHT - for the staff of the company that gets to work on the plane (such as the pilots or the flight attendants)
* BOOKING - a connection table between TICKET and FLIGHT tables