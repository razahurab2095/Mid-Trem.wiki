**# Question 2**
class Student {
 String name;
 String id;
 List<String> courses;
 Student(this.name, this.id, this.courses);
 void addCourse(String course) {
 courses.add(course);
 print("$name added course: $course");
 }
 void dropCourse(String course) {
 if (courses.contains(course)) {
 courses.remove(course);
 print("$name dropped course: $course");
 } else {
 print("$name is not enrolled in $course. Drop operation canceled.");
 }
 }
 void displayCourses() {
 print("$name's Courses: ${courses.join(', ')}");
 }
}
void main() {
 // Creating two instances of the Student class
 var student1 = Student("Hammad", "12345", ["Math", "English"]);
 var student2 = Student("Hussain", "67890", ["History", "Science"]);
 // Performing operations on the first student
 student1.addCourse("Physics");
 student1.dropCourse("English");
 student1.displayCourses();
 print(""); // Adding a newline for better separation
 // Performing operations on the second student
 student2.addCourse("Computer Science");
 student2.dropCourse("Biology");
 student2.displayCourses();
}