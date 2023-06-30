Here is the UML Design for our 'Cardio' 

![uml](https://github.com/sunzidulislam/Cardiac-Recorder/blob/ad2a023ff68a127c32b0cd85210d8dce5f6a11f7/UML%20Design.png)

## UserClass:

### Variables:
**Phone:** _Represents the phone number associated with the health record._

**Systolic:** _Represents the systolic blood pressure reading._

**Diastolic:** _Represents the diastolic blood pressure reading._

**Heart_Rate:** _Represents the heart rate reading._

**Comment:** _Represents any additional comment or note related to the health record._

**Time:** _Represents the timestamp for when the health record was recorded._

### Methods:
**UserClass():** Default constructor for the UserClass.
**UserClass(phone, systolic, diastolic, heart_Rate, comment, time):** Parameterized constructor to initialize the UserClass variables.
**getPhone():** Returns the phone number associated with the health record.
**getSystolic():** Returns the systolic blood pressure reading.
**getDiastolic():** Returns the diastolic blood pressure reading.
**getHeart_Rate():** Returns the heart rate reading.
**getComment():** Returns the additional comment or note.
**getTime():** Returns the timestamp for the health record.
**compareTo(userClass):** Compares the timestamp of two UserClass objects.



## AdapterClass:

### Variables:
context: Represents the context of the application/activity using the AdapterClass.
arrayList: Represents the ArrayList of UserClass objects to be displayed in the RecyclerView.
databaseReference: Represents the DatabaseReference for Firebase Database.

### Methods:
AdapterClass(context, list): Constructor to initialize the AdapterClass with the given context and ArrayList of UserClass objects.
onCreateViewHolder(parent, viewType): Creates and returns a ViewHolder for the RecyclerView.
onBindViewHolder(holder, position): Binds the data from UserClass objects to the views in the RecyclerView's ViewHolder.
getItemCount(): Returns the total number of UserClass objects in the ArrayList.
MyViewHolder(itemView): Constructor for the ViewHolder class that initializes the views within it.



## RecordList:

### Variables:
arrayList: Represents the ArrayList of UserClass objects to store the health records.

### Methods:
getRecords(): Returns the ArrayList of UserClass objects representing the health records.
add(userClass): Adds a UserClass object to the arrayList of health records.
delete(userClass): Deletes a UserClass object from the arrayList of health records.
update(position, userClass): Updates the UserClass object at the specified position in the arrayList.