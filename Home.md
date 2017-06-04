Welcome to the Count-down-timer wiki!

PROGRAM NAME: Timer
AUTHOR: Hrishikesh Vyas-100271549, Carlos Cabello- 100262333, Students of
CPSC 1150
PURPOSE:
To count down the number until it reaches zero and represent single
digit numbers with a string or character.
CLASSES:
There is only one class, called Timer, and it contains the main
method.
INPUT FORMAT:
The user will be prompted for inputs as follows:
Please enter a number of seconds to count down:
Please enter a character or String to use in displaying the number:
In response to the first prompt about number of seconds, the user
should type a positive whole number and then press the enter key. For
example:
23
In response to the second prompt about character or strings, the
user should type any character or word and then press the enter key. For
example:
Bunny or *
OUTPUT FORMAT:
The output will display the countdown from desired number to zero .
Also, it will display numbers below 10 with the user input string or
character. For example:
Please enter a number of seconds to count down:
11
Please enter a character or String to use in displaying the number:
**
Beginning countdown!
11
10
**********
** **
**********
**
**********
**********
** **
**********
** **
**********
**********
**
**
**
**
**********
**
**********
** **
**********
**********
**
**********
**
**********
** **
** **
**********
**
**
**********
**
**********
**
**********
**********
**
**********
**
**********
 **
**
**
**
**
**********
** **
** **
** **
**********
LIMITATIONS:
The program cannot handle negative numbers. If negative numbers are
entered the program will exit and discard the value.
It also cannot accept any decimal digit, or characters.
Also, it cannot handle count down value more than
2147483647(maximum size of integer variable).
IMPROVEMENTS:
The program could be improved by using a user input validation to
indicate the maximum and minimum size of value user can input.
BUGS:
There is a bug in this program. It will not allow user to edit
their countdown seconds. Somehow, the countdown begins from whatever
typed by the user. Even though user edits their seconds, the countdown
will begin from pre-entered unedited value.
For example: By mistake if you typed 231 as the number of seconds to
countdown but you wanted your countdown to begin with 23, even though the
program shows you have entered 23, the countdown will begin from 231.
ALGORITHM:
--Inputs--
* seconds- The beginning of countdown process
* disp - A character or string used to display digits <10
--Constants—
* MILLIS_PER_SEC: represent the number of milliseconds in one
second.
* SECONDS_TO_WAIT: represent the number of milliseconds in
one second.
* MILLIS_TO_WAIT: represents the number of millisencods
--Variables--
* seconds: stores information about where to begin the countdown
* startTime: holds the system time in milliseconds
* disp - A character or string used to display digits <10
 * numOnes - number of 1s to output
--Steps--
1. Read seconds
2. seconds <-userInputValue.
3. Read disp
4. disp <- userInputValue
5. REPEAT WHILE SECONDS>=0
5.1. IF seconds>=10
5.2. Print Seconds
End IF
5.3 Else
5.4 call printDigit method from Fancy.java
5.5 Print new_line
End Else
5.6 seconds=seconds-1
5.7 startTime<-currentSystemTime
5.8 Repeat WHILE currentSystemTime-startTime<
MILLIS_TO_WAIT
6. END
--Outputs--
* seconds – Prints 1 second every second and reduces value
until it reaches 0. If it’s >=10 prints normal digits else it prints
digit from fancy.java
ACKNOWLEDGMENTS:
This program was written as a requirement for CPSC 1150 at
Langara College for Assignment-6. The code used for(delaying time):
while (System.currentTimeMillis() - startTime < MILLIS_TO_WAIT);
was obtained from CodeDelay.java slides. The method
printDigit() was used from the code Fancy.java of the same assignment.

