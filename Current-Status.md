# Current Status of The Project
Currently the project consists of a Unity3D VR project written in C#.  The system can be run on its own to evaluate the test cases we have created as outlined below.

For each test, the user is presented with a button pad and a sequence to enter using the given buttons.  The program measures the time it takes the user to enter the given sequence (speed) and keeps track of how many entries the user makes and if they were correct.  Accuracy is defined as:

                                     (# correct entries)/(total # entries)

After each test is submitted the results are recorded in a csv file named Part-xxx.csv where xxx is the participant number.

The test begins with a sandbox area that allows the user to familiarize themselves with VR and the controls. The scene will fade to black and the lights will come on to a new scene, where the test buttons can be activated.  The user can select "New Test" to bring out a new button test.

There are currently nine tests defined as follows:

1. Design: Hexagon


2. Design: Round Button

3. Design: Tube Button

4. Texture: Rock

5. Texture: Metal

6. Texture: Transparent

7. Feedback: None

8. Feedback: Colour

9. Feedback: Audio


