## Structure

```sh
# File structure
❯ tree -L 2 lib
lib
├── led_blinker.ex # Convenience functions for using this system
└── led_blinker
    ├── application.ex          # an OTP application
    ├── system.ex               # the top-level supervisor
    ├── process_registry.ex     # the process registry for this system
    ├── led_controller_cache.ex # starts and maintains LedController processes
    ├── led_controller.ex       # controls an LED at a given GPIO pin
    ├── blink_scheduler.ex      # a timer for blinking
    ├── pwm_scheduler.ex        # a timer for PWM
    └── led.ex                  # a thin wrapper around the Circuits.GPIO library

# Supervision tree
LedBlinker.MixProject
└── LedBlinker.Application
    └── LedBlinker.System
        ├── LedBlinker.ProcessRegistry
        └── LedBlinker.LedControllerCache
            └── LedBlinker.LedController
                ├── LedBlinker.BlinkScheduler
                └── LedBlinker.PwmScheduler
```

## Modules

### LedBlinker.Application

- an OTP application
- automatically started by mix

```ex
iex -S mix
Application.started_applications
```

### LedBlinker.System

- the top-level supervisor (one-for-one)

### LedBlinker.ProcessRegistry

- The process registry for this system
- Allows processes to be registered with a standardized via-tuple
- Registry is useful when we need to register multiple processes of the same GenServer module

### LedBlinker.LedControllerCache

- A DynamicSupervisor that starts and maintains LedController processes on demand
- The user obtains LedController processes through the `LedControllerCache`

### LedBlinker.LedController

- A GenServer controls a given LED.
- Each process serves as a synchronization point for one LED

### LedBlinker.BlinkScheduler

- A GenServer that schedules the timing of the blinking

### LedBlinker.PwmScheduler

- A GenServer that schedules the timing of the Pulse Width Modulation (PWM)
- PWM using GIPO does not seem to be a good idea according to

> [If you're trying to drive a servo or dim an LED, look into PWM. Many platforms have PWM hardware and you won't tax your CPU at all. If your platform is missing a PWM, several chips are available that take I2C commands to drive a PWM output.](https://github.com/elixir-circuits/circuits_gpio#i-tried-turning-on-and-off-a-gpio-as-fast-as-i-could-why-was-it-slow)

### LedBlinker.Led

- A thin wrapper around the Circuits.GPIO library for our convenience
- Conceptually the interface between the application software and the LED
