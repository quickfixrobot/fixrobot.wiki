# FIXRobot

FIXRobot is software to write testcases and test FIXEngine using FIX Protocol. FIXRobot can act as intitiator and acceptor/exchange. FIXRobot can send and receive FIX messages and will compare the actual messages with the expected messages. Usage: import FIXRobot

Step 1: Identify and setup and incoming and outgoing FIX connection in your FIX Application to be tested.

Step 2: Identify the protocol version you need to test and create the .ini file for your connection.
        Eg: env/CLIENT-EXECUTOR-FIX50.ini
            env/EXECUTOR-CLIENT-FIX50.ini

Step 3: Add all the connection *.ini files into env/connections.ini.

Step 4: Add the FIX message types and messages you want to test into env/DEFAULTMESSAGES.ini.

Step 5: Write test cases with script to start initiator and acceptor

Step 6: Send message and receive messages using the messages defined in the env/DEFAULTMESSAGES.ini file.

Step 7: The sent message is automatically created by the FIXRobot and the received message is automatically verified by the FIXRobot.


