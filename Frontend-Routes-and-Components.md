* `Root`
  * `App`
    * `Navbar`
    * (main component goes here)
    * `Footer`
___

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `PatientProfile`
___
* `/login`
  * `SessionForm`
___

* `/appointments/new`
  *  `AppointmentForm`
    * `sidebarItem`
    * `TypeVisitComponent`
    * `DemographicsComponent`
    * `ProviderSelectComponent`
    * `ScheudleSelectComponent`
___
* `/appointments/:appointmentID`
  * `AppointmentItem`
  * `AppointmentForm`
___
* `/prescriptions`
  * `PrescriptionIndex`
___
* `/prescriptions/:prescriptionID`
  * `Prescription Show / Update`
___
* `/search`
  * `SearchInput`
  * `ResultList`
    * `ResultItem`
___
* `/articles/:articleID`
  * `ArticleItem`