* Root
  * App
    * Navbar
      * Logo
      * Messaging
      * Visits
      * Health
      * Billing
      * Settings
      * Logout

    * Patient Profile
      * To-Do List
        * list item
      * Upcoming Appointments
        * Appointment list
          * Appointment list item
        * Calendar
      * Quick Links Sidebar
        * View Test Results
        * Send a message
        * Schedule an Appointment
        * Refill Medications
        * Pay Bill
        * Care Team
          * Provider Profile Link

    * Appointments And Visits
      * Upcoming Visits
        * list item
      * Past Vists
        * list item
          * Date
          * Provider
      * Calendar Sidebar (Schedule 
     
    * Schedule Appointments
      * Type of visit
        * New Problem
        * Follow-Up
        * Annual Wellness Edam/Physical 
        * Well Child Check


      * Confirm Demographics
        * Patient info Display
        * Edit Demographics Button
        * Validate info checkbox
        * Continue Button
        * Start Over Button

      * Conform Provider
        * Provider List
        * Continue Button
        * Start Over Button
        * Back Button
        
      * Search Available Appointments
        * From Date Field
        * To Date Field
        * Time List
          * All Available button
          * User my preferences button
          * Other
            * Time Selection List
     
      * Selection Page
        * Selection List
          * Selection Item

      * Conformation Page
        * Appointment detail show
        * Reason for appointment input
        * Make Appointment Button
        * Back Button
        * Start Over Button

    * Prescriptions Index
      * Prescriptions List
         * Prescription show
      * Prescription update
    
    * Search
        * Search Input
        * Result List
        
    * Article Display
      
    * Footer


The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Patient Profile
* /login
  * Session Form
* /appointment/new
  *  Appointment Form
* /appointment/:appointmentID
  * Appointment Show / Update
* /prescription
  * Prescription Index
* /prescription/:prescriptionID
  * Prescription Show / Update
* /search
 * Search Page
* /article/:articleID
 * Article Show


