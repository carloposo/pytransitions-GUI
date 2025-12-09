# PyTransitions State Machine Builder

A visual, browser-based tool for designing state machines compatible with the Python [transitions](https://github.com/pytransitions/transitions) library.

## Features

- **Visual Editor**: Drag-and-drop interface for creating and arranging states
- **Transition Management**: Define triggers, source states, and destinations
- **Live Simulation**: Test your state machine by triggering transitions in real-time
- **Python Code Export**: Generate ready-to-use Python code for the `transitions` library
- **No Installation Required**: Runs entirely in the browser with no build step

## Usage

1. Open `state-machine-builder.html` in any modern browser
2. Add states using the "Add State" panel
3. Set an initial state by clicking the star button
4. Create transitions by specifying trigger names and connecting states
5. Drag states on the canvas to arrange your diagram
6. Click "Show Code" to generate Python code
7. Copy the generated code to use in your Python project

## Visual Guide

| Element | Meaning |
|---------|---------|
| Blue filled circle | Current active state |
| Green dashed border | Initial state |
| Blue arrows | Available transitions from current state |
| Gray arrows | Other transitions |

## Generated Code Example

```python
from transitions import Machine

class MyModel(object):
    def __init__(self):
        self.states = ['asleep', 'awake', 'hungry']

        self.transitions = [
            {'trigger': 'wake_up', 'source': 'asleep', 'dest': 'awake'},
            {'trigger': 'work_out', 'source': 'awake', 'dest': 'hungry'},
            {'trigger': 'eat', 'source': 'hungry', 'dest': 'asleep'}
        ]

        self.machine = Machine(
            model=self,
            states=self.states,
            transitions=self.transitions,
            initial='asleep'
        )

model = MyModel()
model.wake_up()  # asleep -> awake
print(f'Current state: {model.state}')
```

## Requirements

- Modern web browser (Chrome, Firefox, Edge, Safari)
- No server or build tools needed

## Dependencies (loaded via CDN)

- React 18
- ReactDOM 18
- Tailwind CSS
- Babel Standalone
