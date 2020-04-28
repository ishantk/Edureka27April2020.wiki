What is Prog Lang ?
Why do we need it ?

In a Business eg: eCommerce Platform
Mi -> A1 Mobile Phone

Platform 	| Price| Profits
Amazon 		| 8950 | 1150.22
Flipkart 	| 8945 | 1011.75

		Amazon		Flipkart
Day1	120			115
Day2	150 		170
Day3	375			347

Mi Analysis
1. Which Platform Made More Sales ?

Az/FK Analaysis
1. How much units we sold in comparison to other platform
2. How much profits we have made

So, all these mathematical solutions thats like the computations are difficult fos us as Humans to do them Manually !!
1. TIME
2. ACCURACY

Prog Lang is to solve problems (Mathematical Problem)
To save Time i.e. by writing a Program we tell Computer to do the Computations
And Hence, Computer shall compute in No Time with High Accuracy 

Orange Juice in Making
----------------------
	Oranges			->		Source

	Juicer 			-> 		Processing the Source

	Liquid Juice	->		Result

	Pack It

	\_/ Glass		-> 		End Result | Glass Containing the Liquid Juice

----------------------
To Solve the above discussed use case, we wrote program in cpp prog language and saved it in a file -> MyApp.cpp

	MyApp.cpp 		->		Source Code 			| 	High Level Language (Near to english)

	Compiler		->		Processing the Source

	MyApp.obj 		-> 		Result 					| 	Low Level Language (OS Understandable)

	Pack It

	MyApp.exe 		->		End Result

W	MyApp.exe is a container containing MyApp.obj
M   MyApp.dmg
L 	MyApp.sh

----------------------
If we wish to solve the same problem with Java:
	
	MyApp.java 		->		Source Code

	Compiler		->		Process the Source Code 	

	MyApp.class 	->		ByteCode i.e. Java's Magic

	Thats It


----------------------
JVM VS JDK VS JRE
Eclipse
Hello World Program :)

JVM is Java Virtual Machine
	Its a System SW to execute the bytecodes i.e. .class files
	Ite Pre-Installed in the OS by OS manufaturer and hence java becomes Platoform Independent

JDK is Java Development Kit
	Contains Compiler		| javac is to compile source code to bytecode
	Contains Interpreter	| java  is to execute bytecode to machine code
	Contains Various Tools eg documentation jar creation etc
	APIs i.e. some built in code which we will use to code further eg: System.out.println() will print a line in a program

	This has to be installed by us
	After Installation setup its Path 

	Refer LMS Portal / Google for Installation

JRE is Java Runtime Environment
	It gets installed automatically when we install JDK
	Its an Environment for bytecode execution	
	We will compile the code to bytecode and JRE will take the bytecode to JVM

Java SETUP = JDK + JRE



Integrated Development Environment | IDE
	> Its a Software/Tool for the Developer to make programming easy
	  eg: no need to compile, let compilations happens automatically
	  	  give several hint and suggestion what to write 
	  	  give possible errors and resolutions for the same in programs

	1. Eclipse
	2. IntelliJ
	3. NetBeans
	4. BlueJ
	etc.......

	Industrially, we prefer Eclipse as it is Open Source and widely Spread :)  	  


	Step1:
	Install JDK which will also Install JRE automatically

	Step2:
	Setup JDK Path in your System | In case of Windows

	Step3:
	Install Eclipse | Please Install Enterprise Edition

	PS: Perform all these steps in a sequence


	Java:
		JSE : Java Standard Edition		| 	Core Java
			  to develop desktop apps

		JEE : Java Enterprise Edition 	| 	Adv Java
			  to develop web apps

		JME : Java Mobile Edition
			  to develop mobile apps for feature phones


If we wish to solve a problem in the real world, so it has to have some data
Thereafter, we need to process the data and finally give the results
For processing of data input and output should be their

Consider -> Cab Booking as a Problem
Solution -> Uber/Ola etc...

MODEL
Data : Before Booking: sourceLocation, destinationLocation, typeOfCab
	   After Booking : driverDetails, cabDetails

CONTROLLER
Logic: Finding Shortest Distance, Least Traffic, Nearest Driver	(COMPUTATION)

VIEW
I/O  : The UI on which user will input the data and after logical processing solution will display some results as a solution

In Software Industry we follow Architectures and Design Patterns to create solutions:
	MVC Architecture
	MODEL VIEW CONTROLLER





