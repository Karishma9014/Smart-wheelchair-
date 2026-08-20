# Smart-wheelchair-
Smart Wheelchair is an intelligent mobility system designed to help people move safely and independently. It can be controlled using buttons, a joystick, voice commands, or sensors, and can detect obstacles to avoid collisions.
# Smart Wheelchair Control System

def move_forward():
    print("Wheelchair moving forward")

def move_backward():
    print("Wheelchair moving backward")

def turn_left():
    print("Wheelchair turning left")

def turn_right():
    print("Wheelchair turning right")

def stop():
    print("Wheelchair stopped")

print("SMART WHEELCHAIR")
print("F - Forward")
print("B - Backward")
print("L - Left")
print("R - Right")
print("S - Stop")
print("Q - Exit")

while True:
    command = input("Enter command: ").upper()

    if command == "F":
        move_forward()
    elif command == "B":
        move_backward()
    elif command == "L":
        turn_left()
    elif command == "R":
        turn_right()
    elif command == "S":
        stop()
    elif command == "Q":
        print("Program ended")
        break
    else:
        print("Invalid command")
