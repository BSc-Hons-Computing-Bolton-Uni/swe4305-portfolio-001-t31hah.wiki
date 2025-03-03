1. Declare a Student class with attributes for ID (of data type int) and name (of type String).

<img width="457" alt="T1 W3" src="https://github.com/user-attachments/assets/84a95987-4ce2-4cbf-9639-2185d9268314" />

Result

<img width="288" alt="T1 W3 A" src="https://github.com/user-attachments/assets/039acd58-c858-45a4-81f2-8fc3613c2ae0" />

2. Now define a constructor that will assign values that are passed in for ID and name, to the class
fields of name and ID.

<img width="399" alt="T2 W3" src="https://github.com/user-attachments/assets/a64af7b2-072f-4507-b30b-88e9e87888e5" />

Result

<img width="293" alt="T2 W3 A" src="https://github.com/user-attachments/assets/847e4b26-afa4-4435-953a-eb6aa7fca45c" />

3. Define a print method that will output the values for these ID and name attributes.

<img width="448" alt="T3 W3" src="https://github.com/user-attachments/assets/08e49fdc-d307-466a-a496-16f359c7b4e1" />

Result

<img width="330" alt="T3 W3 A" src="https://github.com/user-attachments/assets/15122c71-9d5b-4de1-a61b-293cc9907b82" />

4. Now instantiate an object of the Student class (within main), and pass suitable values for student
name (you could use your first name) and an ID number (could be your eight digit ID, or something
similar) to the constructor.

<img width="959" alt="T4 W3" src="https://github.com/user-attachments/assets/937eabfe-9b7a-4361-9ea7-746b24681a2c" />

Result

<img width="331" alt="T4 W3 A" src="https://github.com/user-attachments/assets/51a064fe-776c-4fc8-a9fa-d16e9ec6cebb" />

5. Test that these values have been passed and assigned correctly by calling the print method on your
student object.

<img width="885" alt="T5 W3" src="https://github.com/user-attachments/assets/88a9db38-3b38-4ca9-b3b9-6f55571e723d" />

Result

<img width="344" alt="T5 W3 A" src="https://github.com/user-attachments/assets/74573060-24e9-40c5-bb64-b5d7b028c51a" />

6. Now create a Course class with attributes for the (course) code (of data type String), and name (of
data type String).

<img width="818" alt="T6 W3" src="https://github.com/user-attachments/assets/1ad32b3d-8caa-4c2a-b836-451d28cb77af" />

Result

<img width="312" alt="T6 W3 A" src="https://github.com/user-attachments/assets/65cd19f3-6f8a-40a2-8df2-2338dde1cd66" />

7. Furthermore, add a constructor that allows the course code and name to be passed in and assigned
to the corresponding attributes, and also create a print method that prints out the values of the
course attributes to screen.

<img width="873" alt="T7 W3" src="https://github.com/user-attachments/assets/60dce875-0d8c-44be-a7be-95dbe0b32bdd" />

Result

<img width="532" alt="T7 W3 A" src="https://github.com/user-attachments/assets/d8094378-f1f8-40c2-a893-121748d6bb9f" />

8. Add an additional attribute to your Student class - just like you created an attribute (with a data
type and a variable identified) - create an object of the class Course.

<img width="548" alt="T8 W3" src="https://github.com/user-attachments/assets/6e1905e9-7901-40a2-8264-51ad86dcd8a0" />
<img width="925" alt="T8 W33" src="https://github.com/user-attachments/assets/5bd49eb7-cd6e-4214-a3f1-f0b06442d421" />

Result

<img width="579" alt="T8 W3 A" src="https://github.com/user-attachments/assets/9b3f01a7-eacb-456f-9460-1d32b7785308" />

9. Now write a method with the name 'enrol' to your Student class. This method should allow an
object of the class Course to be passed in, and this should subsequently be assigned to the Student
class attribute of type Course (you created in the previous step).

<img width="940" alt="T9 W3 1" src="https://github.com/user-attachments/assets/0872ca48-596d-4bd5-a783-c5fcc12ef83f" />
<img width="888" alt="T9 W3 2" src="https://github.com/user-attachments/assets/a75850b1-b2c7-4d64-ac65-2ca22867ee25" />
<img width="706" alt="T9 W3 3" src="https://github.com/user-attachments/assets/8fe46614-a599-4b41-ab6d-6b761391c300" />


Result

<img width="680" alt="T9 W3 A" src="https://github.com/user-attachments/assets/92401825-1011-4dcf-ad2b-f33bfeaa8e7f" />

10.Now modify the print method of the Student class so that it prints out the details of the course the
student is enrolled on. Hint: can you call a method through the course attribute?

<img width="824" alt="T10 W3 1" src="https://github.com/user-attachments/assets/1baa78e5-87a7-456b-8
<img width="894" alt="T10 W3 2" src="https://github.com/user-attachments/assets/6749fa9d-03e2-477b-a0c0-42cdb7fcf7c4" />
d96-1950e0ffd538" />
<img width="898" alt="T10 W3 3" src="https://github.com/user-attachments/assets/3e12ab3f-bc3b-41a2-8afb-4cce7753b690" />
<img width="745" alt="T10 W3 4" src="https://github.com/user-attachments/assets/06fcb439-8b49-434d-bf4e-00e7b170b8ec" />

Result

<img width="707" alt="T10 W3 A" src="https://github.com/user-attachments/assets/ebb55d3e-ccd3-44d5-a856-7e0ef8e9108a" />

11.Test that you can instantiate the Course class (passing in values for the course you are enrolled on:
the course name and code). Then call the 'enrol' method on the student object you created
previously and pass in the object of course.

<img width="733" alt="T11 W3 1" src="https://github.com/user-attachments/assets/1f548217-a05c-4d44-bbb
<img width="908" alt="T11 W3 2" src="https://github.com/user-attachments/assets/b948b377-c78b-4039-8d74-e233875a2f0b" />
9-e86fd99b8128" />
<img width="831" alt="T11 W3 3" src="https://github.com/user-attachments/assets/c0f1a2d4-248c-408f-a38c-3
<img width="741" alt="T11 W3 4" src="https://github.com/user-attachments/assets/8f504e8d-4959-4955-a4ab-30b7d3a983be" />
08219158f37" />

Result

<img width="712" alt="T11 W3 A" src="https://github.com/user-attachments/assets/d8815a71-9073-46de-9e52-43019d88695e" />

12.Finally, test that the student object has enrolled on the course by calling the print method on the
student object. This should display both the student details as well as the course details.

<img width="904" alt="T12" src="https://github.com/user-attachments/assets/312bb12e-ffb3-47c7-93ad-21e7e4053f9f" />

Result

<img width="626" alt="T12 A" src="https://github.com/user-attachments/assets/ca284eba-0851-41b0-a872-2b943fdc564e" />


