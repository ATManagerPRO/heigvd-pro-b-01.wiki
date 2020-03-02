Link :[https://developer.android.com/jetpack/docs/guide](https://developer.android.com/jetpack/docs/guide)
# Principle
* [Separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns), principle for separating a program into different sections that have a particular set of information (_concern_)
* `Activity` and `Fragment` are just glue classes that represent the contract between the Android OS ant the app. The OS can destroy the at any time. 

# Architecture
![](https://developer.android.com/topic/libraries/architecture/images/final-architecture.png)

* `my_page.xml` -> UI layout
* `myPageFramgent` -> UI controller
    - add the observer, `onChanged()` callback is invoked and UI refreshed
* `myPageViewModel` -> prepare data for viewing in `myPageFragment`
   - `LiveData<T>` is a observable data holder, every time the data is updated,
* `Webservice` -> Communication with DB, different design patterns for managing dependencies
   - ![Dependency injection](https://en.wikipedia.org/wiki/Dependency_injection) whit ![_Dagger 2_](https://dagger.dev/)
   - ![Service locator](https://en.wikipedia.org/wiki/Service_locator_pattern)
* Repository -> modules that handle data operation, it a mediator between different data sources. It important because he abstract the data sources
    - We need to cache the data to avoid to fetch data each time
* `Room`-> a object-mapping library that ensure that data are persistent, it allows to observe changes to the db's data

# Best practices
* Avoid designating your app's entry points—such as activities, services, and broadcast receivers—as sources of data.
* Create well-defined boundaries of responsibility between various modules of your app.
* Expose as little as possible from each module.
* Consider how to make each module testable in isolation.
* Focus on the unique core of your app so it stands out from other apps.
* Persist as much relevant and fresh data as possible.
* Assign one data source to be the single source of truth.