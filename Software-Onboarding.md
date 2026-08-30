Welcome to the GNC software onboarding guide!. Firstly, make sure to follow the instructions to [[setup your workstation | Setup Guide]], if you haven't already.

Onboarding will be split into 3 parts, to remain consistent with other subteams:
* Part 1: C language fundamentals
* Part 2: Working with embedded systems + peripheral basics
* Part 3: Using FreeRTOS + more advanced peripherals (interrupts)

Note that since different people have different backgrounds, there are no hard timelines on each part of this project. 
New members that are unfamiliar with C, for example, may find part 1 to be the most time consuming. 
For someone with no prior background with C or with embedded systems, a likely timeline would be to spend ~2 weeks on each part.

Remember that the subteam leads are here to help! Always feel free to reach out to either of us if you have any questions or feel as though you are stuck. This is our first year with these new onboarding exercises, so any feedback is greatly appreciated.

> Reminder for Windows users: make sure to run all commands through WSL, not through Windows PowerShell.

# Part 1
Do exercise 1: [https://github.com/Georgia-Tech-GNC/software-onboarding](https://github.com/Georgia-Tech-GNC/software-onboarding/tree/main/exercise_1)
This exercise is just a recap of basic C language fundamentals, and **is required for all new members** (even if you already know C!). If you don't feel comfortable with C, don't worry! We have a lot of resources to help you learn (and feel free to ask a software lead for help):

> **Very important note:** If you are compiling code from the command line (which can be useful for debugging), you _**must**_ use c23. Other versions of C are not supported. You can ensure this by including the `-std=c23` flag in your compilation command. This is handled automatically when using the makefile.

- In the [linked repository above, lecture slide deck 1](https://github.com/Georgia-Tech-GNC/software-onboarding/blob/main/onboarding_slides/GNCSoftware01.pdf) contains a very brief overview of C syntax.
- [General introduction to C syntax](https://www.learn-c.org/)
- [CS50 C course (see weeks 1, 2, and 4, recommended if you have limited prior programming experience in any language)](https://cs50.harvard.edu/x/weeks/1/) 
- [C language reference (note that we use C23)](https://www.cppreference.com/c/language)
- [Very brief intro to C syntax specifically for people that use python](https://realpython.com/c-for-python-programmers/)
- [A good resource specifically on C pointers, assuming you are already comfortable with basic syntax](https://github.com/jflaherty/ptrtut13/blob/master/md/pointers.md)

# Part 2 

For parts 2 and 3, we will be working with the flight-software repository. If you haven't already, pull the repository to your device and check out the project/onboarding branch. I would also recommend taking a quick glance at the README to familiarize yourself with the repository's layout. When you are done, it's time to start part 2!

### Deliverables and Content Focus
This section is all about familiarizing yourself with using our codebase and writing embedded code that can interact with hardware peripherals. By the end, you should be comfortable with the following things:
1. Compiling and modifying this repository
2. Writing basic peripheral drivers
3. Understanding the basic HAL interfaces for GPIO pins, UART, and SPI

The only deliverable for this project is to complete part C, which involves submit a PR for a functioning LSM6DSO driver (more details below) that passes all of the CI checks and then demonstrating to either software lead that your code correctly reads/writes the appropriate registers when tested on a development board. However, since embedded programming can have a steep learning curve, we have included two optional (but highly recommended) prerequisite sections (sections A and B) to help you along the way. Feel free to ask with help for any of these sections, and good luck!

## Part A - Compiling and flashing code

This section is a brief introduction to CMake and the STM32CubeProgrammer utility tool. You will need an stm32h723 nucleo board and a compatible cable. Please ask either software lead for one, as we have many available to loan out. Then follow the instructions.



1. This repository is compiled using CMake. You can read a bit about how CMake works [here](https://github-pages.ucl.ac.uk/research-computing-with-cpp/03cpp2/sec03CMakeBasics.html). To make things easy, this repo has a "dev" preset already set up. If you are curious as to what settings this preset actually does, feel free to take a look at CMakePresets.json.
    1. If you haven't already, pull the flight-software repository and checkout the `project/onboarding` branch. **_For the remainder of the onboarding project, we will be working exclusively within this branch_**.
    2. Start by configuring the build using this command: `cmake --preset dev`. You will need to rerun this command every time you modify a CMake File (like when you add new .c files to the codebase). That also includes when pulling changes or checking out new branches
    3. To compile the codebase, use the command `cmake --build --preset dev`. If everything works, you should see a new folder called build/dev, with a file called "flight-software.elf" inside. This is your compiled binary! (you can ignore the other files)

> If you are having issues compiling the codebase for the first time, please ask for help. Dealing with dependency issues on different systems can be a hassle.

2. Now you can flash your code. Take out the nucleo board, and plug in the Micro-USB port labeled "USB PWR" (opposite to the side with the ethernet port) into your computer. You should see some lights on the board turn on.
3. Open STM32CubeProgrammer, and make sure that the blue dropdown on the top-right says "ST-LINK". Then, hit the green button next to it that says "connect".

> If you get an error when trying to connect, it usually means that either your cable is not compatible or that your ST-Link driver is broken. Try switching the USB cable and/or the port on your device, and if it still does not work, ask one of the subteam leads for help.

4. On the toolbar on the left-hand side, select the option for "Erasing and Programming" (the second icon from the top). Then in the filepath option, select the path to the "flight-software.elf" file you generated earlier.

5. Make sure that the options to "verify programming" and "run after programming" are enabled, and that the options to "skip flash erase before programming" and "full flash memory checksum" are disabled. Then, push the big blue button that says "start programming"

6. If the code was flashed, you should see some messages letting you know that everything worked correctly. If you got a message saying the core was locked up, simply disconnect and reconnect using the button in the top-right corner.

## Part B - Flashing LED's and hello world

In this section, you will be writing a simple program to make an led blink and print hello world.

1. To start off, open core/src/main.c. The method shared_main() in this file is the entry point for all of our code, and is called from the actual main method once all of the necessary chip drivers have been initialized. 

2. Now, we can make an LED blink. To interact with peripheral devices, we will be using the STM Hardware Abstraction Layer (HAL) library. All of the important methods in the HAL are automatically included through the statement `#include "main.h"`. To start off, here are some HAL methods that you may find useful:
```
// Enables the GPIO (general-purpose input-output pin) connected to the green led.
HAL_GPIO_WritePin(LED_GREEN_GPIO_Port, LED_GREEN_Pin, GPIO_PIN_SET);

// Disables the GPIO (general-purpose input-output pin) connected to the green led.
HAL_GPIO_WritePin(LED_GREEN_GPIO_Port, LED_GREEN_Pin, GPIO_PIN_RESET);

// Waits for the specified number of milliseconds
HAL_Delay(<insert delay in milliseconds>);
```
Note that the macros LED_GREEN_GPIO_Port and LED_GREEN_Pin aren't part of the HAL library, but are rather peripheral handles that have been configured manually. For part 2, we have configured multiple different peripherals for you to use (check out the hint in core/src/main.c for the list), but in part 3, you'll get to try configuring them yourself!

3. Using the above helper methods, write a program in shared_main() that makes the green LED blink on and off forever. When you are done, recompile your code, flash it to the development board, and verify that the green led does in fact blink as intended.

4. Now it's time for something more complicated, printing "hello world!". For this, we will be using the UART peripheral, which in this case has been configured to communicate directly with your computer. You can read more about how the UART protocol works [here](https://www.analog.com/en/resources/analog-dialogue/articles/uart-a-hardware-communication-protocol.html). Once again, here are some helpful methods that you may find useful:
```
// Send some number of bytes over UART
HAL_UART_Transmit(&huart3, <POINTER TO DATA TO SEND>, <DATA_SIZE_IN_BYTES>, HAL_MAX_DELAY);

// Block until some number of bytes are received via UART
HAL_UART_Receive(&huart3, <POINTER TO BUFFER WHERE DATA WILL BE RECEIVED>, <DATA_SIZE_IN_BYTES>, HAL_MAX_DELAY);
```
To start off, try sending data over UART periodically inside the same loop as your LED. 
To actually receive the data, you will need a serial port terminal emulator like picocom, which you can install using any of these commands:
* homebrew (macOS): `brew install picocom`
* apt (Ubuntu/WSL): `sudo apt update && sudo apt install picocom`
* dnf (Fedora): `sudo dnf install picocom`

The stm32 is configured to use a baud rate of 115200, so you can connect to the device by using the command picocom /dev/tty<INSERT SERIAL PORT> -b 115200. To figure out what serial port you are connected to, use `ls /dev/tty*` (`ls /dev/tty.*` on macOS) to see a list of options. If you are not sure which option is the stm32, you can also try unplugging it and rerunning the command (and seeing which serial port disappears from the list).
When you are connected to the correct port and baud rate, you should see the data you are sending over uart in your terminal. You can use "ctrl-a ctrl-x" to exit picocom. While in picocom, you can also type characters, which will be transmitted over UART to the nucleo board. 

> The codebase uses an embedded variant of the standard library called picolibc. By default, it doesn’t support 64-bit integers or floating point values when using the sprintf family of functions. Instead, in order to print floats you will have to multiply them by powers of 10 and cast to integers. It may be in your interest to create a helper method or macro that can convert a float into two integers (one for the whole part and one for the fractional part) that you can print separately (make sure to 0-pad the second integer if you want it to be formatted as a decimal)

5. Feel free to experiment with using UART, and move on to part C when you are ready.

## Part C - A simple SPI driver

In this section, you will be writing a simple SPI driver to communicate with the LSM6DSO IMU. This part is the only deliverable for part 2.

1. For this project, you will be using the SPI peripheral. Since SPI is more complex than UART or GPIO pins, you should first read about this peripheral [here](https://www.analog.com/en/resources/analog-dialogue/articles/introduction-to-spi-interface.html).

2. You will be implementing the method stubs provided in core/inc/lsm6dso.h in the file core/src/lsm6dso.c. Note that a utility method, delay_us, has been provided for you. The helpful hints comment in core/src/main.c also provides some HAL methods that you may find useful.

3. In order to communicate with the LSM6DSO imu, you will need to read (and potentially write) to certain device registers. In order to find out what those registers are, consult [the datasheet](https://www.st.com/resource/en/datasheet/lsm6dso.pdf). Note that datasheets can be long and complicated, and reading them is a skill (but feel free to ask for help if you are stuck)! To get you started, here are some hints:
    1. Ctrl-F is your friend
    2. You will be using the SPI interface, so feel free to ignore directions specific to the I2C interface.
    3. Section 5.1.2 provides some guidance you may find useful regarding how to read/write registers
    4. Section 4.4.1 describes timing requirements for the SPI interface. We have already setup the SPI peripheral to handle most of these, but **you are responsible for handing the chip select (CS) pin yourself**.
    5. Sections 8 and 9 provide a list of registers you can interact with.

4. Implement all of the remaining stubs in core/src/lsm6dso.c. Feel free to add additional functionality and methods, but the items listed are the minimum you must implement.

5. Write a simple demo in shared_main.c that shows off your driver working correctly. You are free to implement this however you want, as long as it is easy for a user to see that the all of the methods in lsm6dso.c are working correctly. Consider utilizing UART to print out values.

6. When you are confident your code works correctly and compiles, submit a PR to this repository and make sure that it passes all of the CI checks. 

7. Get a nucleo board and a sparkfun 18020 eval board, wire up the sensor to SPI1 on the nucleo (feel free to ask for help with this part), and then demonstrate that the code you wrote in part 5 works as intended to either software lead.

With that, you've finished onboarding section 2! Congratulations!

# Part 3
In this part, we will be continuing with the LSM6DSO driver and getting it integrated with FreeRTOS. By the end, you should be comfortable with the following things:

1. FreeRTOS tasks + notifications
2. RTOS fundamentals
3. Basics of HAL interrupts

For the most part, we will be loosely following along with the official FreeRTOS beginner's guide, which some special twists. With that, here are the steps!

1. To start off, familiarize yourself with real-time operating systems (RTOS). A great video for understanding why/where RTOS's are helpful is [this](https://www.youtube.com/watch?v=i_eU16X67qU). Afterwards, FreeRTOS has this excellent guide on the basics: [RTOS Fundamentals](https://www.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals)

2. Now, it's time to create our first task and refactor our code to use the scheduler! All of the code for this section will be going in core/src/main.c. 
    1. In FreeRTOS, a task is just a method with a specific signature. Below is a template for a minimal task that you should copy into main.c. Afterwards, add code to your task to print the pitch, yaw, and roll from the LSM6DSO over UART at regular 250ms intervals.

    ```
    void my_task(void *pvParameters) {
         UNUSED(pvParameters); // Silence warnings related to pvParameters
    
        // Tasks are expected to run forever and never return
        while (true) {
            // Insert business logic here
            
            // Indicate to the scheduler to halt this task and resume after 500ms
            vTaskDelay(pdMS_TO_TICKS(500));
        }
    }
    ```
   
    2. Now that we have a task, let's remove the while loop from our main method and refactor it so that the application logic is handled exclusively by your task. In general, your main method should look like the template shown below. To "register" your task with the scheduler, use the method [`xTaskCreateStatic`](https://freertos.org/Documentation/02-Kernel/04-API-references/01-Task-creation/02-xTaskCreateStatic). 4096 bytes is a fairly conservative stack size to use for now. Give the task priority 1 so that it isn't preempted by the (zero priority) idle task.

    ```
    int main() {
        HAL_TIM_Base_Start(&htim2);
        
        // Initialize your LSM6DSO sensor
        // ...

        // Create the task
        TaskHandle_t my_task_handle = xTaskCreateStatic(...);
        // if "my_task_handle" is none, something is wrong with the parameters you passed to xTaskCreateStatic

        // Start the scheduler. This method will never exit (it replaces the while(true) loop)
        vTaskStartScheduler();
    }
    ```

    3. Compile and flash your code, and verify that everything works correctly.

3. While our system currently only has one task and doesn't particularly need to be optimized, now is a good time to think about how task scheduling works. A useful method for this is the [ulTaskGetIdleRunTimePercent](https://www.freertos.org/Documentation/02-Kernel/04-API-references/03-Task-utilities/00-Task-utilities#ultaskgetidleruntimepercent) family, which will return the percentage of time the kernel spends doing various things. Using it, we can write the following helper method to calculate the rough percentage of time we spend in this task:

    ```
    float get_task_active_percent(void) {
        float run_time = (float)ulTaskGetRunTimeCounter(xTaskGetCurrentTaskHandle());
        float idle_time = (float)ulTaskGetIdleRunTimeCounter();
        return run_time / (idle_time + run_time);
    }
    ``` 

    1. Go ahead and modify your task so that this percentage is reported over UART every iteration (along with the other stuff). On our system, this task makes up ~2.4% of the runtime, which means that each individual iteration takes around 6ms. Your runtime percentage should be similar as well. 

    2. A good question to ask yourself at this point is what a reasonable run time _should_ be. The stm32h725 nucleo has a default clock speed of 192Mhz in the environment you are using (and it can be scaled up to 550Mhz). So in 5ms that means that the chip can perform almost 1 million operations (which is hopefully many more operations that your code actually requires). So something is clearly off. 

    3. As you may have guessed by now, the real bottleneck here isn't the CPU itself, but rather the peripherals. Assuming that you are transmiting ~60 bytes over UART, that alone takes around 5ms at a baud rate rate of 152,000 bits/second (don't forget that each byte sent over UART also requires additional start/stop bits)! The much faster SPI interface (clocked at 750KHz) takes around a 10th of a second, and the code itself requires only a miniscule amount of cpu time (on the order of microseconds). 

4. To start off, let's offload the UART writes. As it stands, the H7 MCU does not require the CPU's active participation for sending messages over a peripheral; the actual logic is handled by a dedicated UART controller. The only thing the CPU is needed for is to give the controller the next byte to send at the appropriate times (if you want to get even more complex, there are special DMA controllers that can offload even this job from the CPU). For our purposes however, we will stick to the simpler interrupt-based routine. 

    1. Swap out your `HAL_UART_Transmit(...)` calls for `HAL_UART_Transmit_IT()`, which has the exact same parameters but no max timeout. Compile and run your code again. You should see a significantly lower utilization percentage (ours is around 0.06%). This works because the IT version of HAL calls are non-blocking. They signal the UART controller to begin, and then trigger a hardware interrupt when the controller is ready for the next byte. The interrupt quickly takes control of the processor, sends the byte, and then returns control of the processor. This returns most of our CPU bandwidth to the scheduler, allowing us to do more things at once.

5. Now let's try to push our performance even more. The LSM6DSO datasheet claims that it supports reads at up to 12Khz with the right settings. In our case, let's try reading it at a somewhat more conservative 500Hz rate instead. Since the UART channel can't keep up at this frequency, you should read the IMU values at 500Hz, and then print out the average reported values (along with the task scheduling percent) only once a second. Note that you can get the current time-since-start in milliseconds using `xTaskGetTickCount()`. On our system, this caused our run-time percentage to spike to ~5%. 

6. As you might have guessed, we can improve this dramatically by swapping our SPI reads to use interrupts as well. 
    1. To start off, let's add bulk read support to our driver. While looking through the LSM6DSO datasheet, you might have noticed that you can read multiple incrementing register addresses in a single SPI transfer. Conveniently for us, the pitch/roll/yaw rates happen to also be in consecutive incrementing registers. With this in mind, modify your task code so that you can bulk reads all 3 fields (yaw, pitch, and roll) in a single HAL_SPI_TransmitReceive() call (technically you should add this support to your driver, but to keep things simple for the purpose of onboarding you can just code the logic directly into your task). As a hint, you should transmit a total of 7 bytes (the first of which will be the address of the first register you want to read and the next 6 can be garbage). Similarly, you will receive back 7 bytes (the first of which will be garbage and the next 6 of which will be actual data). Once you have done this, test your code to make sure everything still works correctly.

    2. Now let's add support for sending this data via interrupt. Swap the `HAL_SPI_TransmitReceive()` method for `HAL_SPI_TransmitReceive_IT()`. Unlike the UART interrupt, the SPI interrupt is somewhat more complicated since we need to actually know when we have received the data. We will handle this via callbacks and event notifications. 

    3. Firstly, let's set up the callback. The HAL conveniently provides this method, which will automatically get called when the SPI send is done. Copy it into your main.c file:

    ```
    void HAL_SPI_TxRxCpltCallback(SPI_HandleTypeDef *hspi) {
        if (hspi->Instance == hspi1.Instance) {
            // Transfer complete
        }
    }
    ```

    4. Now we need to let the task know that the transfer is complete. The simplest way to handle this is using a [direct-to-task notification](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/03-Direct-to-task-notifications/01-Task-notifications). In our case, we will use the methods [`xTaskNotifyWait()`](https://freertos.org/Documentation/02-Kernel/04-API-references/05-Direct-to-task-notifications/08-xTaskNotifyWait) inside our task to yield back to the scheduler until the data has been transferred, and then use [xTaskNotifyFromISR](https://www.freertos.org/Documentation/02-Kernel/04-API-references/05-Direct-to-task-notifications/07-xTaskNotifyFromISR) inside the callback (which runs from an interrupt service routine, or ISR) to notify our task that the transfer is complete. Use the `eNoAction` mode since we don't need to set any notification bits. Make sure to use the documentation and examples! This part can be a bit complex, so don't give up and ask for help if you need it!

7. Once you implement this, test your code again. In our case, our total task runtime percent hovers around 1%. Your code should have a similar performance, but may vary slightly depending on implementation details. Once you are confident that your code is running correctly, submit a new PR to the project/onboarding branch and verify that you pass all of the CI checks. Then demonstrate that your code performs correctly to either software lead.


Congrats! You have officially completed the GNC software onboarding!

