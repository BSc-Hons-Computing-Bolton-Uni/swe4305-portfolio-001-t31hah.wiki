The development of my two Java applications, the Music Streaming Application (ProjectA) and the Student Management System (ProjectB), has been an insightful journey marked by both obstacles overcome and significant learning experiences that have contributed to my evolution as a developer. This reflection dives into my personal progression through these projects underscoring particular difficulties encountered, accomplishments achieved and areas identified for future improvements.

## Difficulties Faced
### Design-Implementation Inconsistency
During the development of ProjectA I faced a difficulty in ensuring alignment between my UML diagrams and the resulting code. Specifically while my UML diagrams indicated that the addSong() method should receive a Song object as input my actual implementation involved the creation of the Song object directly within the body of the addSong() method itself.

### java
// In UML: + addSong(newSong: Song): void
// In implementation:
private void addSong() {
    System.out.print("Enter song title: ");
    String title = scanner.nextLine();
    // Additional input collection...
    songs.add(new Song(title, artist, playCount));
}

This inconsistency emphasised the important need for detailed upfront planning before writing any code and the value of regularly consulting design documents during the implementation process. Consequently  when developing ProjectB I intentionally focused on ensuring a tighter alignment between the final code and the original destined design.

## Limitations of the Input Validation 
In its initial form, ProjectA presented a lack of strong input validation, which made it susceptible to runtime errors when users provided input that wasn't anticipated. To resolve this in ProjectB, I incorporated thorough exception handling mechanisms.
### java
private static int getIntInput(String prompt) {
    while (true) {
        System.out.print(prompt);
        try {
            input = Integer.parseInt(scanner.nextLine());
            return input;
        } catch (NumberFormatException e) {
            System.out.println("Invalid input. Please enter a valid integer.");
        }
    }
}

This enhancement substantially improved the application's stability however there were instances where I unintentionally overlooked the consistent application of this approach across the entire codebase. This experience highlighted the benefit of developing reusable utility methods for frequently performed operations.

## Problems in Testing
Testing applications that primarily interact through the console presented specific difficulties, notably when attempting to simulate user input (System.in) and capture program output (System.out). In ProjectA my method for addressing this was operational but lacked robustness.

## java
@Test
public void testAddSong() {
    provideInput("1\nTest Song\nTest Artist\n100\n5\n");
    Music.MusicStreamingApp.main(new String[]{});
    assertTrue(getOutput().contains("Song added successfully!"));
}

I now understand that separating the core logic of the application from its user interface would significantly improve the testability of the system. While my integration tests covered the fundamental functionalities they did not adequately explore many less common scenarios particularly those involving error handling.