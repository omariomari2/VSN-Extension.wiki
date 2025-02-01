# 3. Functionality of Pop-Up
## Getting Started

Today, I worked on a key part of my Chrome extension, focusing on handling user inputs and storing preferences. I used my prior JavaScript knowledge to structure the script and Google Docs to understand Chrome extension functionalities. Whenever I got stuck, YouTube was my go-to resource for clarifying concepts.

I started by selecting elements from the HTML document:

const userLocation = document.getElementById("user_location");
const startdate = document.getElementById("start_date");
const enddate = document.getElementById("end_date");
const startbutton = document.getElementById("start");
const stopbutton = document.getElementById("stop");

These elements allow the user to choose a location and specify a start and end date.

Next, I added event listeners for the start and stop buttons. When the start button is clicked, it gathers user preferences and sends them as a message:

startbutton.onclick = function () {
    const prefs = {
        locationId: userLocation.value,
        startDate: startdate.value,
        endDate: enddate.value
    }
    chrome.runtime.sendMessage({event: 'onStart', prefs})
}

Similarly, clicking the stop button sends a different event:

stopbutton.onclick = function () {
    chrome.runtime.sendMessage({event: 'onStop'})
}

This setup ensures that user actions trigger the correct events within the extension.