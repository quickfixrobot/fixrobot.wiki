# FIXRobot

FIXRobot is software to write testcases and test FIXEngine using FIX Protocol. FIXRobot can act as intitiator and acceptor/exchange. FIXRobot can send and receive FIX messages and will compare the actual messages with the expected messages. Usage: import FIXRobot

Step 1: Identify the protocol version you need to test and create the .ini file for your connection.
Eg: env/CLIENT-EXECUTOR-FIX50.ini
    env/EXECUTOR-CLIENT-FIX50.ini

Step 2: Add all the connection *.ini files into env/connections.ini file

Step 3: Add the fix message types and messages you want to test into env/DEFAULTMESSAGES.ini file


