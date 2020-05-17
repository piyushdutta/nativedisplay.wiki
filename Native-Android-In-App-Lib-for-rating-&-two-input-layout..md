Welcome to the custom project 4!

Summary:- This library will enable you to render a custom Native in-app(Example record a NPS score) and record that data on the clevertap profile.

Instructions :- 
Scenario 1 :- 
1> Create a Native display campaign in which you will need to ensure that 3 values are passed as custom key value pairs
*  1.a> **template** - values can be true or false
*  1.b> **title** - your message title
*  1.c> **message** - your message what you would want to show.
*  1.d> **custom** - this can be either of one. i.e rating or layout. This can be customised as a user property
if rating is sent then we will show the **Rating Layout** and if layout is sent then we will show the **Two Input Button Layout** in-app.

Scenario 2 :- 
2> Create a native display campaign in which you will need to ensure that 7 values are present as custom key value pairs

*  2.a> **template** - values can be true or false
*  2.b> **title** - your message title
*  2.c> **message** - your message what you would want to show.
*  2.d> **custom** - this can be either of one. i.e rating and layout. This can be customised as a user property
*  2.e> **inputitle1** - this will be title that you would want to show adjacent to the 1st input box
*  2.f> **inputitle2** - this will be title that you would want to show adjacent to the 2nd input box
*  2.g> **passvalue** - This can be either profile or event. We will either pass an event or push the data as a profile property.

How to build the campaign- 

Sample screenshot for scenario 1 :- [Screenshot](https://drive.google.com/file/d/1h0UHf7puvh0LfqyQuj42NJqPTcwoEHs2/view?usp=sharing)

Sample screenshot for scenario 2 : - [screenshot 2](https://drive.google.com/file/d/1XSkT32HbvqSiSQcvYJMMxxkemAYUeoNg/view?usp=sharing)


**Functionality** - Once the campaign is created your selected will be rendered as per selected.

Code journey - 
1> We check for the status of the activity that is currently active using the callback ([CleverTap API](https://developer.clevertap.com/docs/android-quickstart-guide#section-step-4-initialize-the-clever-tap-sdk)).

2> We fetch the native display units in a class in our library called displayunits.java. 
Here we check for 2 things.
* What is the status of the template. Can be either true or false
* What is the type of layout to be shown . Can be either rating or layout

Once we get the above requirements we pass the data to the respective classes for rendering and recording the user actions.

3> Rating Layout 
* We render the layout using CleverTap's intent launcher
* Capture the data and send it to CT.

4> input layout
* We render the layout using CleverTap's intent launcher
* Capture the data and send it to CT. Here the user can select to send the data a user property or an event

Scenario 1 - Add screen recording here.


Scenario 2 - add screen recording here.


Future goals :- 
1. Improve the Layouts
2. Include lottie library (https://lottiefiles.com/11401-happy-to-sad-5-star-slider)
3. Improve the code performance. (nativedisplay and rating files)
