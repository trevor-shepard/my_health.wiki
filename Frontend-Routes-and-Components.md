* Root
  * App
    * Navbar
    * (main component goes here)
    * Footer
___

**The following routes, defined in App, will render components between NavBar and Footer**

* /
  * PatientProfile
___
* /login
  * SessionForm
___

* /appointment/new
  *  AppointmentForm
___
* /appointment/:appointmentID
  * AppointmentItem
  * AppointmentForm
___
* /prescription
  * PrescriptionIndex
___
* /prescription/:prescriptionID
  * PrescriptionItem
  * PrescriptionForm
___
* /search
  * SearchInput
  * ResultList
    * ResultItem
___
* /article/:articleID
  * ArticleItem