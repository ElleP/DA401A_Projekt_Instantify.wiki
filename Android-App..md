**Structure of Android app**

MainActivity used for creating main activity, which holds an implementation of  LoginFragment and 
QuestionFragment callback interfaces. After initialisation it сreates and adds 
first fragment (Login page) to an activity.

LoginFragment creates a view with LectureId input field and Login button. It also does Firebase
initialization and set-up of single value event listener.

QuestionFragment creates a view with Lecture text view, answer edit view and submit button. It also 
contain a filter for restriction of input text chars to 0-9, a-z, A-Z and spacebar only. Another
filter is used for restriction of input words. Listener is used to read the data at our IDs reference
from Firebase.

ConfirmationFragment creates a view with LectureId text and Logout button. Activity is finished when
Logout button pressed.

TextValidator implements TextWatcher and gets restricted words from wordExceptions array.

**Screen view samples**

![](https://github.com/Notika/Images/blob/master/android1.jpg)
![](https://github.com/Notika/Images/blob/master/android2.jpg)
