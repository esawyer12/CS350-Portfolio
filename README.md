# CS350-Portfolio
By Eric Sawyer

**Summarize the project and what problem it was solving:** 
[ Thermostat.py ]
This project created a working thermostat prototype that monitored room temperature, allowed users to change operating states and set points, displayed status information, and communicated readings to a server. It addressed the need for a reliable local control interface before the product was connected to SysTec’s cloud analytics software.

**What did you do particularly well?**  
I successfully integrated several hardware and software components, including temperature sensing, I2C, GPIO buttons and LEDs, an LCD, UART communication, and a state-machine implementation. I also documented the system and analyzed three potential architectures for later cloud connectivity.

**Where could you improve?**  
I could improve the project by adding stronger error handling for sensor, serial, and display failures, as well as reducing the hardware test script’s redundant logic. I could also perform more extensive testing and document how to configure devices and GPIO assignments.

**What tools and/or resources are you adding to your support network?**  
I am adding Python state-machine libraries, unittest and mocking tools, Raspberry Pi GPIO and hardware libraries, UART  tools, and embedded hardware reference documentation to my support network. The project also demonstrated the value of technical reports and architecture diagrams when evaluating and explaining system options.

**What skills from this project will be particularly transferable to other projects and/or course work?**  
The project strengthened my skills in Python, object-oriented design, state machines, hardware interfacing, serial communication, and testing hardware-dependent code. It also improved my ability to evaluate technical solutions and communicate recommendations.

**How did you make this project maintainable, readable, and adaptable?**  
I organized the thermostat into a state machine and a separate display-management class, used descriptive method names, and centralized LED, sensor, serial, and set-point behavior. The modular design and unit tests make individual behaviors easier to update or verify without redesigning the entire application.
