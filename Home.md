## ICP-5
**Assignment Class Id:** 59

**Course:** Advanced Software Engineering

**Professor:** Yugyung Lee

**TA:** 
1.Ruthvic Punyamurtula
2.Bhargavi Nadendla
3.Sravanthi Gogadi

**Team Details:** 
1.Rahul Reddy Yerva 
2.Kavin Kumar 
3.Murali Krishna 
4.Rupesh Doddala

**Objective:** To display the current user's location with a pointer on the Google Maps along with its respective  Latitudes and Longitudes.  

**Approach:** At First, I have checked the permissions for accessing the Location of the device, Secondly I have called the FusedLocationProviderClient for getting the current location details and finally I have called a method, which determines the Latitude and Longitude details.

**Required Screenshots:**
Home Page Screenshot:-

![](https://github.com/rahulyerva/ICP5_ClassID-59/blob/master/CS5551-Tutorial-V/Screenshots/HomePage_DP.png)

Location Permission:-

![](https://github.com/rahulyerva/ICP5_ClassID-59/blob/master/CS5551-Tutorial-V/Screenshots/Permissions.png)

Current Location Screenshot:-

![](https://github.com/rahulyerva/ICP5_ClassID-59/blob/master/CS5551-Tutorial-V/Screenshots/Current_Location.png)

Page Displaying Lattitudes & Longitudes:-

![](https://github.com/rahulyerva/ICP5_ClassID-59/blob/master/CS5551-Tutorial-V/Screenshots/Lat_Long.png)

**Code Explanation:-**

In the given source code , I have first written code for checking the permissions for accessing the location of the user, if there are no permissions , then it calls the request permissions method and then inside the updatecurrentLocation()
method I have called a  mFusedLocationProviderClient() for getting the current location.

![](https://github.com/rahulyerva/ICP5_ClassID-59/blob/master/CS5551-Tutorial-V/Screenshots/Code-1.JPG)

Here , I have added a marker along with the Latitudes and Longitude details.

![](https://github.com/rahulyerva/ICP5_ClassID-59/blob/master/CS5551-Tutorial-V/Screenshots/Code%20-2.JPG)

**References:-**

https://developers.google.com/maps/documentation/android-sdk/current-place-tutorial





