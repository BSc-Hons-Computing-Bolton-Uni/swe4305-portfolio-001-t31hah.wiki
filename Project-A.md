# Code
package ProjectA;

import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class Music {  // Changed from "music" to "Music" (capitalised)
    // The song class represents a single song in the music streaming application
    static class Song {
        private final String title;  // Title of the song
        private final String artist; // Artist of the song
        private final int playCount; // Number of plays the song has

        // Constructor to initialize the song object
        public Song(String title, String artist, int playCount) {
            this.title = title;
            this.artist = artist;
            this.playCount = playCount;
        }

        // Getter for song title
        public String getTitle() {
            return title;
        }

        // Getter for play count of the song
        public int getPlayCount() {
            return playCount;
        }

        // Overridden toString method to return song details as a string
        @Override
        public String toString() {
            return "Title: " + title + ", Artist: " + artist + ", Play Count: " + playCount;
        }
    }

    public static class MusicStreamingApp {
        private final List<Song> songs = new ArrayList<>(); // List to store songs in the app
        private final Scanner scanner = new Scanner(System.in); // Scanner object for user input

        // Main method to start the music streaming application
        public static void main(String[] args) {
            MusicStreamingApp app = new MusicStreamingApp(); // Create a new music app instance
            app.run(); // Run the app
        }

        // Run method contains the main loop for handling user input
        public void run() {
            initializeSongs(); // Initialize the list of songs when the app starts
            while (true) {
                // Display menu options
                System.out.println("\nMusic Streaming Service");
                System.out.println("1. Add a new song");
                System.out.println("2. Remove a song");
                System.out.println("3. Print all Songs");
                System.out.println("4. Print songs over a given play count");
                System.out.println("5. Exit");
                System.out.print("Choose an option: ");

                // Get the user's choice from the menu
                int choice = scanner.nextInt();
                scanner.nextLine(); // Consume newline

                // Switch case to handle different menu options
                switch (choice) {
                    case 1: addSong(); break; // Option 1: Add a new song
                    case 2: removeSong(); break; // Option 2: Remove a song
                    case 3: printAllSongs(); break; // Option 3: Print all songs
                    case 4: printSongsAbovePlayCount(); break; // Option 4: Print songs above a certain play count
                    case 5:
                        System.out.println("Exiting application."); // Option 5: Exit the app
                        scanner.close(); // Close the scanner before exiting
                        return; // Exit the program
                    default:
                        System.out.println("Invalid choice. Please try again."); // Invalid option
                }
            }
        }

        // Method to initialize some sample songs for the app
        private void initializeSongs() {
            // Adding some predefined songs to the list
            songs.add(new Song("Song A", "Artist A", 10000));
            songs.add(new Song("Song B", "Artist B", 50000));
            songs.add(new Song("Song C", "Artist C", 120000));
            songs.add(new Song("Song D", "Artist D", 4500));
            songs.add(new Song("Song E", "Artist E", 300000));
            songs.add(new Song("Song F", "Artist F", 80000));
            songs.add(new Song("Song G", "Artist G", 15000));
            songs.add(new Song("Song H", "Artist H", 200000));
            songs.add(new Song("Song I", "Artist I", 75000));
            songs.add(new Song("Song J", "Artist J", 9000));
        }

        // Method to add a new song to the app
        private void addSong() {
            System.out.print("Enter song title: "); // Prompt for song title
            String title = scanner.nextLine(); // Read title
            System.out.print("Enter artist name: "); // Prompt for artist name
            String artist = scanner.nextLine(); // Read artist name
            System.out.print("Enter play count: "); // Prompt for play count
            int playCount = scanner.nextInt();
            scanner.nextLine(); // Consume newline

            // Create and add the new song to the list
            songs.add(new Song(title, artist, playCount));
            System.out.println("Song added successfully!"); // Confirmation message
        }

        // Method to remove a song from the app based on title
        private void removeSong() {
            System.out.print("Enter song title to remove: "); // Prompt for the song title to be removed
            String title = scanner.nextLine(); // Read the song title

            // Try to remove the song by matching the title
            boolean removed = songs.removeIf(song -> song.getTitle().equalsIgnoreCase(title));
            if (removed) {
                System.out.println("Song removed successfully."); // Song removed
            } else {
                System.out.println("Song not found."); // Song not found in the list
            }
        }

        // Method to print all songs in the app
        private void printAllSongs() {
            if (songs.isEmpty()) {
                System.out.println("No songs available."); // No songs to display
            } else {
                // Print each song's details
                songs.forEach(System.out::println);
            }
        }

        // Method to print songs that have a play count greater than a given value
        private void printSongsAbovePlayCount() {
            System.out.print("Enter minimum play count: "); // Prompt for minimum play count
            int minPlayCount = scanner.nextInt();
            scanner.nextLine(); // Consume newline

            boolean found = false;
            // Loop through all songs and print those with play count greater than the input
            for (Song song : songs) {
                if (song.getPlayCount() > minPlayCount) {
                    System.out.println(song); // Print the song details
                    found = true;
                }
            }
            // If no songs are found with a play count greater than the input
            if (!found) {
                System.out.println("No songs found with more than " + minPlayCount + " plays.");
            }
        }
    }
# Test Code
package ProjectA;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.InputStream;
import java.io.PrintStream;

import static org.junit.jupiter.api.Assertions.*;

class MusicTest {

    private final InputStream systemIn = System.in;
    private final PrintStream systemOut = System.out;

    private ByteArrayInputStream testIn;
    private ByteArrayOutputStream testOut;

    @BeforeEach
    public void setUpOutput() {
        testOut = new ByteArrayOutputStream();
        System.setOut(new PrintStream(testOut));
    }

    @AfterEach
    public void restoreSystemInputOutput() {
        System.setIn(systemIn);
        System.setOut(systemOut);
    }

    private void provideInput(String data) {
        testIn = new ByteArrayInputStream(data.getBytes());
        System.setIn(testIn);
    }

    private String getOutput() {
        return testOut.toString();
    }

    @Test
    public void testAddSong() {
        provideInput("1\nTest Song\nTest Artist\n100\n5\n");
        Music.MusicStreamingApp.main(new String[]{});
        assertTrue(getOutput().contains("Song added successfully!"));
    }

    @Test
    public void testRemoveSong() {
        provideInput("2\nSong A\n5\n");
        Music.MusicStreamingApp.main(new String[]{});
        assertTrue(getOutput().contains("Song removed successfully."));

        provideInput("2\nNonexistent Song\n5\n");
        Music.MusicStreamingApp.main(new String[]{});
        assertTrue(getOutput().contains("Song not found."));
    }

    @Test
    public void testPrintAllSongs() {
        provideInput("3\n5\n");
        Music.MusicStreamingApp.main(new String[]{});
        assertTrue(getOutput().contains("Song A"));
        assertTrue(getOutput().contains("Song J"));
    }

    @Test
    public void testPrintSongsAbovePlayCount() {
        provideInput("4\n100000\n5\n");
        Music.MusicStreamingApp.main(new String[]{});
        assertTrue(getOutput().contains("Song C"));
        assertTrue(getOutput().contains("Song E"));
        assertTrue(getOutput().contains("Song H"));

        provideInput("4\n1000000\n5\n");
        Music.MusicStreamingApp.main(new String[]{});
        assertTrue(getOutput().contains("No songs found with more than 1000000 plays."));
    }

    @Test
    public void testInvalidChoice() {
        provideInput("6\n5\n");
        Music.MusicStreamingApp.main(new String[]{});
        assertTrue(getOutput().contains("Invalid choice. Please try again."));
    }

    @Test
    public void testExitApplication() {
        provideInput("5\n");
        Music.MusicStreamingApp.main(new String[]{});
        assertTrue(getOutput().contains("Exiting application."));
    }

    @Test
    public void testEmptySongList() {
        provideInput("2\nSong A\n2\nSong B\n2\nSong C\n2\nSong D\n2\nSong E\n2\nSong F\n2\nSong G\n2\nSong H\n2\nSong I\n2\nSong J\n3\n5\n");
        Music.MusicStreamingApp.main(new String[]{});
        assertTrue(getOutput().contains("No songs available."));
    }
}

# Testing Code Test
<img width="1000" alt="Screenshot 2025-03-24 at 09 47 46" src="https://github.com/user-attachments/assets/2cfa408f-f3bc-4ee6-b8c0-b8e64c8d3227" />

Running The Application
https://drive.google.com/file/d/1vyC0g9bUEOsBZH8f4HIH5kBo17CO-JCe/view?usp=share_link

## **Plant UML**
@startuml
class Song {
  - title: String
  - artist: String
  - playCount: int
  + Song(title: String, artist: String, playCount: int)
  + getTitle(): String
  + getPlayCount(): int
  + toString(): String
}

class MusicStreamApp {
  - songs: List<Song>
  - scanner: Scanner
  - newSong: Song
  + main(args: String[]): void
  + run(): void
  - initialiseSongs(): void
  + addSong(newSong: Song): void
  + removeSong(): void
  + printAllSongs(): void
  + printSongsAbovePlayCount(): void
}

MusicStreamingApp --o Song : contains
@enduml

![uml](https://github.com/user-attachments/assets/f783ad66-f81f-4b16-8eda-63653de63157)

## USE CASE DIAGRAM
![PROJECTA](https://github.com/user-attachments/assets/893ba805-7fa7-4ade-88b2-793557a7791b)

## USE CASE DESCRIPTION
Add A New Song

{| class="wikitable"
|+ Add a New Song Use Case
|-
! Use-Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
| Add a new song 
| User 
| The user adds a new song to the music library by providing title, artist, and play count.
| The system must be running.
| 
•⁠  ⁠User selects “Add a new song”.
•⁠  ⁠System asks for song details.
•⁠  ⁠User inputs title, artist, and play count.
•⁠  ⁠System stores the song and confirms addition.
| The new song is added to the song list.
|}

Remove Song 

{| class="wikitable"
|+ Remove a Song Use Case
|-
! Use-Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
| Remove a Song 
| User 
| The user removes a song from the playlist.
| The song must exist in the playlist.
| 
•⁠  ⁠User selects “Remove a song”.
•⁠  ⁠System asks for the song title.
•⁠  ⁠User enters the title.
•⁠  ⁠System removes the song if found, else shows an error message.
| The song is removed from the playlist.
|}

View All Songs

{| class="wikitable"
|+ View All Songs Use Case
|-
! Use-Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
| View all songs 
| User 
| The user views a list of all songs.
| At least one song must exist in the playlist.
| 
•⁠  ⁠User selects “View all songs”.
•⁠  ⁠System displays all songs with details.
| The list of songs is displayed.
|}

View songs above play count

{| class="wikitable"
|+ View Songs Above Play Count Use Case
|-
! Use-Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
| View songs above play count 
| User 
| The user views all songs with a play count above a specified number.
| Songs must exist in the playlist.
| 
•⁠  ⁠User selects “View songs above play count”.
•⁠  ⁠System asks for minimum play count.
•⁠  ⁠User enters a number.
•⁠  ⁠System filters and displays matching songs.
| Songs above the given play count are shown.
|}

