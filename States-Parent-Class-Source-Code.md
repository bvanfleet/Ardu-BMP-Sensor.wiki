Description
===========

The abstract parent class States stands as the base object for the state machine code. This abstract object contains a few functions, and a protected data member for the Board_Interface object.

Eventually other references may be added to objects that will need to be shared among the subclasses.

---

Prototype
=========

_Below is the parent class prototype found in [States.h](https://github.com/bvanfleet/Ardu-BMP-Sensor/blob/BMP180/Thermostat-Firmware-Update/States.h)_

```c++
class States
{
public:
	States();
	virtual int handleState()=0;
	virtual ~States();
protected:
	Board_Interface* _BI;
};
```

---

Functions
=========

_Below are the function implementations found in [States.cpp](https://github.com/bvanfleet/Ardu-BMP-Sensor/blob/BMP180/Thermostat-Firmware-Update/States.cpp)_

### States

The constructor for the parent States class. The Board_Interface pointer is initialized/synced with the getInstance function call.

```c++
States::States()
{
	_BI = _BI->getInstance();
}
```

### handleState

The handleState is the function that will do the work in the main firmware. The parent class prototype is purely virtual and is implemented by the subclasses.

```c++
virtual int handleState()=0;
```

### ~States

The default deconstructor for the parent States class. Checks for `nullptr`, and deletes any Board_Interface instances

```c++
States::~States()
{
	if (_BI != nullptr)
	{
		delete _BI;
	}
}
```