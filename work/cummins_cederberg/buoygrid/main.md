---
type: project
title: BuoyGrid
start_date: 2026-05-01
end_date: 2026-12-11
---

# BuoyGrid
BuoyGrid was a research and development project I carried out for Cummins Cederberg. The primary aim of the project was to create a cheaper alternative buoy sensor ($150-300) to reduce the company's reliance on expensive buoy sensor platforms ($1000+) like [Sofar](sofarocean.com)'s. Though this idea has been tested before through projects like [OpenMetBuoy](https://openmetbuoy-arctic.com/omb.html), the company wanted one that was more tailored for their purposes.

This project was unlike any I had done before because it taught me to work with hardware and software as a holistic system rather than two independent parts. I learned about designing circuits, understanding schematics, coding embedded systems, designing 3d models in CAD, and various other topics I had limited interaction with prior to this project.

In terms of the understanding circuits, my biggest takeaways were understanding the flow of current, reading datasheets, learning about resistance, simulating circuits, and building circuits on breadboards. Learning about these topics taught me to understand electronics conceptually and it taught me how to trace what a circuit was doing before hooking it up to power. One of the first circuits I ever made is below and all it did was read measurements off of a two-axis inertial measurement unit (accelerometer + gyroscope) and log it in the console.

![Img 1021](./assets/IMG_1021.heic)

Once I learned how to build these circuits, I had to get used to coding them. This was very difficult for me initially because most of my experience thus far had been in data science where program efficiency is not a very high priority and high-level languages like Python are the norm. However, despite the initial difficulty, I did adapt and actually grew to like coding in C++ because of its flexibility and level of control. Coding various microcontrollers taught me a lot about embedded software development and designing software under constraints. Though I had learned concepts like time complexity and space complexity through my coursework, it was always in a very theoretical manner. Coding an actual microcontroller forced me to utilize these concepts and introduced me to topics like deterministic code, the importance of timing, and the importance of static memory allocation.

After learning how to effectively build circuits and code them, I spent months iterating on various circuit designs and evaluating them for their effectiveness. In this process, I learned how to create a bill of materials, build a methodology for evaluating a circuit in terms of its ability to meet error thresholds and accuracy requirements set out by my project manager, and deliver a formal report on my findings to justify my final circuit design and software design plan. You can see below an iteration of a circuit in which I tried out a Raspberry Pi Pico, and two sensors (MPU9250 and ISM330DHCX).

![Img 1053](./assets/IMG_1053.heic)

I eventually settled on the Raspberry Pi Pico as my chosen microcontroller and the ISM330DHCX as my chosen sensor. After formally deciding on this as my hardware I focused exclusively on developing software to derive significant data from the inertial measurement unit. The plan for this buoy I was building was for it to be deployed out in the middle of an ocean or lake and continously measure wave displacements along with other wave attributes like significant wave height. I initially thought this would be very easy as I had worked with messy data before in past research projects. However, it turned out that processing sensor data was far more difficult than I initially anticipated.

My expectation was that the sensor data would be very clean and I would be able to perform some simple calculations on the outputted data to get the relevant metrics I wanted. This expectation turned out to be false as I learned about sensor noise and sensor drift. I learned that the raw signal produced by the IMU was practically unusable without some preprocessing which would have been easy in higher level languages like Python but were far harder to implement in my chosen language of C++. This led me to research this topic in a lot of depth and learn about Kalman filters, complementary filters, and Mahony/Madgwick filters. I learned a lot about signal processing and the idea of estimating a true value using reference values. For the final buoy I ended up utilizing a mixture of three-sigma averaging and a Kalman filter with the accelerometer and gyroscope values to estimate the acceleration in a global scope. In the image below, you can see a testing rig I developed to verify that my algorithms worked practically.

![Img 1108](./assets/IMG_1108.heic)

After finalizing the core code and circuit for the prototype version, I had to design a power distribution system, lay out a circuit, and solder the circuit. Designing the power distribution system was the most interesting part because I got to practically apply the knowledge I learned in my physics coursework. The power distribution system consisted of a combination of 8 solar panels in parallel and 2 lithium-ion cells in series. Determining how to hook this up and routing the proper voltage lines to each component taught me a lot about how important power delivery is. It was especially important for this project because of the need for this to run continously for several hours without any monitoring in the middle of an ocean or lake where it can't be easily checked. You can see images of the solar panels and completed circuit below.

![Img 1452](./assets/IMG_1452.heic)
![Img 1439](./assets/IMG_1439.heic)

After finishing up the power distribution system, the only part I had left to do was assembly into a small container and buoy that I helped design. This taught me about the importance of tolerances, basics of 3d printing, and items required for water proofing. You can see in the images below the completed circuit and buoy.

![Img 1465](./assets/IMG_1465.heic)
![Img 1454](./assets/IMG_1454.heic)

After assembling the buoy, we got it deployed in a tidally influenced river where we got vertical displacements continously for 7 hours. The data was processed and cross checked with other measurements which showed that it was within usable bounds. You can see an image of the deployment below.

![Img 1513](./assets/IMG_1513.jpg)

Overall, this was a very interesting project for me which taught me about embedded software development, the basics of electronics, and hardware-software integration. I feel that I helped build a solid foundation for future company research into low-cost instrumentation.
