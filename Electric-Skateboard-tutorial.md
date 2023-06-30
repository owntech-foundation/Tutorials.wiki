# Intro

An electric skateboard consists of several subsystems that work together to provide a smooth and enjoyable riding experience. Let's explore each subsystem and understand how it functions:

```mermaid
graph TD;
  style User fill:#FACD0E, stroke:#000000;
  style Remote fill:#ED7D31, stroke:#000000;
  style ESC fill:#ED7D31, stroke:#000000;
  style Motor fill:#A5A5A5, stroke:#000000;
  style Battery fill:#4472C4, stroke:#000000;
  style Deck fill:#70AD47, stroke:#000000;
  style Trucks fill:#70AD47, stroke:#000000;
  style Wheels fill:#70AD47, stroke:#000000;

  User(User) --> |Control|Remote[Remote Control]
  Remote --> |Sends commands|ESC["Electronic Speed Controller (ESC)"]
  ESC --> |Control Speed|Motor["Electric Motor"]
  Motor --> |Propels skateboard|Wheels[Wheels]
  Motor --> |Control braking|Wheels[Wheels]
  Battery --> |Provides power|ESC
  Deck[Deck] --> |Supports|Trucks[Trucks]
  Trucks --> |Supports| Wheels
  User -->|Riding| Deck
```

## 1. Deck

The deck is the main platform of the skateboard. It is typically made of sturdy materials like wood or carbon fiber. The deck provides the rider with a stable surface to stand on while also offering flexibility for absorbing shocks and vibrations.

## 2. Trucks

Trucks are metal components that connect the wheels to the deck. They consist of an axle, a hanger, and bushings. The trucks allow the wheels to pivot, enabling the rider to steer and maneuver the skateboard. They also provide stability and distribute the rider's weight evenly across the deck.

## 3. Wheels

The wheels of an electric skateboard are responsible for providing traction and a smooth ride. They are usually made of durable polyurethane and come in various sizes and hardness levels. Larger wheels offer more stability and can roll over rough surfaces, while smaller wheels provide better acceleration and maneuverability.

## 4. Electric Motor

The electric motor is the heart of the electric skateboard. It is typically mounted on the rear truck and is connected to the wheel via a drive belt or a direct-drive system. The motor converts electrical energy from the battery into mechanical power, which propels the skateboard forward. By controlling the motor's speed and torque, the rider can accelerate or decelerate.

## 5. Battery

The battery is the power source of the electric skateboard. It provides electrical energy to the motor, enabling the skateboard to move. Lithium-ion batteries are commonly used due to their high energy density and lightweight nature. The battery is usually mounted on the deck or enclosed within it. Charging the battery is necessary to replenish the energy and extend the riding time.

## 6. Electronic Speed Controller (ESC)

The electronic speed controller, or ESC, acts as the intermediary between the rider's inputs and the motor. It receives signals from the rider via a handheld remote or a wireless connection and translates them into commands for the motor. The ESC controls the speed, acceleration, and braking of the skateboard, ensuring a responsive and safe riding experience.

## 7. Remote Control

The remote control is the interface through which the rider communicates with the electric skateboard. It allows the rider to control the speed and direction of the skateboard. The remote typically consists of a handheld device with buttons or a thumb-controlled joystick. It wirelessly communicates with the ESC to transmit the rider's commands.

## 8. Braking System

Electric skateboards employ various braking systems to slow down or bring the skateboard to a stop. Some models utilize regenerative braking, where the motor acts as a generator, converting the kinetic energy of the moving skateboard into electrical energy to charge the battery. Other skateboards may feature mechanical brakes, such as friction brakes or disc brakes, which directly apply pressure to the wheels to slow them down.

Remember, each electric skateboard model may have unique variations or additional subsystems, but these are the fundamental components that make up most electric skateboards.