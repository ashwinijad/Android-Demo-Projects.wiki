Welcome to the Android-Demo-Projects wiki!


For Paging demo :---
paging:-
Pagination allows the user to see the latest content as page by page.
As we load the next ‘page’ by the time users scroll to the bottom, more content is loaded and available.
The library helps efficiently manage the loading and display of a large data set in the RecyclerView. According to the official docs:

The Paging Library makes it easier for you to load data gradually and gracefully within your app's RecyclerView.
If any part of your Android app is going to display a large dataset from either a local or remote data source but displays only part of it at a time,
then you should consider using the Paging library. 
This will help improve the performance of your app! 

what is paging?
Many app displays a large set of data to the users, for example consider the Amazon App, 
it shows you the list of products, and the app has too many products, but it do not loads all the product at once,
it shows you some products, as soon as you reaches/or scroll the last item of the product list it loads more products. This is called paging

Why use Paging?
Assume you have more than 1000 items for your list that you are fetching from a backend server. Here are the cons if you are fetching everything at once.
1.It doesn't request data that aren't needed. This library only requests data that are visible to the user—as the user scrolls through the list. 
2.Saves the user's battery and consumes less bandwidth. Because it only requests data that are needed, this saves some device resources. 

Disadvantages of not using Paging
User do not see all the items at once, but you are fetching everything at once, so it will consume more bandwidth uselessly.
Creating a large List at once uses more system resources resulting in a lagging app and bad user experience.

Advantages of using Paging
You will only load a small chunk from your large data set, it will consume less bandwidth.
The app will use less resources resulting in a smooth app and nice user experience.