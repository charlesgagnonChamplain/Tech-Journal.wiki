# General Notes

## OSI Model:
* Open Systems Interconnection (OSI) is a network protocol framework that uses 7 layers
* The 7 layers define the different stages that data must go through to travel from one device to another over a network

Why is the OSI Model important?
* Give a visual description of what is going on with a particular networking system. 
  * Easy troubleshooting and a standard to work with.

## The OSI Model

7 - Application - Away
* Network: The data that the computer is sending/receiving
  * “I would like to view the webpage www.google.com”
* Letter: The body of the letter
  * “To whom it may concern, I would like to commend your organization for the excellent service I received….”

6 - Presentation - Pizza
* Network: Compression, encryption, other encoding
* Letter: Is it in code, abbreviated (texting?)

5 - Session - Sausage
* Network: Session set up and teardown
* Letter: Tracking Number

4 - Transport - Throw
* Network: Port numbers tell receiver what application the data is for
  * Port 80 – HTTP web traffic
  * Port 25 – SMTP e-mail
  * Port 22 - SSH
* Letter: Internal routing info on envelope
  * Suite 36
  * Dept. C9

3 - Network - Not
* Network: IP addresses of sender and receiver
* Letter: Street address and zip code of sender and receiver

2 - Data Link - Do
* Network: Defines how the packets get onto the media
  * When is it safe to send – prevent collisions
  * Is the recipient ready to receive
* Letter: How do you get it to the postal service?
  * Carrier pick up from your mailbox
  * Take it to Post Office
  * Drop it in mailbox

1 - Physical - Please
* Network: Physically send the bits over media
  * Copper wires
  * Fiber optic
  * Radio waves
* Letter: What service to use
  * USPS
  * UPS
  * FedEx