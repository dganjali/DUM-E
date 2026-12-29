# DUM-E

A robotic arm you talk to. Ask it to do something, and it looks at the table, works out the next move, and does it. Named after Tony Stark's robot.

Built at Hack the North 2025 by Daniel Ganjali, [jindal013](https://github.com/jindal013), [pekachoo](https://github.com/pekachoo) and [Epic-Eric](https://github.com/Epic-Eric). This is a fork of the [team repo](https://github.com/pekachoo/htn-DUM-E).

## How it works

1. It records your voice and transcribes it with Whisper (on Groq).
2. A webcam looks down at the table. OpenCV finds the objects and converts their pixel positions to centimeters.
3. Llama 4 Maverick (on Groq) gets the image, the object positions and your request, and picks one action.
4. A Flask server works out the joint angles with inverse kinematics and sends them to the Arduino.
5. It looks again and repeats until the job is done.

The arm can grab, move and hold things, and also wave, shake hands, nod yes and shake its head no.

## Run it

You need the arm connected over USB, a webcam and a [Groq](https://groq.com) API key. The two parts pin different package versions, so give each its own virtual environment.

Start the arm server on the machine connected to the arm. Set the serial port in `arm_control_server.py` first.

```bash
pip install -r arm_requirements.txt
python arm_control_server.py
```

Then start the voice interface. Set `arm_server_url` at the top of `final/main.py` to the arm server's address.

```bash
pip install -r requirements.txt mediapipe
export groq_api_key=your_key
python final/main.py
```

On macOS, run `brew install portaudio` before installing the requirements.

## Files

- `final/`: the voice interface, vision and planning
- `arm_control_server.py`, `pi_to_arduino.py`: arm control and inverse kinematics
- `ServoControl/`: Arduino sketch
- `backend/`: a WebSocket server that returns the camera image with detected objects
- `Joint/`: controls the arm by tracking your hand
- `arm/`, `Camera/`, `ObjectDetection/`: earlier experiments
