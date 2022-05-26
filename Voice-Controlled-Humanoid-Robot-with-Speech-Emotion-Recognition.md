
In this project of Voice Controlled Humanoid robot, the robot resembles a human with a servo motor on every joint of the robot to control the activity of the robot about a total of 17 servo motors are used in the robot. We have used a servo controller to control all these motors. In addition there’s a camera
on the robot head and this camera is connected to the Bluetooth wireless board. This board sends the signals to the mobile then you can see the view of what exactly the robot can see in your android mobile application. There’s a microphone button within this app you just need to click the microphone button and then you can give the instructions to the robot. In this case, we have programmed the Arduino board as well as an application too. The extensions that are being added to the robot are the mic module fitted in the VCHR System and the temperature sensor to detect the temperature of the object within its vicinity. VCHR System is connected to the cloud that is ThingSpeak to communicate the temperature sensor data and to visualize it through power BI For the Speech Emotion Recognition, we have used a third-party provider EdgeImpulse that trained and tested the neural network model on the specified speech dataset. The EdgeImpulse produced an Arduino library because of the trained model and is being deployed on the VCHR System. Instead of communicating the VCHR voice commands directly to the cloud, using the EdgeImpulse made speech emotion recognition library to remove the lag experienced by cloud connection.

![VCHR 1](https://github.com/BismaNa33m/VoiceControlledHumanoidRobot/blob/main/robot%20pic%202.png)

![vchr2](https://github.com/BismaNa33m/VoiceControlledHumanoidRobot/blob/main/robot%20pic%205.png)

![App image](https://github.com/BismaNa33m/VoiceControlledHumanoidRobot/blob/main/appimg.jpg)

![miniplan](https://github.com/BismaNa33m/VoiceControlledHumanoidRobot/blob/main/miniplan.png)

![MFCC](https://github.com/BismaNa33m/VoiceControlledHumanoidRobot/blob/main/MFCC.png)
