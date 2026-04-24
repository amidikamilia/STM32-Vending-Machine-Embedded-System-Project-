# STM32 Vending Machine (Embedded System Project) :

This project is a vending machine system built using an STM32 microcontroller.
It simulates the behavior of a real vending machine, including product selection, stock checking, payment handling, and product delivery.

I developed this project to practice embedded systems concepts like state machines, interrupts, and hardware control using STM32.


What the system does :

* Displays instructions and messages on an I2C LCD
* Allows the user to select and confirm a product
* Checks product availability using IR sensors
* Waits for a payment input signal
* Controls motors using PWM to deliver the selected product
* Uses a buzzer to indicate errors (like out-of-stock)

 System Design:

The system is based on a "state machine", which makes the logic clear and easy to manage.

Main states:

* `INIT` → System startup
* `WELCOME` → Product selection
* `CHECK_STOCK` → Verify if product is available
* `WAIT_PAYMENT` → Wait for user payment
* `DISPENSE` → Activate motor to deliver product
* `SUCCESS` → Show confirmation message
* `OUT_OF_STOCK` → Handle unavailable product

 Hardware used :

* STM32 microcontroller (STM32F030c8t6)
* 3 × DC motors (for product delivery)
* Motor driver (L293D / L298N)
* 3 × IR sensors (stock detection)
* Push buttons:

  * Select product
  * Confirm selection
  * Payment input
* I2C LCD display
* Buzzer
* External power supply


 How it works :

1. The user browses products using a button
2. Confirms the selected product
3. The system checks if the product is available (via IR sensor)
4. If available → waits for payment
5. After payment → the corresponding motor rotates using PWM
6. Product is delivered
7. System resets for the next user

 Key technical features

* **State machine architecture** → organized and scalable logic
* **Interrupt-based inputs (EXTI)** → responsive button handling
* **PWM motor control (TIM1)** → precise motor activation
* **Structured product system (struct Product)** → easy to expand
* **Basic software debouncing** using timing check
* **Interrupt disabling during motor operation** to avoid noise

 What I learned

* Designing embedded systems using "state machines"
* Working with "STM32 HAL drivers"
* Using "timers for PWM control"
* Handling "external interrupts (EXTI)"
* Managing real hardware interactions (motors, sensors, LCD)

 Notes :

* The system supports "3 products", but can be extended easily
* Motor duration is configurable for each product
* Noise from motors is handled by temporarily disabling interrupts
* Timing is currently based on `HAL_Delay` (can be improved)


 Possible improvements :

* Add "real coin acceptor module"
* Replace delays with "non-blocking timing (RTOS or timers)"
* Improve LCD interface (menu system)
* Add "mobile or IoT control (ESP32 / WiFi)"
* Implement "inventory tracking system"

 License :
Free to use for learning and educational  






