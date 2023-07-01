Here is the UML Design in .drawio file for our _**Cardio**_

https://github.com/sunzidulislam/Cardiac-Recorder/blob/main/uml.drawio

And here is the Screenshot

![uml](https://github.com/sunzidulislam/Cardiac-Recorder/blob/ad2a023ff68a127c32b0cd85210d8dce5f6a11f7/UML%20Design.png)

## UserClass:

### Variables:
**Phone:** _Represents the phone number associated with the health record._

**Systolic:** _Represents the systolic blood pressure reading._

**Diastolic:** _Represents the diastolic blood pressure reading._

**Heart_Rate:** _Represents the heart rate reading._

**Comment:** _Represents any additional comment related to the health record._

**Time:** _Represents the timestamp for when the health record was recorded._

### Methods:
**UserClass():** _Default constructor for the UserClass._

**UserClass(phone, systolic, diastolic, heart_Rate, comment, time):** _Parameterized constructor to initialize the UserClass variables._

**getPhone():** _Returns the phone number associated with the health record._

**getSystolic():** _Returns the systolic blood pressure reading._

**getDiastolic():** _Returns the diastolic blood pressure reading._

**getHeart_Rate():** _Returns the heart rate reading._

**getComment():** _Returns the additional comment._

**getTime():** _Returns the timestamp for the health record._

**compareTo(userClass):** _Compares the timestamp of two UserClass objects._



## AdapterClass:

### Variables:
**context:** _Represents the context of the application/activity using the AdapterClass._

**arrayList:** _Represents the ArrayList of UserClass objects to be displayed in the RecyclerView._

**databaseReference:** _Represents the DatabaseReference for Firebase Database._

### Methods:
**AdapterClass(context, list):** _Constructor to initialize the AdapterClass with the given context and ArrayList of UserClass objects._

**onCreateViewHolder(parent, viewType):** _Creates and returns a ViewHolder for the RecyclerView._

**onBindViewHolder(holder, position):** _Binds the data from UserClass objects to the views in the RecyclerView's ViewHolder._

**getItemCount():** _Returns the total number of UserClass objects in the ArrayList._

**MyViewHolder(itemView):** _Constructor for the ViewHolder class that initializes the views within it._



## RecordList:

### Variables:
**arrayList:** _Represents the ArrayList of UserClass objects to store the health records._

### Methods:
**getRecords():** _Returns the ArrayList of UserClass objects representing the health records._

**add(userClass):** _Adds a UserClass object to the arrayList of health records._

**delete(userClass):** _Deletes a UserClass object from the arrayList of health records._

**update(position, userClass):** _Updates the UserClass object at the specified position in the arrayList._



**Next Page:** [**_Mockup Design_**](https://github.com/sunzidulislam/Cardiac-Recorder/wiki/Mockup-Design)

**Previous Page:** [**_Work Distribution_**](https://github.com/sunzidulislam/Cardiac-Recorder/wiki/Work-Distribution)