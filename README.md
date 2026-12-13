# Smart Room Lighting – Raspberry Pi
 
A light that switches itself on when someone enters a dark room, and off again once nobody is left inside. It combines a light sensor, an ultrasonic sensor at the door and a camera with real-time person detection, all running on a Raspberry Pi.
 
Team project for the *Embedded Systems / Sensors and Transducers* course at the Turkish-German University.
 
**Hardware:** Raspberry Pi · HC-SR04 ultrasonic sensor · LDR + capacitor (RC circuit) · USB camera · LED / relay module
**Software:** Python · RPi.GPIO · OpenCV (HOG + SVM person detector, camera calibration) · NumPy
 
## How it works
 
The decision is made in three stages:
 
1. **Is it dark?** The LDR measures the room's brightness. If it's bright, the system stays idle.
2. **Did someone enter?** The HC-SR04 faces the door. A reading below 60 cm counts as someone entering, and the light switches on.
3. **Is someone still here?** The camera looks into the room and OpenCV's HOG + SVM detector searches for people. If **nobody is detected for 15 s**, the light turns off.
 
Detected people are drawn with bounding boxes in a live preview window (`q` to quit, `Ctrl+C` to stop).
 
## Engineering details
 
- **Analog reading without an ADC.** The Raspberry Pi has no analog input, so the LDR is read through an RC charge-time circuit on a digital GPIO pin: the capacitor is discharged, then the time until the pin reads HIGH is measured. Darker means higher resistance and a longer charge time.
- **Noise filtering.** LDR and distance readings are smoothed with moving averages (last 5 and last 3 samples), which reduces false switching.
- **Camera calibration.** The USB camera was calibrated with a 9×6 chessboard pattern (`cv2.calibrateCamera`, see `kalibrasyon.py`). Every frame is undistorted before detection.
- **Real-time on limited hardware.** Frames are downscaled to 320×240 so HOG detection runs in real time on the Pi.
 
## Files
 
| File | Purpose |
|---|---|
| `akilli_isik2.py` | **Final version**: all sensors, calibration, filtering and the 15 s timeout |
| `akilli_isik1.py` | First full version without calibration and filtering |
| `kalibrasyon.py` | Captures chessboard images and computes the camera matrix and distortion coefficients |
| `fotosel_test.py` | LDR test |
| `hareket_test.py` | HC-SR04 distance test |
| `human_detect.py` | Camera person-detection test |
| `human_led.py` | Person detection → LED test |
| `role_test.py` | Relay test |
 
## Wiring (BCM numbering)
 
| Component | GPIO |
|---|---|
| LDR (RC circuit) | 5 |
| HC-SR04 TRIG / ECHO | 23 / 24 |
| LED / relay | 17 |
 
## Running
 
```bash
pip install opencv-python numpy RPi.GPIO
python3 akilli_isik2.py
```
 
## Lessons learned and next steps
 
The camera detects people worst in the dark, which is exactly when the system is active. The ultrasonic entry trigger works as a fallback for this. A next version would use an **IR camera or a PIR sensor**, and could add remote control over MQTT/HTTP.
 
