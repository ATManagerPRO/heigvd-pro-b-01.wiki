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
