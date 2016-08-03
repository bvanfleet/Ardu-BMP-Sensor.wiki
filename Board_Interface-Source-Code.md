# Description

The Board_Interface object is used to provide a quick interface between the Arduino firmware and added hardware on the board. It is designed using a singleton pattern to help reduce the multiple object creations. This also will help later when implementing other hardware, such as:

 * LCD display
 * Wi-Fi board
 * Other sensors

The Board_Interface object is recommended for use withing the States objects, not the main `loop` function. However, it does provide a useful interface for use within other applications.

---

# Prototype

_Below is the class prototype found in [board_interface.h](https://github.com/bvanfleet/Ardu-BMP-Sensor/blob/BMP180/Thermostat-Firmware-Update/Board_Interface.h)_

```c++
class Board_Interface
{
private:
	/* Datamember declarations */
	static Board_Interface* BI;
	Adafruit_BMP085* bmp;
	int sdPin;
	int sampling;
	bool error;

	/* Constructor function definitions */
	Board_Interface();
	Board_Interface(Board_Interface&) = delete;
	Board_Interface(Board_Interface&&) = delete;

public:
	// getInstance function
	Board_Interface* getInstance();

	// is_Error function
	bool is_Error();

	// Board_Interface deconstructor
	~Board_Interface();
}
```

---

# Functions

_Below are the function implementations found in [Board_Interface.cpp](https://github.com/bvanfleet/Ardu-BMP-Sensor/blob/BMP180/Thermostat-Firmware-Update/Board_Interface.cpp)_

### Board_Interface

The Board_Interface constructor. This function initializes the data members, and associated API for hardware. Currently, it is set to work with SD card select pin 10, and high resolution sampling for the BMP180. during hardware initialization, it performs some error checking to ensure that the hardware is connected and operable.

```c++
Board_Interface::Board_Interface()
{
	bmp = new Adafruit_BMP085;
	sdPin = 10;
	sampling = 2;
	error = false;

	if (!bmp->begin(sampling))
	{
		error = true;
		return;
	}

	if (!SD.begin(sdPin))
	{
		error = true;
		return;
	}
}
```

### getInstance

The getInstance function is the public point of contact between the Board_Interface object and other code. It checks for a pre-existing instance of the Board_Interface (currently with no multithreading support). If there is no instance of the object, then one is created. In both cases, the reference to the object is returned.

```c++
Board_Interface* Board_Interface::getInstance()
{
	if (BI == nullptr)
	{
		BI = new Board_Interface;
	}

	return BI;
}
```

### is_Error

The is_Error function allows for basic error checking.

```c++
bool Board_Interface::is_Error
{
	return error;
}
```

### ~Board_Interface

Common object deconstructor. It checks for existing pointer references, and deletes them.

```c++
Board_Interface::~Board_Interface()
{
	if (BI != nullptr)
	{
		delete bmp;
	}
}
```