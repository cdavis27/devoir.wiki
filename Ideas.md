# Current Ideas

Everything on this page is subject to change.  If you have more ideas either implementation details or otherwise place them here.

##Server##
   * Handle iCal processing
   * Data storage - non-sql (MongoDB or something similar)
   * Authentication?
   * REST API - if we are going to send json, I say we use Node.js or something like that 


##Mobile Apps##
   * Android and iOS
   * Client user can log into
   * Input iCal feeds
   * Check off imported items
   * Tablet versions?

**Framework:**
   * Native
   * PhoneGap
   * Adobe Air
   * Xamarin

**Interface:**
   * Simple Clean
   * Focused on just a few features

**Android Specific Resources**
   * [Google OAuth](https://developers.google.com/+/mobile/android/sign-in)

**iOS Specific Resources**
   * [Google OAuth](https://developers.google.com/+/mobile/ios/sign-in)


##Web Page##
   * Same as mobile apps

**Framework:**
   * AngularJs


##Features##
   * To Do type list pulled in from iCalendar feed.
   * Some sort of authentication. (OAuth, Roll our own)
   * Add Name to iCal feed when importing (for example, give it a name that you want to show up with the items when displayed such as "CS 428")
   * View all items from all imported feeds, but also be able to filter down so only one feed shows when desired. (For example, I may want to only see the items from "CS 428" feed that are due tomorrow)
   * ability to add calender that isn't in learning suite, seeing as many classes don't use it, This could provide a framework for the calender seeing as most calenders from other web pages are not iCalenders
