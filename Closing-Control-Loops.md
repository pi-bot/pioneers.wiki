**Measurement** > **Algorithm** > **Action** Is the basic process of robotic control. With sensors taking measurement, the MCU and your sketches representing the algorithm and the actuators being used to take an action.    A **control Loop** exists where-ever the **action** has an effect on the sensors **measurement** and the **Algorithm** has the purpose of creating a desired value. It can be illustrated in the following diagram:

<img src="https://github.com/pi-bot/pioneers/blob/master/imgs/1200px-Feedback_loop_with_descriptions.svg.png" width="100%">

So far we have created systems with the PiBot that can be described as **open loop**. For instance with the PiBot's navigation we adjusted the power to the motors with a rough correlation to speed and the relative speeds between both motors. This system is **open** because the results of giving power to the motors are neither being measured or adjusted using sensor feedback. For the motors there are in fact **encoders** attached to their shafts and their purpose is to measure precisely how much each motor is turning.   The benefit of this is that instead of estimating how much power to give it motor in order to give a particular speed or rotation we can now start to measure the **result** and adjust the power input until the result is achieved.  This is known as **closing the loop** and is normally essential in order to achieve a tighter control on physical systems. 

Now that we have become familiar controlling various parts of the PiBot hardware we will now focus on creating a number of control loops that will determine the robots behavior. 

- **Keeping a Distance** Using the ultrasound with the motors to maintain a fixed distance from your hand or object.
- **Keeping Warm** Using a resistor and temperature sensor to control a constant temperature.
- **Volume Control** Using a microphone to adjust the speaker to a constant volume.  

N.B. WORK in progress. The above exercises are not yet complete. 

 
