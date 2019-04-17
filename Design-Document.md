# Intro
***

This app is a grade tracking app for students. It allows the user to document and keep track of how they are doing in their modules. Each module is input by the user at the AddModulePage which can be navigated to from the home page by clicking the button “Add module”. 
# Add Module Page
***

On the AddModulePage the user will have to enter the details about their course in the boxes. First the module name must be entered and must be unique from modules previously entered. It could be confusing and messy for several modules to be named identically and users would not be able to distinguish them. Then the number of exams for that module must be entered. If 0 exams are entered then the module will not save as there would be no use for it in the app. Following that the names of the exams will need to be entered for example “June assessment, MCQ” is an acceptable input if the user has 2 exams. Each exam name must be separated by a “,”. This is how the app interprets the string as each name.  The same should then be done for the following 2 boxes, “exam weight” and “exam percent”. The weight will be referencing how much each exam is worth as a total for the course and the percent is how much was received in them. They should all be inserted following the order the user set when entering exam names. If there is a different number of “exam names”, “exam percent” or “exam weight” to the number entered for “number of exams” then the file will not save. After all the information is entered the user can then click save and the module will be saved to a text file. 
# Home Page 
***

At the home page all of the modules the user has entered are viewable along with their overall grade received as a percentage. If the user wishes to examine the modules further all they need to do is click on them and they will be taken to the ModuleInformationPage. They also may delete any module by holding it down for 1 second (the module must not be highlighted to be selected). After holding it down an option will appear with the text “Delete”. Once the user clicks on that the module will be deleted from the app.
# Module Information Page 
***

The ModuleInformationPage displays all the information the user has entered about the selected module. It will display their exams, weight and percentage in a listView and then the total percentage at the bottom. If the app detects that the weight they entered did not equal to 100% they will be notified at the bottom. I allowed the user to be able to enter an amount not equal to 100 in case they could gain extra marks elsewhere or had to miss an exam. There is a back button at the bottom of both the ModuleInformationPage and the AddModulePage leading the user back to the home screen.
